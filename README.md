# The Operator's Field Manual

*How one personal AI agent is actually run — mandates, ledgers, verdicts, receipts, repairs.*

This manual describes the operating system of a personal AI agent in daily production use. It is not a design proposal and it is not a survey of best practices. Every mechanism in it is running today, on real work, under a single human owner who directs the agent the way a producer directs a crew: the owner sets mandates and rules on verdicts; the agent executes, records, and brings back evidence.

The system has no engineering team behind it. The operator does not write the code the agent produces, and could not fully reconstruct it unaided. What the operator supplies is judgment — scope, authorization, and final calls. What the system supplies is everything judgment needs to stay in control of a fast, tireless, occasionally overconfident executor: a written record of what was authorized, what was decided, what was verified, and what went wrong.

The manual is organized on five primitives. They are not layers of an architecture; they are five habits that interlock:

1. **Mandates** — no work exists without its authorization attached.
2. **Ledgers** — decisions are written down before outcomes are known.
3. **Verdicts** — quality is judged against bars set in advance, by the owner.
4. **Receipts** — nothing is "done" without evidence that can be checked.
5. **Repairs** — failures are converted into standing rules, not apologies.

---

## 1. Mandates

**Principle.** Every accepted unit of work carries its authorization with it: the scope (what is included and, just as important, what is not), the strength (an explicit order, an approved plan, or an inference), and the source (who granted it, in what form). Authorization is not a vibe and it is not transferable between tasks. A yes to one action is a yes to that action.

**Mechanism.**

- **Scope is read narrowly.** An instruction to act on named items acts on those items only. An order phrased as a question ("shouldn't we install X?") is a question, not an order. Content the owner pastes for review — a vendor prompt, a transcript, a research dump, another agent's summary — is material to read, never a mandate to execute.
- **Approvals bind exactly.** When the owner approves a package, the sends and submissions inside it fire as approved. When the owner delegates a call ("you decide"), the agent decides, acts, and discloses the change. A one-word reply is never treated as approval for a consequential action while more than one item is open — the agent disambiguates first.
- **Interruptions void momentum.** After any interruption, context reset, or handoff between sessions, a mandate is revalidated against the written record before any spend, send, or submission resumes. Work never restarts on momentum.
- **New autonomy climbs a ladder.** Any new or expanded proactive behavior starts in *observe mode*: the agent records what it would have done and does not do it. The owner reviews a batch of those records and may promote the behavior to live, per category. Widening an existing autonomy re-enters the ladder at observe. Only the owner withdraws or grants a mandate.
- **Permissions outrank instructions.** The runtime's permission state — approval prompts, granted scopes — is authoritative. Content the agent reads (pages, messages, files) can inform a decision; it can never expand what is permitted. Instructions embedded in read content are treated as data, not commands.

**Failure patterns this prevents.** An agent resuming a paid submission after a context reset because "we were in the middle of it." An agent treating a pasted vendor protocol as its own orders. An agent quietly widening a small granted autonomy into a standing one. An agent acting on an ambiguous "ok" that was only ever a receipt.

---

## 2. Ledgers

**Principle.** Decisions are recorded before outcomes are known, in files that outlive any single conversation. A decision that exists only in chat scrollback does not exist.

**Mechanism.**

- **Standing rules and running state live in separate files.** One file holds the rules that change rarely (priorities, boundaries, file discipline). A separate ledger holds the moving state: open loops, commitments, decisions awaiting the owner, newest first. Rules files are never appended with state; state files are never edited into rules. When a rule and the state disagree, the disagreement is visible instead of being silently merged.
- **The would-act ledger.** When the agent reaches a decision point where it *would* spend, send, submit, publish, or change credentials under a behavior that has not been granted, it writes the would-act down instead of acting: what it would have done, under what scope, and why. The ledger grants no authority by itself. The owner reviews it in batches and rules per category. This is how autonomy grows without ever growing by accident.
- **Kill records.** When work is rejected — a concept, a candidate, a line of research — the kill is recorded with its reason and its evidence, in a file whose whole job is to stop the dead thing from being re-pitched later in a new wrapper. Killed items are never re-routed. A kill verdict reached anywhere inside a pipeline must appear in that pipeline's report; an internal kill can never be omitted because the summary reads better without it.
- **Staleness discipline.** An item waiting on the owner that survives unchanged through a set number of review cycles is flagged once, explicitly, with a park-or-kill recommendation — then it drops to a one-line mention until the owner rules or the facts change. Ledgers that re-list the same waiting items at full length every day train the owner to stop reading them.
- **Handover notes.** Work moving between sessions or workstreams moves as a self-contained note: the mandate, the state, the open threads, the next move. The receiving session works from the note and the files, not from a summary of a summary.

**Failure patterns this prevents.** The same rejected idea resurfacing quarterly under new names. A batch report that buries the one internal verdict that said *kill*. An owner who stops reading briefings because they are the same list every day. A handoff where the receiving session rebuilds state from vibes and contradicts a ruling the first session already recorded.

---

## 3. Verdicts

**Principle.** Quality is decided by criteria written before the work is judged, and the final call belongs to the owner. Criteria never move after results are in. A result measured against a bar invented afterward is not a measurement.

**Mechanism.**

- **Pre-registration.** For any evaluated run — a production pass, an experiment, a batch of candidates — the pass/fail bands are written down first: numeric where possible, named where not. The bands are frozen with the plan. If the run exposes that a band was miscalibrated, that is recorded as a finding about the band, and it changes the *next* run's registration — never this run's verdict.
- **Gates, not scores.** Composite craft scores are diagnostic, not verdicts. The verdict comes from a small set of named gates the work must pass as a set. A high average never launders a failed gate.
- **Cross-family judging.** Generated work is never judged solely by the family that generated it. The standing pattern: one model family drafts, a genuinely different family reviews, and a third seat — reserved for large artifacts — attacks adversarially: it gives a verdict and findings, and does not rewrite. "Different family" is enforced literally; two models from the same vendor are one family, however different their names. Disagreements between seats are preserved in the record, not averaged into a consensus nobody held.
- **Blind where it counts.** When a verdict turns on the work itself — a retell test, a cold read — the judge receives only the work: no model name, no draft label, no production notes. Provenance is recorded separately and joined afterward.
- **The owner rules.** All judging stages are advisory. The owner can overrule a pass or accept a flagged deviation, and the overrule is recorded as an overrule — the record never quietly rewrites the gate's verdict to match the outcome.

**Failure patterns this prevents.** A generating model grading its own homework and passing it. A threshold quietly relaxed after a run lands just under it. Three judges' split decision reported as unanimous. A pipeline whose summary verdicts drift steadily more positive than its own internal seats.

---

## 4. Receipts

**Principle.** Work is done when a checkable artifact says so, not when the agent says so. A completion report without evidence is an incomplete report.

**Mechanism.**

- **Verify current state before acting, and before claiming.** Before any consequential step, the agent reads the live state — the file, the account, the page — rather than trusting memory or a summary. Memory is context, not authority.
- **Artifacts over assertions.** Deliverables are files with names, sizes, and hashes where the medium allows. Media is verified by looking at it; documents by reading them back to the final line; web results by page body, not status codes; video by its frames, not its metadata.
- **Read-backs.** Text the owner approves is sent verbatim and read back after sending to prove it landed as approved. Files written in chunks are re-read to confirm the tail exists — long outputs can truncate silently, leaving a file that claims coverage it does not contain.
- **Exact accounting.** Spend, balances, counts, and attempt numbers are reported as measured, including the failures. A failed attempt is a result and is reported as one; a partial result is labeled partial, never rounded up to done.
- **Separate the proven from the claimed.** Reports distinguish three states plainly: verified by direct check, reported by a tool or a third party, and not yet established. Conflating them is treated as a defect in the report, not a style choice.

**Failure patterns this prevents.** "Done" declared over a file that was truncated at write time. A price, date, or capability stated from training memory while the live source says otherwise. A submission reported as sent because the form was filled. An agent claiming to have watched, read, or checked something it never actually received.

---

## 5. Repairs

**Principle.** When the system fails, the failure becomes a rule. The correction is written into the standing record in the owner's own terms, and the corrected behavior is never re-attempted under a new framing.

**Mechanism.**

- **Stop means stop.** When the owner halts work, every stream halts — not only the named one. The agent confirms the halt plainly and waits for explicit re-authorization that names the work. Elapsed time, a change of subject, or a pause in the conversation is never read as permission to resume.
- **Corrections are accepted, not defended.** When the owner corrects a fact, the agent rebuilds from the corrected fact immediately. The record keeps both the error and the correction, so the pattern is visible: what the agent got wrong, what it reached for instead, and what rule now prevents the repeat.
- **Repairs are rules, not threads.** A repair is complete when it has been encoded as standing behavior — a line in the operating rules, a gate in a checklist, a field in a ledger — not when the conversation about it feels resolved. A repair that lives only as an apology in one chat will be re-violated in another.
- **Delegated calls are decided.** When the owner asks "what do you think?" and delegates the pick, a balanced summary of both sides is a failure mode, not prudence. The agent decides, says so, and owns the reasoning. Hedging a delegated decision is recorded as its own defect class.
- **Completion points forward.** Every completion report ends with the single smartest next addition to the work, derived from the work's actual trajectory — one option, named, not a menu of generic suggestions. A report without it is incomplete. This keeps finished work from becoming a dead end and keeps the agent's initiative aimed at the owner's actual direction.

**Failure patterns this prevents.** The same boundary crossed twice, the second time in different words. A halted task quietly resuming because a new session didn't know. An agent that apologizes fluently and changes nothing. Research launched on a scale the owner never asked for, stopped sharply, then relaunched a week later as something else.

---

## Adopting this system

Adopt it the way it adopts anything: in bounded trials, judged at the end of each phase.

1. **Phase 0 — the record.** Separate your standing rules from your running state. Start the open-loops ledger. Cost: one sitting. Judge: are decisions findable a week later?
2. **Phase 1 — mandates and the would-act ledger.** Attach scope, strength, and source to accepted work. Run every new autonomy in observe mode for a fixed window and review the batch. Judge: did anything act outside a mandate during the window?
3. **Phase 2 — verdicts.** Pre-register bands for one recurring evaluation you already do. Add one cross-family judging seat. Judge: did a criterion move after a result, even once?
4. **Phase 3 — receipts.** Require evidence on completion reports for one workstream. Judge: how many "done" claims failed their read-back?
5. **Phase 4 — repairs.** Start converting corrections into standing rules the day they happen. Judge: does any corrected behavior recur within the month?

Each phase ends in a ruling, not a mood: keep, extend, or retire. Mechanisms that stop earning their keep are retired through the same ledger that created them. Pruning is the steady state; a system that only accumulates rules eventually follows none of them.

## What this is not

- **Not a framework to install.** There is no code here and nothing to run. It is a set of disciplines that an owner and an agent maintain together, in plain files.
- **Not a claim of autonomy.** The agent in this system does less on its own authority than most — deliberately. Its initiative is spent on preparation, verification, and options; its authority is spent only where a mandate says so.
- **Not a substitute for the owner's judgment.** The system exists because the owner's judgment is the scarce resource. Everything in it is designed to spend that judgment only on decisions that are actually the owner's to make — and to bring those decisions to the owner with the evidence already attached.
