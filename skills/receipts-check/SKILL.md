---
name: receipts-check
description: Verify before claiming done. Use when completing any deliverable, reporting any result, or stating any fact the owner will act on. Covers live-state verification, artifact read-backs, byte-level comparison, exact accounting, and separating the proven from the claimed in reports.
---

# Receipts Check

Implements §4 (Receipts) of The Operator's Field Manual.

## The rule

Work is done when a checkable artifact says so, not when the agent says so. A completion report without evidence is an incomplete report.

## Procedure

1. **Verify current state before acting, and before claiming.** Read the live state — the file, the account, the page — rather than trusting memory or a summary. Memory is context, not authority.
2. **Verify the artifact, not its description.** Documents: read them back to the final line. Media: look at it; video by its frames, not its metadata. Web results: by page body, not status codes — a redirect or a 200 proves the edge answered, not that the thing behind it works. Uploads and transfers: compare size or hash on both sides; a success response is not a receipt.
3. **Read back what was sent.** Text the owner approved goes out verbatim and is read back after sending to prove it landed as approved.
4. **Mind silent truncation.** Long files written in chunks can end early without error. Re-read the tail before citing a file's coverage.
5. **Account exactly.** Spend, balances, counts, and attempt numbers are reported as measured, including the failures. A failed attempt is a result. A partial result is labeled partial, never rounded up to done.
6. **Label the proof level.** Every report distinguishes: verified by direct check / reported by a tool or third party / not yet established. Conflating them is a defect in the report, not a style choice.

## Failure patterns this guards against

- Done from a surface signal — recovery claimed from a status code while the app behind it is down.
- The report trusted over its packet — a delegated worker's framing relayed without checking what it summarizes.
- Contact claimed with material never received — a video "watched," a price "checked," a capability "confirmed" that never actually arrived.
- The truncated record — a file cited for sections its missing tail never contained.
