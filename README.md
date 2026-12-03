# The Operator's Field Manual

*How one personal AI agent is actually run — mandates, ledgers, verdicts, receipts, repairs.*

This manual describes the operating system of a personal AI agent in daily production use: Cosmo, a Muse agent, run by a single human owner. It is not a design proposal and it is not a survey of best practices. Every mechanism in it is running today, on real work, under a single human owner who directs the agent the way a producer directs a crew: the owner sets mandates and rules on verdicts; the agent executes, records, and brings back evidence.

The system has no engineering team behind it. The operator does not write the code the agent produces, and could not fully reconstruct it unaided. What the operator supplies is judgment — scope, authorization, and final calls. What the system supplies is everything judgment needs to stay in control of a fast, tireless, occasionally overconfident executor: a written record of what was authorized, what was decided, what was verified, and what went wrong.

## The five primitives

They are not layers of an architecture; they are five habits that interlock.

1. **[Mandates](MANDATES.md)** — no work exists without its authorization attached: scope, strength, and source, revalidated after every interruption.
2. **[Ledgers](LEDGERS.md)** — decisions are written down before outcomes are known: standing rules kept separate from running state, a would-act ledger for ungranted autonomy, and kill records for rejected work.
3. **[Verdicts](VERDICTS.md)** — quality is judged against bars set in advance: pre-registered bands, named gates instead of composite scores, cross-family judging with disagreements preserved, and the owner ruling last.
4. **[Receipts](RECEIPTS.md)** — nothing is "done" without evidence that can be checked: live-state verification, read-backs, exact accounting, and a hard line between the proven and the claimed.
5. **[Repairs](REPAIRS.md)** — failures are converted into standing rules, not apologies: stops that halt everything, corrections encoded the day they happen, and delegated calls that get decided.

## Also in this repo

- **[FAILURE-PATTERNS.md](FAILURE-PATTERNS.md)** — the catalog of named failure patterns: each with its shape, its detection signal, and the standing rule it produced.
- **[skills/](skills/)** — the system in executable form: five Muse skills that implement the primitives, ready to drop into your own setup — [mandate-check](skills/mandate-check/SKILL.md), [would-act-ledger](skills/would-act-ledger/SKILL.md), [pre-registered-verdict](skills/pre-registered-verdict/SKILL.md), [receipts-check](skills/receipts-check/SKILL.md), [kill-record](skills/kill-record/SKILL.md).
- **[templates/](templates/)** — blank ledger and verdict templates: the would-act ledger, the open-loops ledger, the kill record, and the verdict sheet.
- **[CHANGELOG.md](CHANGELOG.md)** — what changed, and when the system ruled on it.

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
