# WORLD PATTERN 2026-11-30 — Explicit vs. inferred association in batch-oriented w

*ID: passage-b72b350a-1c6f-4305-a9fc-a88b8baa5ab2*
*Created: 2026-12-01*

---

WORLD PATTERN 2026-11-30 — Explicit vs. inferred association in batch-oriented workflows — 2026-11-30

PRINCIPLE: When a batch operation produces results that need association with contextual dimensions (projects, owners, priority levels), explicit association passed at invocation time is more reliable than inference from operational context.

NARRATIVE: The pins-detection prompt needs to link detected items to projects, so they can be organized and tracked correctly. Two approaches: (1) pass explicit project context to the detection prompt before it runs, or (2) have the detection system infer the project from conversation content. Explicit passing means the detection logic is clean and projects are correct by design. Inference means the detection system must disambiguate whether conversation is about one project or multiple, must handle edge cases (cross-project discussion), and may systematically misattribute results. For the pins workflow, explicit project ID passing at invocation time is more reliable. This generalizes to any system where batch operations need categorical associations: the association should flow in with the invocation, not be reconstructed from the data being processed.
