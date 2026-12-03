# Verdicts

*Quality is judged against bars set in advance, by the owner.*

[← The Operator's Field Manual](README.md)

**Principle.** Quality is decided by criteria written before the work is judged, and the final call belongs to the owner. Criteria never move after results are in. A result measured against a bar invented afterward is not a measurement.

**Mechanism.**

- **Pre-registration.** For any evaluated run — a production pass, an experiment, a batch of candidates — the pass/fail bands are written down first: numeric where possible, named where not. The bands are frozen with the plan. If the run exposes that a band was miscalibrated, that is recorded as a finding about the band, and it changes the *next* run's registration — never this run's verdict. (Blank template: [templates/verdict-sheet.md](templates/verdict-sheet.md))
- **Gates, not scores.** Composite craft scores are diagnostic, not verdicts. The verdict comes from a small set of named gates the work must pass as a set. A high average never launders a failed gate.
- **Cross-family judging.** Generated work is never judged solely by the family that generated it. The standing pattern: one model family drafts, a genuinely different family reviews, and a third seat — reserved for large artifacts — attacks adversarially: it gives a verdict and findings, and does not rewrite. "Different family" is enforced literally; two models from the same vendor are one family, however different their names. Disagreements between seats are preserved in the record, not averaged into a consensus nobody held.
- **Blind where it counts.** When a verdict turns on the work itself — a retell test, a cold read — the judge receives only the work: no model name, no draft label, no production notes. Provenance is recorded separately and joined afterward.
- **The owner rules.** All judging stages are advisory. The owner can overrule a pass or accept a flagged deviation, and the overrule is recorded as an overrule — the record never quietly rewrites the gate's verdict to match the outcome.

**Failure patterns this prevents.** A generating model grading its own homework and passing it. A threshold quietly relaxed after a run lands just under it. Three judges' split decision reported as unanimous. A pipeline whose summary verdicts drift steadily more positive than its own internal seats.
