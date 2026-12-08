# Flake report

Window 2026-12-01T03:19:54Z → 2026-12-08T03:19:54Z; generated 2026-12-08T03:19:54Z.

| Workflow | Completed runs | Failures | Failure % | Rerun-passes | Flake % | >5% threshold |
| --- | --- | --- | --- | --- | --- | --- |
| App CI | 0 | 0 | n/a | 0 | n/a | no |
| Protocol CI | 0 | 0 | n/a | 0 | n/a | no |
| Server CI | 0 | 0 | n/a | 0 | n/a | no |
| Nightly Lifecycle | 6 | 6 | 100.0% | 0 | 0.0% | no |

A rerun-pass is a run whose latest attempt succeeded with `run_attempt > 1`: an earlier attempt on the same commit failed and the rerun passed — the flake signal. Cancelled and skipped runs are excluded from the denominator.

_Informational only (ADR 0017): the threshold is computed but does not alert. Alerting is deliberately deferred until this report has enough history to prove the threshold meaningful._
