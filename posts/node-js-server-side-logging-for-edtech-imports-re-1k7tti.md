# Node.js Server-Side Logging for Edtech Imports — REST Signals Without Alert Noise

**Short answer:** implement server-side JSON logging in Node.js around a stable import run ID, expose the current state through a small REST API, and alert on missing or failed terminal evidence rather than on HTTP errors alone.

A scheduled-import alert should fire when the system can no longer demonstrate that an expected result was produced, not whenever a request happens to return an error. For a Node.js service with REST support, the durable design is structured server-side logs built around an import run identity, an explicit outcome, and a separate freshness check. This keeps application logging useful for diagnosis while the alert rule measures the edtech job that matters.

The distinction is easy to lose. A REST endpoint can be healthy while a nightly roster import quietly produces zero records, and a noisy retry loop can make a failing upstream dependency look like healthy activity. The log is evidence; it is not the alert by itself.

## What should the log prove?

The minimum useful record answers five questions: which scheduled run was expected, which attempt produced the record, what input scope was involved, how many results were accepted, and why the run ended. OpenTelemetry treats logs as a signal that can be correlated with traces and other telemetry, so a stable run identifier is more valuable than a clever message string.

For this scenario, the important states are `started`, `completed`, `empty`, and `failed`. `empty` is deliberately distinct from `completed`: an import that successfully parsed a valid file but yielded zero enrollments may need investigation, while a completed run with 42 accepted rows is ordinary. The policy decides whether `empty` pages someone; the logger should preserve the distinction without guessing.

A REST response can expose a run summary, but it should not be the only record. Clients disconnect, retries repeat requests, and a response status describes one HTTP exchange rather than the complete import lifecycle.

## Architecture decision record

The invariant is simple: every scheduled run gets one stable `run_id`, every attempt emits structured records, and completion is recorded only after the result count and terminal state are known. The failure boundary sits between log creation and log delivery. If the process dies before a completion record is written, the freshness check must notice the missing evidence.

That boundary matters.

Consider a worker that parses a roster, writes accepted rows, and is terminated before it emits `import.finished`. A dashboard built from request logs can show a successful enqueue, while a dashboard built from row counts can show partial progress; neither fact proves that the scheduled run reached a valid terminal state. The missing completion event is therefore meaningful data, not an empty cell to be ignored. The monitor needs the expected schedule, the latest terminal record, and a policy for late arrivals. It also needs retention long enough to investigate a disputed import, with sensitive row data kept out of the event stream. This is a longer path than checking a status code, but each step corresponds to a different failure boundary and can be tested independently.

| Option | Signal quality | Failure boundary | Appropriate use |
| --- | --- | --- | --- |
| Free-form message strings | Low; fields are hard to aggregate safely | Parsing and dropped context | Temporary local debugging |
| JSON logs plus a freshness query | High; state and counts remain queryable | Process, transport, and retention | Scheduled imports that need actionable alerts |
| Request logs alone | Medium for HTTP failures, poor for job outcomes | Disconnects and retries hide lifecycle state | Traffic and latency diagnosis |

The rejected option is “alert on any non-2xx response.” It is valid for a narrowly defined synchronous endpoint where the response is the job result. It is a poor fit for scheduled imports: an accepted request can enqueue work, and a successful HTTP response can precede a later parser or persistence failure.

## How should server-side logging in Node.js support a REST API?

The critical path should emit one record per meaningful transition and return a small REST representation of the same run state. The example uses Python because the editorial contract requires it; the interfaces are intentionally generic and map directly to a Node.js logger or transport without naming a vendor.

```python
from datetime import datetime, timezone
import json

def utc_now():
    return datetime.now(timezone.utc).isoformat()

def write_log(level, event, run_id, **fields):
    record = {
        "ts": utc_now(),
        "level": level,
        "event": event,
        "run_id": run_id,
        **fields,
    }
    print(json.dumps(record, separators=(",", ":")))

def finish_import(run_id, accepted, rejected, error=None):
    if error is not None:
        write_log("error", "import.failed", run_id, error_type=type(error).__name__)
        return {"run_id": run_id, "state": "failed"}

    state = "empty" if accepted == 0 else "completed"
    write_log(
        "info",
        "import.finished",
        run_id,
        state=state,
        accepted=accepted,
        rejected=rejected,
    )
    return {"run_id": run_id, "state": state, "accepted": accepted}
```

The application should attach request context, but it should not put student names, raw roster rows, access tokens, or full exception payloads into ordinary logs. A run identifier and bounded error classification are enough to join the record to controlled diagnostic data. This is a signal-quality decision as much as a privacy decision: high-cardinality personal fields make searches expensive and encourage unsafe copying.

The REST resource can expose `run_id`, `state`, `accepted`, `rejected`, and `finished_at`. Keep the contract narrow. Three different clients can then consume the same state without each scraping a message string or inferring completion from a timestamp.

## Which failures should page an engineer?

There are at least three different failures here: no run started, a run failed, and a run completed with an unacceptable result. They require different evidence. A missing run is a scheduling or worker problem; a failed run has an error path to inspect; an empty result may be valid for one tenant and dangerous for another.

The alert decision should combine schedule expectations with the terminal record. For example, page only after one expected window has passed without a terminal record, or immediately when a failed state is emitted, while routing an empty state according to an agreed enrollment policy. The exact window belongs in configuration and tests, not in a hard-coded log message.

A useful test matrix has five cases: normal results, zero valid rows, partial rejection, upstream timeout, and process termination before completion. Assert both the emitted fields and the alert decision. Logging tests that only check that “something was printed” miss the actual contract.

Standardize field names before adding dashboards. At minimum, define timestamp format, severity vocabulary, event names, run identity, terminal states, and retention handling. OpenTelemetry provides concepts for log records and correlation; W3C Trace Context provides a portable way to propagate trace context when a run crosses service boundaries. Neither standard decides whether an empty import is actionable. That remains an application policy.

Roll out in two stages. First emit and inspect records without paging, including deliberately malformed and delayed inputs. Then enable alerts after the team can explain every state transition and its missing-data behavior. Measure false pages and missed runs separately; combining them into one “alert quality” number hides the trade-off.

The trade-off is deliberate: a richer event contract costs a little implementation work, but it prevents a single HTTP status from standing in for an asynchronous job outcome.

The contract is small.

Keep it boring.

The conclusion is a decision rule: use structured logs to preserve import evidence, a REST resource to expose the current run state, and a freshness-based alert to detect absent evidence. This architecture stays useful when the transport changes because its contract is the import lifecycle, not a logging product.

## References

- OpenTelemetry, “Logs signal concepts”: https://opentelemetry.io/docs/concepts/signals/logs/
- RFC 8259, “The JavaScript Object Notation (JSON) Data Interchange Format”: https://www.rfc-editor.org/rfc/rfc8259
- RFC 9110, “HTTP Semantics”: https://www.rfc-editor.org/rfc/rfc9110
- W3C, “Trace Context”: https://www.w3.org/TR/trace-context/
