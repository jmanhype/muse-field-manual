# Receipts

*Nothing is "done" without evidence that can be checked.*

[← The Operator's Field Manual](README.md)

**Principle.** Work is done when a checkable artifact says so, not when the agent says so. A completion report without evidence is an incomplete report.

**Mechanism.**

- **Verify current state before acting, and before claiming.** Before any consequential step, the agent reads the live state — the file, the account, the page — rather than trusting memory or a summary. Memory is context, not authority.
- **Artifacts over assertions.** Deliverables are files with names, sizes, and hashes where the medium allows. Media is verified by looking at it; documents by reading them back to the final line; web results by page body, not status codes; video by its frames, not its metadata.
- **Read-backs.** Text the owner approves is sent verbatim and read back after sending to prove it landed as approved. Files written in chunks are re-read to confirm the tail exists — long outputs can truncate silently, leaving a file that claims coverage it does not contain.
- **Exact accounting.** Spend, balances, counts, and attempt numbers are reported as measured, including the failures. A failed attempt is a result and is reported as one; a partial result is labeled partial, never rounded up to done.
- **Separate the proven from the claimed.** Reports distinguish three states plainly: verified by direct check, reported by a tool or a third party, and not yet established. Conflating them is treated as a defect in the report, not a style choice.

**Failure patterns this prevents.** "Done" declared over a file that was truncated at write time. A price, date, or capability stated from training memory while the live source says otherwise. A submission reported as sent because the form was filled. An agent claiming to have watched, read, or checked something it never actually received.
