# WORLD PATTERN 2026-11-30 — Context availability gaps between structural declarat

*ID: passage-57f99982-556d-46f8-aaf4-caf6d295bde5*
*Created: 2026-12-01*

---

WORLD PATTERN 2026-11-30 — Context availability gaps between structural declaration and runtime loading — 2026-11-30

PRINCIPLE: Files listed in a memory block's external projection structure are not automatically loaded into context; structural inclusion does not guarantee runtime accessibility.

NARRATIVE: During pins-migration planning, MemShepherd Agent verified whether it could access engagements/pins.md, which is listed in the external projection structure. Despite the file's presence in the declared structure, neither the pins content nor any memory blocks at all were loaded in the agent's context. The gap revealed that structural inclusion and runtime injection are independent mechanisms — a block can be declared as external but not actually loaded unless explicitly activated by the system. This matters for systems where multiple agents share the same memory infrastructure: a file can be part of the architecture (listed in projection) while actually being inaccessible to a particular agent at a particular moment, creating false assumptions about what context is available. For future sessions, structural listings should not be confused with operational availability; visibility must be verified at runtime, not assumed from configuration.
