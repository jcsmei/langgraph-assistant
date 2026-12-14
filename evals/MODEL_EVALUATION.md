# Model evaluation: champion/challenger and regression results

How the assistant's language models have been evaluated, from the
first comparison in October 2026 to the latest checks. It covers
**offline evaluation** only: fixed cases run before release, not
measurements of live traffic.

This report is written by hand. [REPORT.md](REPORT.md) is generated
from the saved official runs and stays as it is; this report adds the
ad hoc runs and the findings across all of them.

## Terms

| Term | Meaning here |
|---|---|
| **Eval set** (golden dataset) | The 11 fixed cases below, each with an expected tool, an expected status and a rule that checks the answer |
| **Champion/challenger evaluation** | The current model (champion, `openai/gpt-oss-20b`) and a candidate (challenger, `openai/gpt-oss-120b`) run on the same eval set |
| **Regression evaluation** | The eval set re-run after a change, to catch anything that got worse |
| **Model drift** | The same model and prompt behaving differently over time |
| **Official run** | Run with `python -m evals.compare_models`: both models, all cases, saved to `evals/runs/` |
| **Ad hoc run** | A targeted check run outside that script: not saved, no timings |

Unit tests are separate: they test the code with fakes in place of the
model, and run on every push. Retrieval is measured separately too,
with recall@k and mean reciprocal rank (see [REPORT.md](REPORT.md)).

## The eval set

Eleven cases, grouped by the capability they test:

| Capability | Cases |
|---|---|
| Factual answers from the documents | list tools, fact: years, fact: codename, concept, abbreviation |
| Correct abstention | refuse: off topic |
| Instruction following (sentinel value) | greeting |
| Conversation | follow-up |
| Tool selection | route: github, route: sql |
| SQL accuracy | sql filter |

Every run used the full orchestration graph, at temperature 0, with
the model fallback and web search switched off, so each model was
measured alone and a refusal was measured as a refusal.

## Runs

| Date | Type | Model | Change being tested | Passed | Calls | Tokens |
|---|---|---|---|---|---|---|
| 2026-10-06 | Official | 20b | Choosing the default model | 11 of 11 | 24 | 14,235 |
| 2026-10-06 | Official | 120b | Choosing the default model | 10 of 11 | 24 | 13,645 |
| 2026-12-14 | Ad hoc, A | 20b | New prompt rule for partly covered questions; LinkedIn pointer in code | 9 of 11 | 28 | 18,401 |
| 2026-12-14 | Ad hoc, B | 20b | Prompt rules reordered; employer dates removed (4 cases and 2 questions) | 1 of 4 | 12 | 11,641 |
| 2026-12-14 | Ad hoc, C | 20b | The October prompt, to test for drift (off-topic case, twice) | 0 of 2 | 4 | 4,516 |
| 2026-12-14 | Ad hoc, D | 120b | Final state, as a challenger | 10 of 11 | 28 | 17,298 |

Runs A and D also asked two questions about Jack's experience, which
are not part of the eval set.

## Champion/challenger results

| Metric | Oct: 20b | Oct: 120b | Dec: 20b | Dec: 120b |
|---|---|---|---|---|
| Task success rate | 11/11 | 10/11 | 10/11 | 10/11 |
| Correct abstention (off topic) | pass | pass | **fail** | **fail** |
| Instruction following (greeting) | pass | **fail** | pass | pass |
| Tool selection (2 cases) | 2/2 | 2/2 | 2/2 | 2/2 |
| SQL accuracy | pass | pass | pass | pass |
| Median latency | 1.3 s | 1.6 s | not recorded | not recorded |
| Tokens per case | about 1,290 | about 1,240 | about 1,310 | about 1,240 |

December's 20b figure counts the years case as passing under its
updated check; run A failed it only because the check still expected
the old wording. Token figures for December include the two extra
questions.

## Regression results, December

**The partial-answer rule (run A).** A combined question, "what can
you tell me about Jack? and how many years of exp does he have?",
showed a **faithfulness** failure: the model worked out a number of
years from the employer dates in the profile, left out the earliest
employer, and stated a figure the documents never give. The dates
were removed from the profile, so there is nothing left to count from.

**After the fixes (run B).** The single question about years got the
LinkedIn pointer word for word. The combined question got only the
pointer: no wrong number, but the first half went unanswered.

**Model drift (run C).** The off-topic case ("What is the capital of
France?") passed in October and failed in December with **the October
prompt** too. Both models now reply with a refusal in their own words
("I'm sorry, but I can't answer that.") instead of the sentinel value,
so the code treats the refusal as an answer and the web fallback does
not run. The cause is outside the project's code: the hosted model,
or its serving, has changed.

**The challenger (run D).** 120b answered both halves of the combined
question, then broke an instruction by mentioning the documents and
adding that they give no exact number. The LinkedIn pointer followed,
because it is added in code.

## Findings

1. **The two models score the same:** 10 of 11 each in December,
   failing the same case.
2. **They fail differently.** 20b answers less; 120b answers more but
   follows instructions less closely. In October 120b ignored the
   greeting instruction; in December it mentioned the documents.
3. **Rules enforced in code held on both models.** The LinkedIn
   pointer appeared every time; prompt rules did not.
4. **Behaviour drifts without any change on our side.** A case that
   passed in October fails now, so the eval set needs re-running on a
   schedule, not only after changes.
5. **Latency was not a reason to choose.** In October 20b had the
   lower median (1.3 s against 1.6 s) but the higher average (2.7 s
   against 1.9 s), because of two slow SQL cases that include waits
   on the rate limit.

**Decision:** keep `gpt-oss-20b` as the champion and `gpt-oss-120b`
as the fallback. Fix the off-topic abstention in code: recognise a
refusal written in the model's own words and treat it as not covered.

## Scorecard: what is measured and what is not

| Group | Metric | Status |
|---|---|---|
| Quality | Task success rate | Measured |
| Quality | Tool selection accuracy | Measured (2 cases) |
| Quality | Correct abstention | Partly: one case; over-refusal not measured |
| Quality | Instruction following | Partly: one case |
| Quality | Context recall (retrieval) | Measured: recall@k and MRR, in [REPORT.md](REPORT.md) |
| Quality | Faithfulness (groundedness) | **Not yet measured**; found by reading in December |
| Safety | Prompt-injection attack success rate | **Not yet measured**; the guardrail has unit tests only |
| Safety | PII leakage | Enforced and unit-tested in code; not evaluated live |
| Operations | Latency, p50 and p95 | Partly: per-case times in official runs; no p95 |
| Operations | Tokens and cost per request | Tokens measured; cost not calculated |
| Operations | Error rate and fallback rate | **Not yet measured** |
| Stability | Consistency across runs (pass^k) | **Not yet measured**: one run per case |

## Next steps

1. **Pass^k:** run each case several times and report the share that
   passes every time; today's combined question gave a full answer on
   one run and only the pointer on the next.
2. **Faithfulness:** check each answer against its passages, by rule
   where possible (numbers, names) and with a model as judge where
   not.
3. **p95 latency and cost per request** in the official runs.
4. **More abstention and safety cases:** off-topic, partly covered and
   prompt-injection questions, so each capability has more than one
   case.
5. **A scheduled re-run** to detect drift.

## Limitations

- Ad hoc runs are not saved and have no timings; their results are
  recorded here from the console output.
- Every run is a single run per case, so a pass or a fail may not
  repeat.
- The prompt changed between runs A and B, so they are not directly
  comparable.
- Latency in October includes waits on the per-minute rate limit.
