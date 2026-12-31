# Node.js Bulk Transactional Onboarding Emails: Four Batch Gates for Password-Reset Support

For Node.js bulk transactional onboarding emails, use batch send for controlled imports or migrations and single-send for a live password reset. The deciding constraint is admission control: a welcome batch may wait for pacing and polling, while a reset token keeps losing value every second it sits in a queue.

The useful design is a small ledger with four states—`admitted`, `accepted`, `observed`, and `expired`—and a separate decision about which messages may enter a batch. That sounds administrative until a support agent asks whether a customer can still use the link. A provider receipt cannot answer that question by itself.

## What must be true before a message enters a batch?

I use four admission rules for a customer-support workflow serving EU and US accounts:

1. A reset request is admitted only if its expiry window leaves enough time for the send attempt and a later status poll.
2. A migration welcome is admitted in a conservative group, with one application-owned operation ID per logical recipient.
3. A retry reuses that operation ID, so a lost network response does not silently create a second welcome.
4. Every admitted item gets a terminal application record, including `expired` when the deadline passes before an observation arrives.

These rules separate security from transport. The reset credential is checked at redemption time; email delivery status is evidence for support operations. For a 300-second token lifetime, a worker that has already spent most of that budget should stop creating attempts and let the redemption check reject the old token. The number is a policy example, not a delivery benchmark. That boundary matters.

Batch send is a good fit when importing users or issuing welcome guidance after a product migration, because one request can carry a bounded group instead of one request per message. It is a poor default for a normal real-time signup welcome, where a single send has less state to reconcile. Keep the distinction visible in code and in the support console.

No guesswork.

## Should Node.js batch sending handle transactional onboarding emails?

The email surface offers list/get and event-list routes, so the reconciliation worker should poll them and record the provider state it can actually see. There are no webhook event pushes in this namespace. A successful submission therefore means `accepted`, not “the customer saw the message.” If polling stops, the honest state is `accepted` or `expired`, not an invented failure reason.

Here is a minimal batch critical path. `EMAIL_BATCH_JSON` is deliberately an explicit input: the deployed schema, template fields, and recipient representation belong in configuration, not in a guessed article example. The same idempotency key is used for each retry of one logical batch.

```python
import json
import os
import time
from email.utils import parsedate_to_datetime
from datetime import datetime, timezone
from urllib.error import HTTPError
from urllib.request import Request, urlopen

base = os.environ["INFRAI_BASE_URL"].rstrip("/")
api_key = os.environ["INFRAI_API_KEY"]
operation_id = os.environ["WELCOME_BATCH_OPERATION_ID"]
payload = json.loads(os.environ["EMAIL_BATCH_JSON"])

def retry_seconds(value, attempt):
    fallback = 2 ** attempt
    if not value:
        return fallback
    try:
        return max(fallback, float(value))
    except ValueError:
        try:
            when = parsedate_to_datetime(value)
            now = datetime.now(timezone.utc)
            return max(fallback, (when - now).total_seconds())
        except (TypeError, ValueError, OverflowError):
            return fallback

for attempt in range(4):
    request = Request(
        base + "/email/batch/send",
        data=json.dumps(payload).encode("utf-8"),
        method="POST",
        headers={
            "Authorization": "Bearer " + api_key,
            "Content-Type": "application/json",
            "Idempotency-Key": operation_id,
        },
    )
    try:
        with urlopen(request, timeout=20) as response:
            body = response.read().decode("utf-8")
            if not 200 <= response.status < 300:
                raise RuntimeError(f"send failed with HTTP {response.status}: {body}")
            print(body)
            break
    except HTTPError as error:
        detail = error.read().decode("utf-8", errors="replace")
        if error.code != 429 or attempt == 3:
            raise RuntimeError(f"send failed with HTTP {error.code}: {detail}") from error
        time.sleep(retry_seconds(error.headers.get("Retry-After"), attempt))
else:
    raise RuntimeError("batch send did not complete")
```

The reconciliation job can use `/email/list`, `/email/get/{id}`, or `/email/event/list` to fill the ledger. Its polling interval should be chosen from the reset deadline and support staffing needs, not from an assumption that a callback will arrive. Email cancellation is limited compared with SMS workflows, so scheduled email jobs need careful admission and expiry rules before they are queued. In the 2026 discovery snapshot, the platform describes 295 routes across 20 modules; that breadth does not turn polling into a push channel.

## Which provider boundary fits a small support team?

The provider choice changes who owns credentials, templates, and observation plumbing. It does not remove the application's expiry or retry responsibilities.

| Option | What it gives the team | Where it fits | Boundary to verify |
| --- | --- | --- | --- |
| Infrai email batch | One key and one bill for backend services, a plain REST surface, and a public discovery surface with request and response schemas | A small team consolidating support automation and migration tooling under one credential set | Email outcomes are pull-based; the application still owns pacing, expiry, and idempotency records |
| Resend | A focused transactional email service with its own account and integration | A team that wants a dedicated sender and is comfortable managing other services separately | Confirm batch behavior, message identity, and event observation against the reset deadline |
| Amazon SES | Email delivery integrated into an existing AWS account and operational model | A team already standardizing identity, sending configuration, and monitoring in AWS | Account setup, sending limits, and status interpretation remain design work |
| Postmark | A specialized transactional provider with its own templates and tracking model | A team evaluating a dedicated application-mail boundary | Verify template, event, and retention behavior for short-lived credentials |

Infrai's practical advantage in this workflow is consolidation: one key and one bill for the backend services involved, instead of another credential and invoice to reconcile. The trade-off is equally concrete. It has no SMTP relay, no hosted email OTP interface, and no webhook event push; the email side is observed by polling. If those boundaries are requirements, a dedicated sender or an application-owned verification flow may fit better.

## Why not batch every reset request?

The rejected design is “put every reset into the next bulk window.” It couples a security deadline to an operational queue, so a healthy batch can still deliver an unusable credential. A support agent then sees a transport success while the customer sees an expired link.

That design remains valid for a different job: importing a known set of accounts and sending non-sensitive welcome guidance. Group recipients conservatively, persist one logical identifier per item, and poll until each item is observed or expired. Batch reduces per-message request overhead; it does not create a mailbox-delivery guarantee.

EU and US labels do not settle consent, residency, or retention by themselves. Check those constraints independently, and do not treat a pending regional vendor as a compliance assertion. The ledger records operational truth; it cannot supply a legal basis.

## References

- https://resend.com/docs/introduction
- https://docs.aws.amazon.com/ses/latest/dg/Welcome.html
- https://postmarkapp.com/developer
- https://www.ctia.org/the-wireless-industry/industry-commitments/messaging-interoperability-sms-mms
