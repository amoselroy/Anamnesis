# WORLD PATTERN 2026-12-01 — A failed AI step must not look like "nothing to add" 

*ID: passage-d82dc89c-bc8f-4bfd-9fb6-3143ceb90d85*
*Created: 2026-12-01*

---

WORLD PATTERN 2026-12-01 — A failed AI step must not look like "nothing to add" — 2026-12-01

PRINCIPLE: When a step can legitimately return nothing, only an explicit 'nothing' token may mean nothing; a missing, empty or unreadable reply is a failure that must stay visible and retryable.

NARRATIVE: The archive worker's World step asks the AI for new lessons from a session and treats the answer NONE as 'nothing novel'. The code also treated every other non-answer the same way: a failed call, an empty reply with no assistant text, or a reply in a shape the strict parser could not read (for example bold titles or a preamble) all ended in the log line 'WORLD SKIP - nothing novel', the step counted as done, and the ticket was renamed finished. The raw reply was never saved, so afterwards nobody could tell a real NONE from a failure. On 2026-12-01 a session was skipped this way, yet a read-only replay of the same prompt returned real entries. Which kind of non-answer happened live cannot now be known, which is itself part of the lesson. The skip rate had been a steady 55-60% since June with no step change, so the loss was invisible in the numbers. The fix has three parts: only an explicit NONE means nothing; formatting noise is repaired before parsing; and anything else is a counted failure that keeps the ticket pending, stores the raw reply on it, and sets the ticket aside after three tries with a line at the next startup. This generalises to any pipeline stage whose valid output can be empty: make 'empty' an explicit value the producer must state, and treat silence as an error.
