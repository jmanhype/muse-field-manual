# The Operator's Field Manual

*How one personal AI agent is actually run — mandates, ledgers, verdicts, receipts, repairs.*

This manual describes the operating system of a personal AI agent in daily production use: Cosmo, a Muse agent, run by a single human owner. It is not a design proposal and it is not a survey of best practices. Every mechanism in it is running today, on real work, under a single human owner who directs the agent the way a producer directs a crew: the owner sets mandates and rules on verdicts; the agent executes, records, and brings back evidence.

The system has no engineering team behind it. The operator does not write the code the agent produces, and could not fully reconstruct it unaided. What the operator supplies is judgment — scope, authorization, and final calls. What the system supplies is everything judgment needs to stay in control of a fast, tireless, occasionally overconfident executor: a written record of what was authorized, what was decided, what was verified, and what went wrong.

## Contents

- [Files](#files)
- [Getting started](#getting-started)
- [The five primitives](#the-five-primitives)
- [Keeping pace with model updates](#keeping-pace-with-model-updates)
- [What this is not](#what-this-is-not)
- [Changelog](#changelog)
- [Version](#version)
- [License](#license)

## Files

| File | Contents |
| --- | --- |
| [MANDATES.md](MANDATES.md) | Mandates — authorization attached to work: scope, strength, source |
| [LEDGERS.md](LEDGERS.md) | Ledgers — decisions written before outcomes: standing rules vs. running state, the would-act ledger, kill records |
| [VERDICTS.md](VERDICTS.md) | Verdicts — pre-registered bands, named gates, cross-family judging, the owner ruling last |
| [RECEIPTS.md](RECEIPTS.md) | Receipts — verification discipline: live-state checks, read-backs, exact accounting |
| [REPAIRS.md](REPAIRS.md) | Repairs — failures converted into standing rules, not apologies |
| [FAILURE-PATTERNS.md](FAILURE-PATTERNS.md) | The catalog: 49 named failure patterns, each with its shape, its detection signal, and the rule it produced |
| [skills/mandate-check/SKILL.md](skills/mandate-check/SKILL.md) | Skill — attach and revalidate mandates |
| [skills/would-act-ledger/SKILL.md](skills/would-act-ledger/SKILL.md) | Skill — run observe mode for new autonomy |
| [skills/pre-registered-verdict/SKILL.md](skills/pre-registered-verdict/SKILL.md) | Skill — judge work against criteria frozen before the run |
| [skills/receipts-check/SKILL.md](skills/receipts-check/SKILL.md) | Skill — verify before claiming done |
| [skills/kill-record/SKILL.md](skills/kill-record/SKILL.md) | Skill — record rejected work so it stays rejected |
| [templates/](templates/) | Blank templates: would-act ledger, open-loops ledger, kill record, verdict sheet |
| [CHANGELOG.md](CHANGELOG.md) | Changes by version |
| [LICENSE](LICENSE) | MIT License |

## Getting started

Three ways in, in increasing order of commitment:

1. **Read it.** The five primitive files are short. The failure-pattern catalog is the fastest way to see whether this system matches the failures you actually have.
2. **Install the skills.** Copy any folder under [skills/](skills/) into your agent's skill directory. Each skill is a self-contained procedure that cites the manual section it implements. Start with [receipts-check](skills/receipts-check/SKILL.md) — it pays for itself on the first completion report.
3. **Give it to your agent.** Hand your agent this repository and tell it to adopt the system in phases (below), starting with an inventory of the mechanisms you already run. For each mechanism: keep yours if it suffices, integrate, or create new. Never run two ledgers for the same decisions.

### Adopting in phases

Adopt the way this system adopts anything: in bounded trials, judged at the end of each phase.

1. **Phase 0 — the record.** Separate your standing rules from your running state. Start the open-loops ledger. Cost: one sitting. Judge: are decisions findable a week later?
2. **Phase 1 — mandates and the would-act ledger.** Attach scope, strength, and source to accepted work. Run every new autonomy in observe mode for a fixed window and review the batch. Judge: did anything act outside a mandate during the window?
3. **Phase 2 — verdicts.** Pre-register bands for one recurring evaluation you already do. Add one cross-family judging seat. Judge: did a criterion move after a result, even once?
4. **Phase 3 — receipts.** Require evidence on completion reports for one workstream. Judge: how many "done" claims failed their read-back?
5. **Phase 4 — repairs.** Start converting corrections into standing rules the day they happen. Judge: does any corrected behavior recur within the month?

Each phase ends in a ruling, not a mood: keep, extend, or retire.

## The five primitives

They are not layers of an architecture; they are five habits that interlock.

1. **[Mandates](MANDATES.md)** — no work exists without its authorization attached: scope, strength, and source, revalidated after every interruption.
2. **[Ledgers](LEDGERS.md)** — decisions are written down before outcomes are known: standing rules kept separate from running state, a would-act ledger for ungranted autonomy, and kill records for rejected work.
3. **[Verdicts](VERDICTS.md)** — quality is judged against bars set in advance: pre-registered bands, named gates instead of composite scores, cross-family judging with disagreements preserved, and the owner ruling last.
4. **[Receipts](RECEIPTS.md)** — nothing is "done" without evidence that can be checked: live-state verification, read-backs, exact accounting, and a hard line between the proven and the claimed.
5. **[Repairs](REPAIRS.md)** — failures are converted into standing rules, not apologies: stops that halt everything, corrections encoded the day they happen, and delegated calls that get decided.

## Keeping pace with model updates

Codified mechanisms are sometimes said to become a shackle as base models improve. This system's answer is structural: every mechanism in it is subject to the same verdict discipline it applies to everything else.

- Mechanisms are judged periodically on effect and cost, and every judgment ends in a decision: keep, improve, strengthen, consolidate, or retire. No mechanism is left at "reviewed, nothing decided."
- A procedure the base model has learned to cover on its own is a retirement candidate like any other. The system's steady state is pruning, not accumulation — the total number of rules is itself an operating cost, and additions and removals are decided on the same ledger.
- Changes are tracked by version in [CHANGELOG.md](CHANGELOG.md), so what the system used to require — and why it stopped — stays readable.

## What this is not

- **Not a framework to install.** There is no code to run. The manual is a set of disciplines an owner and an agent maintain together, in plain files; the skills are documents your agent reads and follows.
- **Not a claim of autonomy.** The agent in this system does less on its own authority than most — deliberately. Its initiative is spent on preparation, verification, and options; its authority is spent only where a mandate says so.
- **Not a substitute for the owner's judgment.** The system exists because the owner's judgment is the scarce resource. Everything in it is designed to spend that judgment only on decisions that are actually the owner's to make — and to bring those decisions to the owner with the evidence already attached.

## Changelog

[CHANGELOG.md](CHANGELOG.md)

## Version

- Manual and skill pack: **v1.5** (2026-12-03) — see the changelog for what each version changed and why.

## License

Released under the MIT License. See [LICENSE](LICENSE).
