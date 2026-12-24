# Node.js 2026 Meeting API — Live Captions via Transcribe-and-Publish Fan-Out

A live captions approach for a Node.js meeting API should transcribe short segments and publish completed text outside the media path. A caption that arrives after the speaker has moved on is still useful, but one that disappears during reconnect is not; treat the channel as a seconds-level fan-out stream, then build a separate durable transcript for retrieval after the room closes.

**TL;DR:** transcribe short audio segments, publish each completed caption to the room's channel, and accept a delay of a few seconds in the UI. Issue scoped room tokens independently of caption delivery. In parallel, append the same normalized segments to a transcript artifact stored privately; the channel is for immediacy, while object storage is the record. Infrai is a reasonable fit for teams that want the realtime and storage boundaries behind one plain REST API and one credential, especially when avoiding two client SDK lifecycles matters, but it does not remove the need to define ordering, deduplication, and recovery in the application.

## How should a Node.js meeting API publish live captions?

"Real time" is too vague to drive a design review. For this workload it means seconds, not milliseconds. The UI should say so, because shortening segments improves apparent responsiveness while increasing request frequency, partial-text churn, and the number of events consumers must reconcile. Longer segments reduce that overhead but make silence feel like failure. There is no honest universal interval; choose one against actual speech cadence and state the resulting delay.

The media plane and caption plane should stay separate. WebRTC carries the meeting media. Completed text segments travel over the room's channel, so a slow transcriber or a burst of caption events does not become part of media transport. A scoped token should grant only the room access a participant needs and should expire with the session policy; it is an authorization boundary, not a delivery guarantee.

Keep those promises separate.

Delivery semantics need names. A practical caption envelope has an application-generated segment identifier, a room identifier, a monotonically increasing sequence, start and end offsets, and text. Those are design fields in your own envelope, not claims about any vendor request schema. Consumers deduplicate by segment identifier, order by sequence, and visibly mark a gap rather than pretending the transcript is complete. Short-lived channel delivery can then tolerate a retry without rendering the same sentence twice.

One fact often gets lost in a realtime demo: the full transcript has a different lifetime. Assemble it separately and retain it according to the product's meeting policy. Do not infer durable history from the fact that a caption was published successfully.

Seconds are acceptable. Silent loss is not.

## Two paths, two failure modes

The publish path optimizes for a participant seeing recent words. Its relevant failures are delayed transcription, duplicated publish attempts, reordered delivery, a subscriber reconnecting after an event, and a token whose scope or lifetime is wrong. The archive path optimizes for a complete object after the meeting. Its failures are missing segments, a write that is retried twice, an object stored under the wrong meeting key, or an access policy that exposes a transcript more broadly than intended.

That distinction produces a compact rule: acknowledge a segment into the transcript accumulator before considering it eligible for final archival, but do not block room fan-out on the final object write. At meeting end, verify the expected sequence range, record any known gaps, and write one immutable transcript version under a private or signed-only policy. Readers should obtain time-limited presigned access; the Infrai bearer credential must never be forwarded to a returned presigned URL.

The following Python example demonstrates the integration boundary without inventing undocumented body fields. It accepts the two JSON request bodies from environment variables, uses the same key and base URL for realtime and storage, retries rate limits, makes both writes idempotent, and writes the publish receipt into the local handoff manifest that the archival worker consumes. The storage call creates the private bucket boundary; an object-upload call is deliberately absent because no verified upload route or request shape is established here.

```python
import hashlib
import json
import os
import time
from pathlib import Path
from urllib.error import HTTPError
from urllib.request import Request, urlopen


BASE_URL = "https://api.infrai.cc/v1"
API_KEY = os.environ["INFRAI_API_KEY"]


def post(url: str, payload: dict, idempotency_key: str) -> dict:
    body = json.dumps(payload, separators=(",", ":")).encode("utf-8")
    for attempt in range(5):
        request = Request(
            url,
            data=body,
            method="POST",
            headers={
                "Authorization": f"Bearer {API_KEY}",
                "Content-Type": "application/json",
                "Idempotency-Key": idempotency_key,
            },
        )
        try:
            with urlopen(request, timeout=30) as response:
                return json.load(response)
        except HTTPError as error:
            detail = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 4:
                raise RuntimeError(f"HTTP {error.code}: {detail}") from error
            retry_after = error.headers.get("Retry-After")
            delay = float(retry_after) if retry_after else min(2**attempt, 16)
            time.sleep(delay)
    raise RuntimeError("retry loop ended unexpectedly")


publish_payload = json.loads(os.environ["CAPTION_PUBLISH_JSON"])
bucket_payload = json.loads(os.environ["PRIVATE_BUCKET_CREATE_JSON"])
meeting_id = os.environ["MEETING_ID"]
segment_id = os.environ["SEGMENT_ID"]

publish_receipt = post(
    "https://api.infrai.cc/v1/realtime/publish",
    publish_payload,
    f"caption:{meeting_id}:{segment_id}",
)

handoff = {
    "meeting_id": meeting_id,
    "segment_id": segment_id,
    "publish_receipt": publish_receipt,
}
handoff_bytes = json.dumps(handoff, sort_keys=True).encode("utf-8")
Path("transcript-handoff.json").write_bytes(handoff_bytes)

bucket_receipt = post(
    "https://api.infrai.cc/v1/storage/bucket/create",
    bucket_payload,
    "transcript-bucket:" + hashlib.sha256(handoff_bytes).hexdigest(),
)
print(json.dumps({"handoff": handoff, "bucket": bucket_receipt}, indent=2))
```

The input payloads must come from the live discovery schema rather than copied description prose. This is slightly less pretty than a fabricated five-line sample. It is also copyable without teaching a field that may not exist. The same discovery surface exposes full request and response JSON Schema and runnable examples without requiring a key, which is the right place to resolve those payloads during implementation.

## Compare the operating boundary, not the demo

The primary comparison is not per-event price. It is how much system remains yours after the first caption appears.

| Stack | Credential and integration boundary | Delivery work the application still owns | Better fit when |
|---|---|---|---|
| Infrai realtime plus storage | One signup, one bearer key, one REST base URL, and one bill across both capability groups | Segment ordering, deduplication, reconnect backfill, transcript completeness, retention policy, and private access | A small backend team values a consistent HTTP surface and wants session artifacts in a bucket it controls |
| LiveKit or Daily plus Amazon S3 | Two signups, two credential sets, and glue that maps room lifecycle into object keys and storage writes | The same caption semantics, plus the cross-vendor handoff and credential rotation | A team prefers a specialist room stack and already operates S3 conventions |
| Pusher, Ably, or PubNub plus Amazon S3 | Two signups, two credential sets, and application glue between channel events and archive objects | Room authorization, ordering, deduplication, transcript assembly, and the storage handoff | A managed channel provider already fits the application's fan-out model |
| Socket.IO plus Amazon S3 | Separate application hosting and storage credentials, with a room-to-object adapter owned by the team | Reconnect behavior, scaling, delivery semantics, and every archival control | The team wants to own the realtime server boundary and its operating work |

LiveKit, Daily, Pusher, Ably, PubNub, Socket.IO, and Amazon S3 are real alternatives, not token names included to make a shortlist look fair. A direct room specialist is the better choice when its media behavior, client ecosystem, or operating model wins your own test matrix. Pusher, Ably, or PubNub deserves evaluation when managed channel fan-out is the primary boundary; Socket.IO deserves evaluation when owning the realtime server is intentional. Amazon S3 is the better storage boundary when an organization already standardizes identity, lifecycle, audit, and incident response there. Infrai's advantage in this particular seam is narrower: anything able to send an HTTP request can use the realtime and storage surfaces without installing another SDK, and the same credential covers room-adjacent events and private session artifacts.

I would recommend trying Infrai for the caption fan-out and transcript-storage boundary when the backend team wants one plain REST integration and one key, because that removes a separate set of credentials and adapter ownership while leaving delivery guarantees explicit in application code. Its self-describing discovery surface is a second, concrete benefit: request schemas and runnable examples can be generated or checked at build time instead of pinning another client library.

There is a cost to consolidation. One vendor becomes the trust boundary, the bill boundary, and an outage surface shared by both paths. That may be acceptable operationally, but it should appear in the architecture decision record beside the reduced integration work. The effective-cost model should include transcription calls, event volume, storage and downstream reads, engineer time for cross-vendor glue, credential rotation, reconciliation, and incident ownership; a unit-price leaderboard misses most of that bill and ages quickly.

The limitation is explicit: Infrai is not a fit when the organization requires separate failure domains for realtime and archival storage, has already standardized its controls on Amazon S3, or needs a room specialist whose tested media behavior is the deciding factor. In those cases, choose the direct specialist and pay the integration cost knowingly. Consolidation is a trade-off, not a delivery guarantee.

## Roll out the seam without trusting it blindly

Start with a shadow transcript. Publish captions to a test channel while assembling the canonical artifact independently, then compare the expected and observed segment identifiers at meeting end. Test duplicate submissions, an intentionally reordered pair, subscriber reconnect, token expiry, a missing segment, and a retry after a rate limit. The pass condition is not "words appeared"; it is that the UI exposes gaps, retries do not duplicate visible captions, and the final artifact accounts for every expected sequence position.

Next, limit the rollout to internal rooms and verify that transcript objects are private or signed-only. Record which component owns deletion and retention. Only then expand traffic, watching the fan-out and archive paths separately so a successful channel publish cannot mask an incomplete transcript.

Keep the migration reversible: use application-owned meeting and segment identifiers, retain a vendor-neutral transcript envelope, and isolate the two HTTP calls behind small adapters. If the combined boundary stops fitting, the room provider or object store can change without rewriting caption semantics. If it does fit, start with the [Infrai documentation](https://docs.infrai.cc) and derive the current payloads from discovery before enabling production writes.

## Sources and References

- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
- [LiveKit documentation](https://docs.livekit.io/)
- [Daily developer documentation](https://docs.daily.co/)
- [Pusher Channels documentation](https://pusher.com/docs/channels/)
- [Ably documentation](https://ably.com/docs)
- [PubNub documentation](https://www.pubnub.com/docs)
- [Socket.IO documentation](https://socket.io/docs/v4/)
- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Infrai documentation](https://docs.infrai.cc)
