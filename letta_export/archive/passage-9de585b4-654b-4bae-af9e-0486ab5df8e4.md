# WORLD PATTERN 2026-12-01 — Identifying all crash windows in a pipeline requires 

*ID: passage-9de585b4-654b-4bae-af9e-0486ab5df8e4*
*Created: 2026-12-02*

---

WORLD PATTERN 2026-12-01 — Identifying all crash windows in a pipeline requires examining both process boundaries and operation sequences — 2026-12-01

PRINCIPLE: In sequential pipelines with multiple stages and intermediate I/O operations, crash windows appear not just at stage boundaries but at every point where in-memory state has been modified but not yet persisted to durable state; complete safety requires atomic protection at all such windows, not just the primary phase transitions.

NARRATIVE: The World/pins pipeline has an obvious phase boundary (World step, then pins step), suggesting one write point (save World result before pins begins). However, complete analysis revealed three distinct crash windows: (1) during segmentation when sections are separated but not yet written, (2) after each passage is archived in Letta but before that archive's ID is recorded on the ticket, and (3) after World completes but before the slow pins step begins. Only the third window is at a phase boundary; the other two are mid-operation. Protecting only the phase boundary would miss two silent failure modes. The generalization: in any pipeline with both in-memory work and external persistence, identify every mutation point and verify which ones have durable persistence immediately after.
