# WORLD PATTERN 2026-11-27 — Domain expert historical decisions as validation data

*ID: passage-e22c6ff2-50ee-42ab-b19e-5be8ec06942d*
*Created: 2026-11-29*

---

WORLD PATTERN 2026-11-27 — Domain expert historical decisions as validation dataset — 2026-11-27

PRINCIPLE: When building automated systems to replace or augment domain expert workflows, backtesting against the expert's historical decisions often reveals that the expert's heuristics are locally optimal in ways pure metric optimization can miss.

NARRATIVE: Daimon built a tour-ordering algorithm that scores routes by total drive time and selects the minimum. This should theoretically beat Amos's intuitions about optimal ordering. When backtested against 23 of Amos's real historical multi-stop showings (3–8 stops each), the algorithm agreed within 5 minutes on 18 of 23, and agreement reached 17 of 23 when constraining the first stop (where the client is met). Rather than interpreting disagreement as the algorithm finding better routes, the data revealed that Amos's intuitions are sound and that aggressive optimization of minor differences produces worse outcomes than honoring the domain expert's heuristic feel. The pattern: use historical expert decisions as a validation dataset to prevent over-optimization and to identify where optimization metrics diverge from real-world quality.
