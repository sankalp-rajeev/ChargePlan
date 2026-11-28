# ChargePlan

EV charging-aware route optimizer for CIS 505 (Fall 2026, University of Michigan–Dearborn).

Given a road graph of an origin, a destination, and candidate charging stations, ChargePlan finds the trip that minimizes driving time plus charging time, choosing where to stop and how much to charge at each stop. The search runs over a battery-expanded state graph whose states are (location, discretized battery level, charging flag). Four algorithms share one input and output format:

- **Label-setting** (`label_setting`): Dijkstra-style search with lexicographic labels (time, stops, distance).
- **A\*** (`astar`): the same search ordered by an admissible, consistent straight-line-time heuristic. It returns the same label as label-setting.
- **Exact backtracking** (`exact`): depth-first enumeration of charge amounts, used as a correctness oracle on tiny instances.
- **Farthest-reachable-charger baseline** (`greedy`, written as `greedy_frc`): the simple greedy rule the optimizer is compared against.

Full specification: [docs/PRD.md](docs/PRD.md). Task history and pull requests: [docs/roadmap.md](docs/roadmap.md). Complexity bounds: [docs/complexity-analysis.md](docs/complexity-analysis.md). Experiment methods and full results: [experiments/README.md](experiments/README.md).

## Team

- **Sankalp Rajeev**: optimizer (label-setting), A\*, exact solver, experiments A, C, D, E, and J, the independent plan checker, and the search-replay animation.
- **Shannon Mendonca**: AFDC data pipeline, FRC baseline, experiments B, F, G, H, and I, OSM validation, and the Streamlit visualizer.

## Install

Python 3.11.

```text
python -m pip install -r requirements.txt
```

`requirements.txt` covers the optimizer, the tests, and the visualizer (Streamlit, which also installs Altair, and Folium). OSMnx is optional and only needed for real road routing and the H12 OSM validation: `python -m pip install -e ".[roads]"`.

## Run

```text
make test            # python -m pytest
make experiments     # python -m experiments.run_all  -> results/*.csv, results/*.json, plots/*.png
make demo            # python -m visualizer.app       -> Streamlit app on the bundled sample and mock results
make real-results    # python -m experiments.real_data --scenarios data/processed --out results/real
make demo-real       # python -m visualizer.app --scenarios data/processed --results results/real
```

Each target is a single Python command (shown after `#`), so the commands also work where `make` is not installed. `make experiments` takes about a minute (62 s on an Intel Core i9-14900HX). `make real-results` and `make demo-real` need the real-data scenarios in `data/processed` (see below).

Any algorithm on any graph, through the shared CLI:

```text
python -m optimizer.cli --algorithm {label_setting,astar,greedy,exact} \
    --graph data/synthetic/canonical_graph.json \
    --config data/synthetic/trip_config.json \
    --out algorithm_result.json
```

On the bundled Detroit–Chicago sample, label-setting, A\*, and exact all return the 322.5-minute, two-stop plan, and the FRC baseline returns a 344.1-minute plan. Exit code 0 covers both feasible and infeasible trips. Unreadable or invalid inputs exit non-zero. Exact search has no size guard of its own and is meant for graphs of a few nodes.

The visualizer shows the route map, trip summary, SOC chart, drive/charge timeline, and the greedy-versus-optimized comparison. It reads precomputed result files. Its optional "Animate the search on the map" toggle re-runs label-setting or A\* with a trace and replays the search. Route legs are drawn along real roads for display only (OSRM, cached in `.route_cache/`), and it falls back to straight lines offline. `make demo-real` opens a scenario browser over `results/real`. To open one scenario directly: `python -m visualizer.app --scenario multi_stop_detroit_chicago --optimizer astar`.

## Real data

`data/raw/` and `data/processed/` are gitignored. The real-data scenarios are built from a dated snapshot of the NREL AFDC charging-station API (Michigan, Ohio, Indiana, Illinois; snapshot of 2026-11-09). [data_pipeline/SNAPSHOT.md](data_pipeline/SNAPSHOT.md) has the download command, the file's SHA-256, and the H1–H5 pipeline. With the snapshot in `data/raw/`:

```text
python -m data_pipeline --snapshot data/raw/afdc_ev_midwest_2026-11-09.json --out data/processed --backend haversine
```

This writes five scenarios (no charge, one stop, multi-stop, mixed charger speeds, sparse chargers on the Detroit–Ann Arbor, Detroit–Cleveland, and Detroit–Chicago corridors). The default `haversine` backend estimates road distance as 1.25 times the straight line at 55 mph. Experiment H12 in [experiments/README.md](experiments/README.md) compares that estimate with OSMnx routes on two scenarios. Tests that need these files skip when they are absent.

## Results

From `make experiments` at seed 505. Full tables, methods, and limitations are in [experiments/README.md](experiments/README.md).

- **Correctness (Experiment A).** On 200 designed graphs small enough to enumerate, label-setting, A\*, and the exact solver agree on feasibility and on the full (time, stops, distance) label: 0 mismatches. 160 graphs are feasible, 120 need charging, and 40 are infeasible.
- **A\* against label-setting (Experiment J).** On 216 synthetic networks, A\* returns the same label on all 216 and expands a median 17.2% fewer states (interquartile range 13.1–23.3%, from 1.3% to 43.2%). The saving is largest on straight corridors with one road speed and smallest on detoured roads with mixed speeds. **A\* is not faster in wall-clock time.** Its median runtime ratio over label-setting is 1.07 (IQR 0.93–1.18), the pooled ratio is 0.99, and A\* was slower on 136 of the 216 instances (63%), so on this suite the states it saves do not turn into a runtime saving. Expanded states are the reproducible measurement. Runtime is noisy and machine-dependent.
- **Optimizer against the FRC baseline (Experiment B).** Of 270 synthetic corridor instances, 267 are solved by both algorithms and 3 by neither. The optimizer is never slower than the baseline, and its trips are a median 13.4% faster (pooled 14.5%).
- **Other sweeps.** C (SOC step), D (charger count), E (battery capacity), F (initial SOC), G (charger density), H (charger speed), and I (the five real scenarios) are in [experiments/README.md](experiments/README.md), with the plots in `plots/`.

`results/` and `plots/` are gitignored. Re-run `make experiments` to regenerate them. Runtimes depend on the machine. States, labels, and plans repeat exactly for a fixed seed.

## Repository layout

```text
contracts/            JSON schemas: canonical graph, trip config, algorithm result (v0.1, frozen)
optimizer/            model.py (loading, discretization), cli.py, battery_state_optimizer.py (label-setting
                      and A*), reconstruction.py, exact_solver.py, greedy_baseline.py (FRC)
data_pipeline/        AFDC stations, corridor reduction, road metrics, canonical-graph export, H5 scenarios
visualizer/           Streamlit app: map, SOC chart, timeline, comparison, scenario browser, search replay;
                      mock_results/ for the default demo
experiments/          run_all (A–J), real_data (S9 runner), plan_check, osm_validation (H12), suites, plots
tests/                pytest suite: contracts, synthetic T1–T16, solver agreement, pipeline, visualizer
data/synthetic/       frozen schema samples (Detroit–Chicago)
data/raw/             AFDC snapshot (gitignored)
data/processed/       H5 scenarios (gitignored)
results/, plots/      experiment output (gitignored)
docs/                 PRD, roadmap, complexity analysis, H11 visualizer screenshots
```

## Contracts (v0.1, frozen)

The schemas in `contracts/` and the samples in `data/synthetic/` are frozen at v0.1. A contract change needs both teammates and a version bump.

Label time is stored as integer milliseconds inside the search (1 minute = 60,000 ms, rounded half up), so `(time_ms, stops, distance)` compares with ordinary tuple order and no float tolerance. Result JSON reports minutes. Section 7.1 of the PRD fixes the battery rounding: capacity and initial energy round down to the SOC step, and reserve and edge energy round up, so a plan the model accepts is feasible in real energy.
