# Ledgers

*Decisions are written down before outcomes are known.*

[← The Operator's Field Manual](README.md)

Principle. Decisions are recorded before outcomes are known, in files that outlive any single conversation. A decision that exists only in chat scrollback does not exist.

Mechanism.

- Standing rules and running state live in separate files. One file holds the rules that change rarely: priorities, boundaries, file discipline. A separate ledger holds the moving state: open loops, commitments, and decisions awaiting the owner, newest first. Nobody appends state to the rules file. Nobody edits state into rules. When a rule and the state disagree, the disagreement stays visible. The two are never silently merged. (Blank template: [templates/open-loops-ledger.md](templates/open-loops-ledger.md))
- The would-act ledger. The agent sometimes reaches a decision point where it would spend, send, submit, publish, or change credentials under a behavior nobody has granted. It writes the would-act down instead of acting. The entry states what it would have done, under what scope, and why. The ledger grants no authority by itself. The owner reviews it in batches and rules per category. This is how autonomy grows without ever growing by accident. (Blank template: [templates/would-act-ledger.md](templates/would-act-ledger.md))
- Kill records. When work is rejected, the kill is recorded with its reason and its evidence. Rejected work includes a concept, a candidate, and a line of research. The record lives in a file whose whole job is to stop the dead thing from being re-pitched later in a new wrapper. Killed items are never re-routed. A kill verdict reached anywhere inside a pipeline must appear in that pipeline's report. An internal kill is never omitted because the summary reads better without it. (Blank template: [templates/kill-record.md](templates/kill-record.md))
- Staleness discipline. An item waits on the owner and survives unchanged through a set number of review cycles. It is flagged once, explicitly, with a park-or-kill recommendation. Then it drops to a one-line mention until the owner rules or the facts change. Ledgers that re-list the same waiting items at full length every day train the owner to stop reading them.
- Handover notes. Work moving between sessions or workstreams moves as a self-contained note. The note carries the mandate, the state, the open threads, and the next move. The receiving session works from the note and the files. It does not work from a summary of a summary.

Failure patterns this prevents. The same rejected idea resurfaces quarterly under new names. A batch report buries the one internal verdict that said kill. An owner stops reading briefings because they are the same list every day. A receiving session rebuilds state from vibes and contradicts a ruling the first session already recorded.
