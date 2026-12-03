---
name: pre-registered-verdict
description: Judge evaluated work against criteria frozen before the run. Use when setting up any evaluated run — a production pass, an experiment, a batch of candidates — and when reporting its results. Covers pre-registered pass/fail bands, named gates instead of composite scores, cross-family judging seats, blind evaluation, and recording owner overrules as overrules.
---

# Pre-Registered Verdict

Implements §3 (Verdicts) of The Operator's Field Manual. Template: `templates/verdict-sheet.md` in the manual repo.

## The rule

Criteria written before the work is judged decide quality. Criteria never move after results are in. A result measured against a bar invented afterward is not a measurement.

## Procedure

1. Register before the run. Write the pass/fail bands down with the plan: numeric where possible, named where not. Freeze them. A run can later expose a miscalibrated band. Record that as a finding about the band. It changes the next run's registration, never this run's verdict.
2. Judge by gates, not scores. The verdict comes from a small set of named gates. The work must pass the gates as a set. Composite scores are diagnostic only. A high average never launders a failed gate.
3. Seat genuinely independent judges. The model family that generated the work never judges it alone. The standing pattern has three seats. One family drafts, a different family reviews, and a third seat (large artifacts) attacks adversarially: verdict and findings, no rewriting. Two models from the same vendor are one family, however different their names.
4. Blind where the work itself is the question. For retell tests and cold reads, the judge receives only the work. It gets no model name, no draft label, and no production notes. Provenance is recorded separately and joined afterward.
5. Preserve disagreement. Split decisions are reported as split. Never average judging seats into a consensus nobody held.
6. The owner rules last. All judging is advisory. An owner overrule is recorded as an overrule. The record never rewrites the gate's verdict to match the outcome.

## Failure patterns this guards against

- Scores laundering a failed gate: a strong average softens a named failure.
- Same-family judging dressed as independent: a sibling model is reported as a cross-check.
- The moved bar: a threshold is relaxed after a run lands just under it.
- The omitted kill: an internal seat's kill verdict is dropped from the batch report.
