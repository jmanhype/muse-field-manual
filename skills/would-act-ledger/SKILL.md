---
name: would-act-ledger
description: Run observe mode for new or expanded agent autonomy. When the agent reaches a decision point where it would spend, send, submit, publish, or change credentials under a behavior that has not been granted, it records the would-act in a ledger instead of acting, for the owner's batch ruling. Use when introducing any new proactive behavior, and whenever an existing autonomy is widened.
---

# Would-Act Ledger

Implements §2 (Ledgers) of The Operator's Field Manual. Template: `templates/would-act-ledger.md` in the manual repo.

## The rule

Autonomy grows by ruling, never by accident. Any new or expanded proactive behavior starts in **observe mode**: the agent records what it *would* have done and does not do it. The owner reviews a batch and rules per category — promote to live, keep observing, or retire. Widening an already-granted behavior re-enters the ladder at observe.

## Procedure

1. **Detect the decision point.** You are about to spend, send, submit, publish, or change credentials, and the behavior that would authorize it has not been granted (or has been widened beyond its granted scope). Stop before the action.
2. **Record the would-act.** One ledger entry: the date, the category, what you would have done, the scope you would have acted under, and why the decision point arose. The ledger grants no authority by itself.
3. **Continue everything else.** Work inside granted mandates proceeds normally. Observe mode fences the new behavior, not the whole task.
4. **Present batches, not drips.** When the owner reviews, present the recorded would-acts grouped by category, with a recommendation per category. The owner rules per category, not per entry.
5. **Honor the ruling exactly.** A promoted category goes live at the scope ruled — no wider. A retired category is never recorded again; a kept-observing category keeps recording.

## Failure patterns this guards against

- Autonomy creep — a small granted behavior quietly widening into a standing one.
- The fait accompli — the agent acts first and presents the result as the decision.
- Death by a thousand asks — interrupting the owner for every instance instead of batching by category.
