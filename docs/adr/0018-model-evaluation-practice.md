# ADR-0018: Evaluate models as champion and challenger, with regression runs

| | |
|---|---|
| **Date** | 2026-12-14 |
| **Status** | Accepted; extends ADR-0004 |

## Context

ADR-0004 chose the smaller Groq model by one evaluation run in
October. In December the same eval set, re-run, showed that a case
passing in October now failed on both models, even with the October
prompt: the hosted models' behaviour had drifted. A single evaluation
at selection time cannot detect that.

## Decision

Evaluate models as a standing practice, not a one-time choice:

- **Champion/challenger:** the main model and a candidate run on the
  same eval set, through the full graph, with the fallback and web
  search off.
- **Regression runs:** the eval set is re-run after any change to
  prompts or model settings.
- **Drift checks:** the eval set is re-run on a schedule, even when
  nothing changed.
- Results are recorded in
  [evals/MODEL_EVALUATION.md](../../evals/MODEL_EVALUATION.md), which
  is written by hand; [evals/REPORT.md](../../evals/REPORT.md) stays
  generated from saved official runs.
- Where a behaviour must hold, it is enforced in code, not only in
  the prompt (ADR-0008).

## Consequences

- Drift is found by a scheduled run instead of by a user.
- Each run spends tokens from the shared Groq allowance, so runs are
  planned and their cost recorded.
- Single runs remain noisy; consistency across runs (pass^k),
  faithfulness and p95 latency are the next metrics to add.
