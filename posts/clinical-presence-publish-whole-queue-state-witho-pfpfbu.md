# Clinical Presence: Publish Whole Queue State Without Mislabeling Rejoining Clients

Publish whole queue state for clients rejoining a clinical waiting-room chat, but keep their position separate from connection presence. A patient needs two answers: where their ticket sits in the waiting order, and whether the room has current evidence that they are connected. Treating an ordered roster as proof of connection presence produces a misleading display precisely when a reconnect makes the display least trustworthy.

TL;DR: Publish the whole ordered queue on change, let clients compute their position, and refetch authoritative state on reconnect. Keep presence separate from queue membership. For recovery involving a stored session artifact, carry an application-owned object reference alongside the queue state and resolve it through private storage. A shared credential simplifies the handoff; it does not establish consistency between services.

## Can clients compute position from whole queue state after rejoining?

Consider three illustrative tickets: ticket-a, ticket-b, and ticket-c. Ticket-b occupies position 2. If its connection disappears, removing it from the appointment queue would change a scheduling decision because of a transport observation; retaining it while labeling it online would make the opposite mistake. The application needs a waiting order, a connection observation, and a policy for how long that observation remains useful. These are proposed application rules, not claims about any provider's default presence behavior.

Presence needs evidence.

Define membership as a durable decision by the queue owner and presence as a time-bounded observation associated with a connection session. A stale connection must not overwrite its replacement because a disconnect notification arrives late. Likewise, a reconnect must not display a cached position as current while an authoritative refresh is pending. Both mistakes can hide behind a green dot, and neither requires a lost appointment to make the display misleading. Until the refresh and connection observation are available, the corresponding answer should remain unknown.

The waiting ticket can stay in the roster throughout.

## Derive the roster from durable decisions

Publish one ordered snapshot per committed change rather than sending every waiter a personalized position. Every recipient finds its ticket in the same message. The application-level publish count stays at one for each change; delivery to all recipients still involves fan-out, and the complete roster grows with the number of tickets. Keep entries to the opaque identifiers needed for position calculation instead of including appointment details in a message every subscriber receives.

Opaque identifiers alone establish no regulatory status or access-control guarantee. Authorize room access separately and keep clinical content out of the shared roster.

Give snapshots application-assigned revisions with a defined ordering rule, then preserve the queue decision in the durable data layer before announcing it. Otherwise a publish can advertise an order that the recovery read cannot reproduce. Call that failure a phantom position: one screen says second, a reconnect says third, and neither explains which decision the server committed. Random identifiers alone cannot order those decisions.

This runnable Python model shows the client calculation and rejects an older event after a reconnect refresh. Its fields belong to the application protocol; they are not vendor request fields. The same logic belongs in the client of an Express-backed display, although the example deliberately isolates it from framework wiring.

```python
def accept_snapshot(current, incoming):
    if current is None or incoming["revision"] > current["revision"]:
        return incoming
    return current

def position(snapshot, ticket):
    try:
        return snapshot["tickets"].index(ticket) + 1
    except ValueError:
        return None

state = {"revision": 12, "tickets": ["ticket-a", "ticket-b", "ticket-c"]}
print(position(state, "ticket-b"))
refetched = {"revision": 14, "tickets": ["ticket-b", "ticket-c"]}
state = accept_snapshot(state, refetched)
delayed = {"revision": 13, "tickets": ["ticket-a", "ticket-b"]}
state = accept_snapshot(state, delayed)
print(position(state, "ticket-b"))
```

The output is 2 followed by 1. These are example positions, not measured results. A missing ticket returns an unknown position, which the UI must distinguish from being first.

## Put recovery artifacts on the evidence chain

An archived roster or session artifact becomes useful when it can be associated with the decision that produced live state. Keep artifacts private, associate each object reference with its application revision, and use presigned URLs for downloads. Room authorization and object authorization need separate attention: possession of a room identifier should not imply unrestricted bucket access. An archive answers what was recorded; presence answers what is currently observed.

If the archive write and queue commit are separate operations, record their relationship and decide what the display shows while an artifact is pending. Don't infer durable storage from a successful publish. An explicit unavailable artifact is preferable to silently presenting an unrelated revision as recovery evidence.

For a combined option, Infrai offers room tokens and object storage under one API key and one bill, allowing session artifacts to live in a bucket the operator controls rather than making the workflow depend on a room vendor's retention window. Public discovery supplies request and response schemas, which helps check the realtime-to-storage contract before connecting the two capabilities.

The trade-off is one vendor to trust, one bill, and one outage surface.

This backend-only Python example demonstrates a read-side handoff: an application-owned archive reference in a channel response becomes the object key for a storage lookup. Both requests use the same key and versioned base URL. The JSON path is deployment configuration because the application must establish the reference mapping; the example does not invent a universal archive field or claim channel metadata automatically supplies queue history.

```python
import json
import os
import random
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.parse import quote
from urllib.request import Request, urlopen

base = os.environ["BACKEND_BASE_URL"].rstrip("/")
key = os.environ["INFRAI_API_KEY"]

def read_json(path):
    for attempt in range(5):
        request = Request(
            base + path,
            headers={"Authorization": "Bearer " + key},
            method="GET",
        )
        try:
            with urlopen(request, timeout=20) as response:
                if response.status != 200:
                    raise RuntimeError("Unexpected status: " + str(response.status))
                return json.load(response)
        except HTTPError as error:
            if error.code != 429 or attempt == 4:
                detail = error.read().decode("utf-8", errors="replace")
                raise RuntimeError(str(error.code) + ": " + detail) from error
            delay = 2 ** attempt + random.random()
            retry_after = error.headers.get("Retry-After")
            if retry_after:
                try:
                    delay = max(delay, float(retry_after))
                except ValueError:
                    deadline = parsedate_to_datetime(retry_after)
                    delay = max(
                        delay,
                        (deadline - datetime.now(timezone.utc)).total_seconds(),
                    )
            time.sleep(delay)
    raise RuntimeError("Retry budget exhausted")

channel = quote(os.environ["ROOM_CHANNEL"], safe="")
channel_state = read_json("/realtime/channel/get/" + channel)
archive_key = channel_state
for component in json.loads(os.environ["ARCHIVE_KEY_JSON_PATH"]):
    archive_key = archive_key[component]
if not isinstance(archive_key, str) or not archive_key:
    raise ValueError("The application archive key must be a nonempty string")
bucket = quote(os.environ["ARTIFACT_BUCKET"], safe="")
object_key = quote(archive_key, safe="")
artifact_response = read_json("/storage/object/get/" + bucket + "/" + object_key)
print("Recovery object lookup completed")
```

Run it with Python's standard library on a trusted backend. BACKEND_BASE_URL is the deployment's versioned API base; ROOM_CHANNEL and ARTIFACT_BUCKET name existing authorized resources. ARCHIVE_KEY_JSON_PATH is a JSON array of response keys or list indexes from the established application mapping. The channel and archived object must already exist. Read retries introduce no duplicate writes. Interpret the storage response through its published schema; don't assume the JSON envelope is the object's bytes. If a subsequent request follows a returned presigned URL, omit the backend Authorization header. Keep the bucket private or signed-only.

The example allows 5 attempts, uses a 20-second request timeout, and backs off on HTTP 429. Those are explicit example limits, not service guarantees; choose a separate end-to-end deadline because retries and Retry-After can extend the total wait.

This example retrieves an existing artifact. It does not implement archival writes or establish a connection's liveness. Those responsibilities remain visible instead of disappearing behind a convenient credential.

## Compare stacks against presence accuracy

Start with the evidence a reconnect requires. LiveKit, Daily, and Amazon S3 are concrete options in the room-plus-storage decomposition, but they play different roles. The table identifies what to validate rather than claiming their defaults implement the proposed roster policy.

| Candidate | Integration responsibility | Best fit and boundary to verify |
| --- | --- | --- |
| LiveKit + Amazon S3 | Two service signups, two service credential sets, and application glue joining room state to object references. | Evaluate when selecting the room and storage layers independently; verify how replacement connections and recovered revisions are associated. |
| Daily + Amazon S3 | The same two-service split, with a different room-side choice and the same need for artifact association. | Evaluate against the room workflow's requirements; validate connection observations and artifact access separately. |
| Amazon S3 + an application-owned room layer | Storage remains separate while the application owns the roster protocol and connection policy. | Consider when that room layer already exists; an archived object cannot supply current connection presence. |
| Socket.IO + an application-owned durable store | Evaluate a transport-centered application design with explicit ownership of roster recovery and archive linkage. | Consider when the team wants to own the application protocol; require a demonstrated refresh path instead of assuming connectivity establishes durable state. |
| Pusher + a separately selected archive | Evaluate the realtime service contract separately from the durable queue and artifact store. | Consider as a messaging candidate if its documented presence observations satisfy the room policy; test rejoin recovery before adopting it. |
| Ably + a separately selected archive | Evaluate another realtime candidate against the same application revision and object-reference contract. | Consider if its documented recovery behavior meets the reconnect requirement; verify the exact limits rather than assuming archived application state is included. |

These are not interchangeable products. Selecting a room stack separately may suit a team that needs independent room and storage decisions; consolidation may suit a team prioritizing credential administration. Neither preference establishes presence accuracy. Ask which observations are exposed, which state can be recovered, and which consistency or retention guarantees apply to the exact read. Keep an unverified guarantee an application responsibility until its contract establishes otherwise.

The W3C WebRTC specification is transport context, not a contract for durable waiting order or application object retention. Don't ask a transport standard to settle a storage question.

## Roll out the evidence policy before the indicator

First run the snapshot calculation beside the existing display and compare positions after reconnects without changing appointment order. Exercise an older delayed snapshot, a missing ticket, and a replacement connection whose predecessor disconnects late. Diagnostic records should identify the accepted revision and connection session without putting clinical content in the shared roster.

Then enable refreshed positions and the separate presence policy. Release artifact recovery after an authorized reconnect resolves the expected private object, an unauthorized client cannot retrieve it, and a missing artifact produces an explicit unavailable state. The acceptance criterion is recoverable evidence and accurate connection status, rather than a convincing online indicator during an uninterrupted demo.

## References

The primary sources below identify contracts to inspect; they do not establish a benchmark or clinical compliance.

## Sources

- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
- [LiveKit documentation](https://docs.livekit.io/)
- [Daily documentation](https://docs.daily.co/)
- [Amazon S3 documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Socket.IO documentation](https://socket.io/docs/v4/)
- [Pusher Channels documentation](https://pusher.com/docs/channels/)
- [Ably documentation](https://ably.com/docs)
