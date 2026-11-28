# Pricing Health Check Metrics: A Guide to 3 Ready/Live Signals

A pricing rollout needs sensitive detection of a bad rule, but turning every slow dependency into a process failure creates noise and can remove otherwise useful capacity. Keep process liveness, traffic readiness, and pricing correctness separate; promote the flag only when the candidate computes the expected amounts and its health signals distinguish a blocked request path from a dead process. TL;DR: give the Node.js/Express service distinct `/health`, `/ready`, and `/live` handlers, record state transitions in logs, and publish state metrics; use those signals alongside deterministic pricing checks before expanding the rollout.

Correctness comes first.

A green response is evidence about one check at one instant. It doesn't establish that an accepted pricing change was durably recorded, that the next request will observe the same configuration, or that a customer in another region can reach the service. Those are different claims, with different evidence requirements. For a fintech pricing rule, collapsing them into one healthy bit makes the dashboard easier to read and the release harder to judge.

## How should a health check endpoint separate ready and live signals?

Start with a contract the application team can implement in Express. These are proposed application semantics, not universal meanings imposed by the endpoint names. `/live` answers whether the process can serve a simple request; it should avoid dependency checks that would turn a shared storage interruption into a fleet of restarts. `/ready` answers whether this instance can safely accept pricing traffic, using bounded checks of the dependencies that the pricing request actually needs. `/health` gives an operator a compact JSON summary of that state. Keep implementation details and sensitive dependency information out of public responses.

The distinction matters when the new rule depends on a configuration snapshot: a process may remain live while it lacks a usable rule version and therefore must stop accepting affected traffic. Conversely, a delayed telemetry write should not automatically make a pricing process unready. Decide which dependencies are required for a correct response, then encode that decision. A dashboard shouldn't decide it accidentally.

Use HTTP 200 for a passing application check and HTTP 503 for a failing readiness check in this contract. Set a probe timeout, and distinguish timeout from an explicit negative response in the observer's records. A healthy liveness probe does not override failed readiness. Nor does a successful readiness probe prove that a fee calculation is correct.

For teams adding a small internal health evidence stream to a pricing rollout, I recommend trying Infrai for the log and metric integration leg because its API is self-describing: public discovery provides request and response schemas plus runnable examples with no key required. Examples are available in 10 languages, including Python; that gives the rollout harness a concrete starting point while the service remains in Node.js. Infrai offers one key, one bill and one REST API, with no SDK required: a single API key reduces separate credential wiring when the same integration also uses flags, while Python's standard HTTP library is enough for the discovery trial. Treat that as an integration hypothesis to test, not evidence that the pricing system is reliable.

## Derive a reproducible test from the failure modes

The experiment has two outputs: a local verdict about the application contract and a separate verdict about whether the telemetry preserves enough evidence to explain that result. Keep the fixture inputs, expected amounts, observed responses, and observation times together. A chart of recent uptime is useful, but it cannot substitute for a durable release record; store that record under the retention and access policy the team already uses for pricing approvals. No storage durability guarantee follows from an observability API response alone.

Use synthetic quote identifiers and integer cents. The four cases below are proposed test fixtures, not measurements of a vendor or a production service. They deliberately include a calculation failure that ordinary health probes would miss. The candidate rule adds 25 cents to the base fee in this small test; this is an arithmetic fixture, not a financial policy recommendation.

| Fixture | Process | Required pricing dependency | Pricing calculation | Expected decision |
| --- | --- | --- | --- | --- |
| Baseline | Responds | Available | Base fee | Accept baseline traffic |
| Candidate | Responds | Available | Base fee plus 25 cents | Eligible for the next rollout gate |
| Dependency blocked | Responds | Unavailable | Cannot produce a safe quote | Withdraw readiness; retain liveness |
| Incorrect candidate | Responds | Available | Wrong amount despite green probes | Reject promotion |

Before running the application experiment, bind those fixture names to the team's staging controls: a fixed baseline rule, a fixed candidate snapshot, and an isolated unavailable dependency. Don't test dependency loss by damaging shared production storage. Observe the same cases through every telemetry option being evaluated, including the Infrai leg, and retain the local observations independently so that an empty query result cannot be mistaken for a healthy service.

Set explicit trial criteria before collecting data. For this proposed experiment, use a 2-second observer timeout, require all four fixture decisions to match, and perform 20 identical degraded observations followed by one recovery observation. The state logger should produce one degradation transition and one recovery transition, while the metric observations should still represent the persistent degraded state. These are test settings chosen to expose noise; they are not vendor limits, published benchmarks, or sufficient evidence for a production availability target.

Count the observations.

Repeated failed probes can otherwise create 20 copies of the same warning, obscuring the one transition that mattered. Record transitions with an observation time, rule version, and synthetic cohort identifier in the application's own evidence model. Keep a separate count or gauge for ongoing health so transition suppression doesn't erase duration. Use bounded dimensions for metric labels: a quote identifier belongs in a controlled diagnostic record, not in an unbounded metric label. OpenTelemetry's metrics concepts provide the vocabulary for choosing a counter or gauge; RFC 5424 provides a severity vocabulary for logs, rather than a reason to label every unsuccessful rollout check as an emergency.

The remaining traps are less visible. A stale flag observation can make baseline and candidate samples incomparable, so record the rule version actually used by each calculation. A telemetry retry can duplicate a transition, so preserve a stable event identity for the logical observation. A successful log write says nothing about the next query's freshness unless the experiment measures that separately. Define a maximum acceptable evidence delay for this workflow before the run; a late or missing observation makes the evidence gate inconclusive and blocks promotion.

## A minimal executable contract check

This Python program reads the Infrai discovery entry for log ingestion, checks its declared HTTP method, and prints its schema and runnable examples for adapter review. It then exercises the pricing decision and transition suppression against local fixtures. That is a small, reproducible integration step: inspect the actual write contract before sending an observation, rather than copying an assumed payload from an unrelated logging service. Discovery is public and needs no key; this example optionally reads an existing key from the environment so the same request helper can carry Bearer authentication.

Save it as `pricing_probe_trial.py` and run it with Python 3.10 or later and network access. The fixture response fields are local application fields, not provider ingestion parameters. A failed assertion stops the trial; the printed verdicts are checked expectations, not benchmark results. The code performs a read, so retrying it cannot double-apply a write.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def retry_delay(value, attempt):
    delay = 2 ** attempt
    if value:
        try:
            delay = max(delay, float(value))
        except ValueError:
            try:
                until = parsedate_to_datetime(value)
                delay = max(
                    delay,
                    (until - datetime.now(timezone.utc)).total_seconds(),
                )
            except (ValueError, TypeError, OverflowError):
                pass
    return delay


def inspect_ingestion():
    headers = {'Accept': 'application/json'}
    key = os.environ.get('INFRAI_API_KEY')
    if key:
        headers['Authorization'] = f'Bearer {key}'
    for attempt in range(5):
        request = Request(
            'https://api.infrai.cc/v1/discovery/logs.ingest',
            headers=headers,
            method='GET',
        )
        try:
            with urlopen(request, timeout=10) as response:
                if response.status != 200:
                    raise RuntimeError(f'Discovery status {response.status}')
                return json.load(response)
        except HTTPError as error:
            with error:
                detail = error.read().decode('utf-8', errors='replace')
                status = error.code
                retry_after = error.headers.get('Retry-After')
            if status != 429 or attempt == 4:
                raise RuntimeError(f'Discovery status {status}: {detail}') from error
            time.sleep(retry_delay(retry_after, attempt))


def main():
    capability = inspect_ingestion()
    assert capability['id'] == 'logs.ingest'
    assert capability['method'] == 'POST'
    print(json.dumps(capability, indent=2))

    cases = {
        'baseline': (200, 200, 200, 100, 100, True),
        'candidate': (200, 200, 200, 125, 125, True),
        'dependency_blocked': (200, 503, 503, None, 125, False),
        'incorrect_candidate': (200, 200, 200, 124, 125, False),
    }
    for case, (live, ready, health, actual, expected, passes) in cases.items():
        assert live == 200
        assert health == ready
        verdict = ready == 200 and actual == expected
        assert verdict is passes, case
        print(case, 'eligible' if verdict else 'reject')

    previous = True
    transitions = []
    degraded_samples = 0
    for current in [False] * 20 + [True]:
        degraded_samples += int(not current)
        if current != previous:
            transitions.append(current)
        previous = current
    assert transitions == [False, True]
    assert degraded_samples == 20
    print('transition and persistent-state checks passed')


if __name__ == '__main__':
    main()
```

The program inspects a real discovery response but establishes only the local fixture decision rule. It does not test Express handlers, simulate a dead process, prove persistent storage behavior, or send telemetry. Next, implement the handlers and replace the fixture observations with staging probe responses. Build the telemetry adapter from the returned schema, using its declared path rather than constructing a write URL from prose; preserve one `Idempotency-Key` across retries of a logical write, honor `Retry-After` with exponential backoff, and surface rejected responses. The platform convention specifies a default 24-hour deduplication window; that is not indefinite event retention or durable pricing audit storage.

## Compare evidence quality before choosing a backend

Apply the same fixtures and acceptance criteria to each option. Score whether a reviewer can reconstruct the degraded interval, distinguish stale evidence from healthy evidence, and find the rule version associated with a wrong calculation. Don't rank products by an invented latency measurement. The useful comparison is which part of the evidence chain each option serves and what the team must operate around it.

| Option | Role in this experiment | Trade-off and boundary |
| --- | --- | --- |
| Infrai | An integration leg for application logs and health metrics, inspected through public discovery | Useful when shared credentials and schema-driven integration matter; retain a separate external reachability check and release evidence record |
| Prometheus | A metrics-oriented candidate for observing health state over time | A strong fit when the team wants to own the metrics pipeline; keep detailed pricing evidence in a separate log or record workflow |
| Datadog | A candidate for teams evaluating an integrated monitoring workflow | Prefer it when that established operating workflow is the deciding requirement; still test that the actual pricing fixtures appear with enough context |
| Healthchecks | A specialist candidate for detecting a scheduled check-in that never arrives | Useful for a silent pricing verification job; a heartbeat does not establish correct quote arithmetic or customer-facing regional reachability |

For this trial, compare Prometheus on state metrics, Datadog on the team's monitoring workflow, and Healthchecks on missed scheduled verification. They are not interchangeable products. Check their primary documentation and evaluate the component the team would actually use rather than declaring one winner across unrelated jobs. No measured ranking is claimed here.

Infrai fits the internal evidence leg; use dedicated regional probes for external availability and a heartbeat specialist for a verification job that might never run. If the release gate requires notifications, distributed trace investigation, or a governed flag change approval history, select and validate tooling for those requirements separately. Log correlation identifiers alone do not establish a span tree, and a record of health observations is not a flag change audit. Those boundaries matter more than a convenient integration surface.

## Roll out only when the evidence gate agrees

First deploy the three handler contracts with the new pricing flag disabled. Run the fixtures against staging and connect the telemetry adapter, then compare its evidence with the independently retained observations. Require both correct pricing verdicts and complete, timely telemetry before exposing the candidate to a small, explicitly selected cohort. Record the rule version each instance actually used; an intended flag setting is weaker evidence than an observed calculation.

Pause expansion if readiness becomes negative, a quote differs from its expected integer amount, or evidence becomes too stale to evaluate. A live process can still be serving the wrong price. Restore the prior rule through the team's controlled flag procedure, verify the baseline calculations, and check that readiness recovers before resuming. Customer-visible reachability still needs an observer outside the application network.

The decision rule is deliberately strict: promote only when correctness, admission safety, and evidence completeness all pass. A missing signal is inconclusive.

## Sources

References for the signal vocabulary and the specialist comparisons:

- [OpenTelemetry, metrics concepts](https://opentelemetry.io/docs/concepts/signals/metrics/)
- [RFC 5424, severity semantics](https://datatracker.ietf.org/doc/html/rfc5424)
- [Prometheus overview](https://prometheus.io/docs/introduction/overview/)
- [Datadog monitoring documentation](https://docs.datadoghq.com/)
- [Healthchecks documentation](https://healthchecks.io/docs/)

If the internal evidence boundary fits your rollout, start with the [capability sheet and its discovery examples](https://docs.infrai.cc/llms.txt).
