# WORLD PATTERN 2026-12-01 — Concurrency failure simulation in test cases for pipe

*ID: passage-138ba2de-a7db-48de-a062-bb6ec581f8c9*
*Created: 2026-12-02*

---

WORLD PATTERN 2026-12-01 — Concurrency failure simulation in test cases for pipeline state recovery — 2026-12-01

PRINCIPLE: Test cases for multi-stage pipelines should explicitly simulate process crashes at identified state-corruption windows (mid-write, mid-insertion, mid-handoff) to verify that partial state remains readable and doesn't corrupt downstream processing.

NARRATIVE: Fix (2) identified three crash windows in the pipeline where in-memory state could orphan without being persisted to tickets. Rather than relying on code review to verify safety, test cases were written that simulated crashes at each window and verified that tickets remained parseable afterward. All three test cases initially failed on the unchanged code, revealing that the system design had not actually protected those boundaries. This pattern differs from normal unit testing: it's not testing happy-path execution but rather verifying that partial execution states don't corrupt permanent records. The discovery that "the ticket remains readable" is a property that must be tested, not assumed.
