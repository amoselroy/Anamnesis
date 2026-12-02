# WORLD PATTERN 2026-12-01 — Raw response storage on work tickets enables post-fac

*ID: passage-80dff25b-3b4b-4714-b370-dae1b503cf9c*
*Created: 2026-12-01*

---

WORLD PATTERN 2026-12-01 — Raw response storage on work tickets enables post-facto failure diagnosis — 2026-12-01

PRINCIPLE: Storing the raw external service response as a field on operational state (work tickets) enables retrospective inspection of what the service actually returned without creating separate storage.

NARRATIVE: When World generation was suspected of losing valid entries, the logs showed only "nothing novel" but could not distinguish whether that meant the LLM returned the string "NONE", returned empty text, or returned unparseable structure. Without access to the actual response, diagnosis was impossible. The fix stores the first 4000 characters of the LLM's raw reply in a `world_raw` field on the done-ticket JSON itself — no new file, just an additional string field on the existing ticket object. When a ticket later appears to have failed silently, the operator can open the ticket file and inspect what the service actually said. This pattern — using the operational state object itself as lightweight diagnostic storage — generalizes beyond World steps: any step that depends on parsing external API responses can include a raw-response field for post-failure inspection, transforming "it failed but I don't know why" into "here's exactly what the service sent."
