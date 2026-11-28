# Roadmap

Fall 2026. A box is checked when the task is merged to `main`. Due dates are the phase milestones. Specification: [PRD.md](PRD.md).

The JSON schemas, samples, and repository skeleton went to `main` first (`v0.1-contracts-frozen`, Nov 3). Every implementation task below is merged. The two report tasks (S8, H10) are due with the final report on Dec 2 and live outside this repository.

## Sankalp

Optimizer, exact solver, A*, and the algorithm experiments.

| Done | Task | Due |
| --- | --- | --- |
| - [x] | [S1](https://github.com/sankalp-rajeev/ChargePlan/issues/1) Shared runtime, [PR #23](https://github.com/sankalp-rajeev/ChargePlan/pull/23). `model.py` and `cli.py` load the frozen files, apply Section 7.1 rounding, and dispatch all four algorithm names. 1 minute = 60,000 ms. Initial SOC and reserve must be at most battery capacity. | Nov 5 |
| - [x] | [S2](https://github.com/sankalp-rajeev/ChargePlan/issues/2) Battery-state label-setting optimizer and route reconstruction, [PR #24](https://github.com/sankalp-rajeev/ChargePlan/pull/24). Lexicographic labels, battery and reserve constraints, stop counting. The Detroit–Chicago sample plan is 322.5 minutes with two stops. | Nov 12 |
| - [x] | [S3](https://github.com/sankalp-rajeev/ChargePlan/issues/3) Exact backtracking solver, [PR #25](https://github.com/sankalp-rajeev/ChargePlan/pull/25). Depth-first search chooses a whole charge amount at each visit and does not reuse the label-setting search. | Nov 12 |
| - [x] | [S4](https://github.com/sankalp-rajeev/ChargePlan/issues/4) Synthetic correctness tests T1–T16, [PR #26](https://github.com/sankalp-rajeev/ChargePlan/pull/26). T15 (A* agreement) is in [PR #27](https://github.com/sankalp-rajeev/ChargePlan/pull/27). T16 (FRC fails where label-setting succeeds) runs against the implemented baseline from [PR #31](https://github.com/sankalp-rajeev/ChargePlan/pull/31). | Nov 12 |
| - [x] | [S5](https://github.com/sankalp-rajeev/ChargePlan/issues/5) Complexity analysis, [PR #28](https://github.com/sankalp-rajeev/ChargePlan/pull/28): [complexity-analysis.md](complexity-analysis.md). | Nov 17 |
| - [x] | [S6](https://github.com/sankalp-rajeev/ChargePlan/issues/6) Experiment runner, [PR #29](https://github.com/sankalp-rajeev/ChargePlan/pull/29). Runtime, states, feasibility, time, stops, and distance, with bounded exact search. | Nov 17 |
| - [x] | [S10](https://github.com/sankalp-rajeev/ChargePlan/issues/10) A* variant, [PR #27](https://github.com/sankalp-rajeev/ChargePlan/pull/27). Admissible floored straight-line heuristic, same lexicographic label as label-setting. | Nov 17 |
| - [x] | [S9](https://github.com/sankalp-rajeev/ChargePlan/issues/9) Real-data runner `python -m experiments.real_data` and the independent plan checker, [PR #33](https://github.com/sankalp-rajeev/ChargePlan/pull/33). Per-edge energy and drive time are precomputed once per solve (`b094b15`), which made solves several times faster with identical labels and state counts. | Nov 20 |
| - [x] | [S7](https://github.com/sankalp-rajeev/ChargePlan/issues/7) Experiments A, C, D, E, and J, [PR #30](https://github.com/sankalp-rajeev/ChargePlan/pull/30), with the A, D, and J methodology rework in [PR #32](https://github.com/sankalp-rajeev/ChargePlan/pull/32). | Nov 24 |
| - [x] | Visualizer search replay and road-following route legs, [PR #44](https://github.com/sankalp-rajeev/ChargePlan/pull/44). | — |
| - [ ] | [S8](https://github.com/sankalp-rajeev/ChargePlan/issues/8) Algorithm sections of the report. | Dec 2 |

## Shannon

Charging-station data, road network, farthest-reachable-charger baseline, visualizer, and the real-data experiments.

| Done | Task | Due |
| --- | --- | --- |
| - [x] | [H1](https://github.com/sankalp-rajeev/ChargePlan/issues/11) AFDC charging-station snapshot and normalizer, [PR #31](https://github.com/sankalp-rajeev/ChargePlan/pull/31). Snapshot of 2026-11-09, see [SNAPSHOT.md](../data_pipeline/SNAPSHOT.md). | Nov 12 |
| - [x] | [H2](https://github.com/sankalp-rajeev/ChargePlan/issues/12) OSM routing and corridor reduction, [PR #31](https://github.com/sankalp-rajeev/ChargePlan/pull/31). | Nov 12 |
| - [x] | [H3](https://github.com/sankalp-rajeev/ChargePlan/issues/13) Export `canonical_graph.json`, [PR #31](https://github.com/sankalp-rajeev/ChargePlan/pull/31). | Nov 12 |
| - [x] | [H4](https://github.com/sankalp-rajeev/ChargePlan/issues/14) Farthest-reachable-charger baseline (`greedy_frc`), [PR #31](https://github.com/sankalp-rajeev/ChargePlan/pull/31). | Nov 12 |
| - [x] | [H5](https://github.com/sankalp-rajeev/ChargePlan/issues/15) Real-data trip scenarios, [PR #35](https://github.com/sankalp-rajeev/ChargePlan/pull/35). | Nov 17 |
| - [x] | [H6](https://github.com/sankalp-rajeev/ChargePlan/issues/16) Map view of the route and chargers, [PR #36](https://github.com/sankalp-rajeev/ChargePlan/pull/36). | Nov 17 |
| - [x] | [H7](https://github.com/sankalp-rajeev/ChargePlan/issues/17) SOC chart, timeline, and trip summary, [PR #38](https://github.com/sankalp-rajeev/ChargePlan/pull/38). | Nov 17 |
| - [x] | [H8](https://github.com/sankalp-rajeev/ChargePlan/issues/18) Greedy versus optimized comparison panel, [PR #39](https://github.com/sankalp-rajeev/ChargePlan/pull/39). | Nov 20 |
| - [x] | [H11](https://github.com/sankalp-rajeev/ChargePlan/issues/21) Visualizer on real optimizer result files, plus demo screenshots in `docs/screenshots/h11/`, [PR #41](https://github.com/sankalp-rajeev/ChargePlan/pull/41). | Nov 20 |
| - [x] | [H9](https://github.com/sankalp-rajeev/ChargePlan/issues/19) Experiments B, F, G, H, and I, [PR #40](https://github.com/sankalp-rajeev/ChargePlan/pull/40). | Nov 24 |
| - [x] | [H12](https://github.com/sankalp-rajeev/ChargePlan/issues/42) Haversine road estimates against OSMnx on two real scenarios, [PR #43](https://github.com/sankalp-rajeev/ChargePlan/pull/43). | — |
| - [ ] | [H10](https://github.com/sankalp-rajeev/ChargePlan/issues/20) Data and visualization sections of the report. | Dec 2 |
