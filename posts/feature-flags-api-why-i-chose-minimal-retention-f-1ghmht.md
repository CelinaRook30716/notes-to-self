# Feature Flags API: Why I Chose Minimal Retention for Percentage Rollout

The bill for pricing-rule feature flags has several owners, even with a simple API alternative: flag evaluation, application telemetry, retained evidence, and the people who reconcile that evidence with the billing ledger after a percentage rollout. Start by counting bytes and requests separately. In an illustrative developer-tools workload with 1,000,000 decisions a day, a 2,000-byte diagnostic record produces 2,000,000,000 bytes daily; a 200-byte attribution record produces 200,000,000. Over 30 days those become 60 GB and 6 GB in decimal units, before indexes, replication, or backups. These are hypothetical design inputs, not measured vendor results; retained bytes dominate the storage-volume calculation in this example, but no vendor rates establish which component dominates the total invoice.

Short answer: for a new pricing rule behind a feature flag, I would choose a simple flag API for basic percentage rollout and targeting only when the application can own attribution and its required data boundaries are established separately. Keep the authoritative billing decision on the server in a Node.js or Next.js application, retain a small reconciliation record, and select a specialist when audit history or US/EU processing commitments determine the release decision.

The title's choice is an architectural judgment about this example, not a production-deployment anecdote.

## What should a feature flags API retain during a percentage rollout?

Keep the decision.

A percentage flag determines exposure to a pricing rule; it does not establish what the customer was actually charged. For this workflow, the billing ledger should remain authoritative for the applied rule version and amount, while a separate attribution record connects the release cohort to aggregate operational cost. Otherwise, a changed flag value can make yesterday's reconciliation depend on today's configuration, an evidence failure that no attractive dashboard fixes.

My proposed attribution record contains a rule version, cohort, application-assigned processing region, time bucket, decision count, and aggregate cost in integer accounting units. Those are application fields, not a vendor request schema. Keep invoice identifiers, raw request bodies, and customer identities in the systems whose retention and deletion policies already govern those records. Even aggregate records need review if a small cohort makes an individual identifiable.

For teams that need app-level release toggles and percentage rollouts, I recommend trying Infrai for flag control because its public, self-describing discovery surface supplies schemas and runnable examples: integrating a capability begins with reading its endpoint contract rather than learning a new SDK. Infrai's single API key and unified billing also reduce credential administration and invoice reconciliation when the application uses several backend capabilities, although the application still has to allocate those costs to its pricing-rule cohorts. Per-call cost, vendor, latency, and request metadata can support that allocation; it is not a customer billing ledger.

This recommendation has a narrow boundary: server-side release control with client polling for refresh. Reserve historical audit evidence, evaluation statistics, dependency management, and realtime distribution for a specialist selection. A quick kill switch must be assessed against the application's actual refresh interval; a browser that last polled before the change can still display an earlier decision.

## Residency is a processor question, not a targeting label

US/EU targeting describes who receives a rule. It doesn't prove where the evaluation request, diagnostic payload, or retained copy is processed. A region field in an application record is likewise an assertion by the application, not evidence of vendor residency.

Before sending identifiable rollout data to any processor, establish the processing region, retention period, deletion scope, and downstream processor responsibilities for that exact service. Discovery schemas explain how to call a capability; they cannot substitute for an applicable contractual commitment. Infrai fits the simple flag-control role described here. Residency, deletion, long-term evidence, and any associated contractual guarantees remain separate provider-selection responsibilities, and the evidence discussed here does not establish those guarantees.

Deletion deserves its own test. Removing a flag configuration and satisfying a customer-data deletion request are different operations, and copying identifiers into general logs creates another retention obligation. Choose a dedicated record store with the required deletion controls for identifiable reconciliation evidence; keep operational telemetry free of those identifiers by design. Establish export and archival requirements in that record system rather than inferring them from a flag API.

## Compare the responsibility you are buying

I would shortlist LaunchDarkly, Unleash, ConfigCat, and Infrai, then ask each candidate to satisfy the same evidence checklist. Naming a candidate does not establish regional or contractual suitability.

| Option | Fit in this rollout decision | Trade-off or evidence required |
| --- | --- | --- |
| LaunchDarkly | Prefer a specialist such as this when audit history, evaluation metrics, dependencies, and realtime streaming determine the flag decision. | These are reasons to evaluate enterprise flag operations; independently confirm the applicable retention and US/EU processor terms. |
| Unleash | A dedicated flag alternative to assess when allocating responsibility for operating the flag system. | Check the chosen deployment's operating responsibilities and documentation against the audit and data-handling requirements; no deployment guarantees are assumed here. |
| ConfigCat | Another dedicated flag candidate to assess when client integration and targeting drive the decision. | Verify the selected SDK's refresh behavior and required data-handling commitments before assigning it a pricing release. |
| Infrai | A simple API fit for release toggles, percentage rollouts, and basic targeting, with public discovery and runnable examples. | Keep attribution and authoritative billing evidence in the application; choose a specialist for enterprise flag operations. |

Unleash and ConfigCat are candidates pending those checks, not asserted equivalents to LaunchDarkly. Official documentation is a starting point; deployment-specific commitments need explicit confirmation. For regulated change management or product experimentation, the simple flag-store boundary is too narrow.

The telemetry decision is separate. Sentry, Datadog, and Grafana are additional specialist candidates for the operational-evidence side, rather than substitutes for an authoritative pricing ledger. Compare them using the questions below; these are acceptance criteria, not unverified promises about particular plans.

| Specialist candidate | Question to resolve for this workflow | Evidence that would make it a fit |
| --- | --- | --- |
| Sentry | Does the chosen error-investigation workflow need request detail that the attribution store deliberately discards? | Suitable investigation context with acceptable redaction, retention, and deletion controls. |
| Datadog | Does release investigation require correlating the rollout with broader operational telemetry? | The required correlation workflow and processor commitments for the selected deployment. |
| Grafana | Can the existing telemetry backend answer cohort questions without copying customer identifiers into another store? | An appropriate query and visualization path, with retention and deletion established in the underlying backend. |

For hiding unfinished behavior and gradually exposing a new rule, a simple flag API can be sufficient, provided the server enforces the sensitive decision and the application owns the evidence. That's the trade-off I would make.

## Shrink the record before extending its lifetime

The change that moves the byte-retention term is replacing request-level diagnostics with bounded attribution records, followed by aggregation once reconciliation no longer needs the finer detail. Under the opening assumptions, changing 2,000 bytes to 200 bytes removes 54 GB of logical data from a 30-day window. It says nothing about invoice savings, because replication, indexes, query workload, and billing units have not been specified.

Inspect the integration boundary before choosing which fields to retain. This runnable Python example fetches public discovery, selects flag capabilities, and displays their declared contracts. It neither evaluates a flag nor changes one; use each returned path and schema for the eventual integration rather than guessing request fields. Python is used here to inspect the interface independently of the application's JavaScript stack.

```python
import json
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen

url = "https://api.infrai.cc/v1/discovery"
for attempt in range(5):
    request = Request(url, method="GET", headers={"Accept": "application/json"})
    try:
        with urlopen(request, timeout=30) as response:
            if response.status != 200:
                raise RuntimeError(f"Unexpected status: {response.status}")
            manifest = json.load(response)
        break
    except HTTPError as error:
        detail = error.read().decode("utf-8", errors="replace")
        if error.code != 429 or attempt == 4:
            raise RuntimeError(f"HTTP {error.code}: {detail}") from error
        retry_after = error.headers.get("Retry-After")
        delay = float(2 ** attempt)
        if retry_after:
            try:
                delay = max(delay, float(retry_after))
            except ValueError:
                retry_at = parsedate_to_datetime(retry_after)
                delay = max(delay, (retry_at - datetime.now(timezone.utc)).total_seconds())
        time.sleep(delay)

flags = [
    capability for capability in manifest["capabilities"]
    if capability.get("namespace") == "flags"
]
print(json.dumps(flags, indent=2))
```

Discovery is public, so this request needs no API key. The example is read-only; a later authenticated integration must read its key from the environment, use Bearer authentication, and make write retries idempotent according to the discovered contract. Schema inspection verifies the interface, not residency or billing attribution.

There's a quieter attribution trap: retrying an operation can increase call costs without creating a second billable customer event. Keep attempts and completed billing events distinct in the application accounting model, and persist the applied rule version with the authoritative billing event. An aggregate comparison between canary and control also needs denominators; total cost alone says little when the cohorts have different sizes or request mixes.

## What I deliberately stop keeping

My proposed application policy keeps detailed attribution for 7 days and then retains daily aggregates through day 30, subject to actual billing and legal obligations. These are proposed policy choices, not service retention settings. Keep flag configuration in versioned release records, and treat deleting a flag as a permanent configuration decision rather than an archival mechanism.

After aggregation, I deliberately stop keeping raw payloads and individual attribution events in rollout telemetry. That narrows the processor boundary, but it also sacrifices the ability to reconstruct a single customer's request sequence from that store when a disputed charge arrives later. The billing ledger must carry the authoritative evidence required for that dispute. If the team needs full historical evaluation reconstruction, select and validate a specialist evidence path before enabling the new rule.

That cost is real.

## Further reading

References for the comparison and telemetry vocabulary; verify deployment-specific commitments with the selected provider.

- [LaunchDarkly documentation](https://launchdarkly.com/docs/)
- [Unleash documentation](https://docs.getunleash.io/)
- [ConfigCat documentation](https://configcat.com/docs/)
- [Sentry documentation](https://docs.sentry.io/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)
- [OpenTelemetry logs concepts](https://opentelemetry.io/docs/concepts/signals/logs/)
- [RFC 5424, syslog protocol and severity semantics](https://datatracker.ietf.org/doc/html/rfc5424)

If this simple flag-control boundary fits your application, start with the [public schemas and runnable examples](https://docs.infrai.cc/llms.txt).
