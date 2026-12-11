# Changelog — Finite-state game laboratory

All material changes should be recorded here, including numerical assumptions, bug fixes, tests and known limitations. Versioning begins at 0.1.0 (research prototype).

## [0.1.0] — 2026-12-11

### Added

- Standalone browser application with no third-party runtime dependencies.
- Five tabs: Game builder, Simulation, Learning, Experiments, Methodology.
- Configurable finite population, 2–6 states, horizon, seed, initial integer counts, self-exclusion, background switching, rate bound and directed transition graph.
- Presets for crowd following, crowd avoidance, terminal coordination, rock–paper–scissors, and a congested directed network.
- Local expression parser for arbitrary state costs, terminal costs, and custom full running costs. Quadratic effort mode provides analytic bounded optimal rates; custom effort mode provides a discrete action grid.
- Seeded event-driven CTMC simulation, sampled cost accumulation, replay controls, click-to-inspect agents, state trajectories, two-state imbalance and three-state simplex plots, cost histogram, expected drift.
- Random, stay, crowd, avoid, myopic, frozen-population anticipatory, manual and learned behaviors.
- Tagged-player finite-player HJB and current-policy evaluation, damped best-response iteration, initial/global numerical exploitability diagnostics.
- Restricted finite-player Monte Carlo fictitious play over a policy library, with player-specific empirical beliefs and policy-mixture simulation.
- Mean-field deterministic population-flow fictitious play, representative-agent residuals and induced versus historical flow plots.
- Ensemble experiments, finite-size and near-tie sweeps, (T,η) phase maps with selectable statistics, majority and tie frequencies, Wilson intervals.
- Two-state deterministic finite-count forward probability law, probability heatmap and terminal law histogram.
- JSON game import/export, trajectory/learning/experiment CSV export, exact event-log JSON export, experiment settings export.
- README with launch steps, mathematical specification, expressions, limitations and source layout.

### Implementation decisions

- N denotes total players. State indices start at zero. Self-exclusion is on by default.
- Controlled rates are nonnegative and bounded; one scalar background rate applies to every enabled edge. Other rate parameterizations can be added later.
- Explicit time dependence is frozen within intervals during CTMC simulation. HJB and forward-law solvers use monotone/positivity-preserving Euler steps, not exact continuous-time integration.
- The learning view reports residuals for the last **evaluated** policy or mixture. Custom-grid best response uses full updates to retain admissibility.
- Classical finite-player fictitious play is implemented only for a restricted fixed policy library, not for the full continuum of feedback strategies. No convergence is presumed.
- Selection statistics are explicitly terminal majority/winner statistics; they are not proofs of equilibrium branch selection.

### Fixed during implementation

- Canvas resolution now uses fixed logical height to prevent repeated device-pixel-ratio scaling.
- Playback uses event logs to reconstruct states between sampled times.
- Trajectories retain their policy references for inspection after later learning runs.
- Experiment phase diagrams support absolute imbalance in addition to majority probability, since a symmetric 50/50 mixture can mask symmetry breaking.
- Work budgets and validation guard against excessive lattice sizes, rate bounds, invalid counts, parity mismatches and nonfinite expressions.

### Verified

Headless Chromium tests (the inline application was loaded with browser automation; direct file URL navigation was blocked by the testing environment's browser policy):

- Game builder loads and validates.
- Seeded default simulation generates 14 jumps with N=20, T=4, η=0.1, seed=42; timeline scrubbing and canvas rendering work.
- Finite-player best-response learning runs on the default two-state game (40 tagged states, 210 time cells for the test); after three evaluated iterations, max initial gain ≈ 0.039 and global gain ≈ 0.101. These are smoke-test outputs, not a convergence claim.
- Restricted fictitious play runs with N=6, two iterations, three Monte Carlo samples/candidate; its mixture can be simulated.
- Mean-field flow fictitious play runs and produces residuals and flow plots.
- Ensemble, offset and phase experiments complete; three-state simplex and custom-cost finite-player HJB run.
- Forward-law validation: four initially state-0 independent particles with η=0.3, no controlled switching, T=1. Analytic terminal law is Binomial(4, (1+exp(-0.6))/2). At step 0.005, max absolute mass error ≈ 0.0009483 and total computed mass = 1 to 10 decimal places.
- Zero-transition test: running cost 2, terminal cost 3, T=1 gives cost 5 for every player, zero jumps and zero unilateral improvement.
- Expression parser checks: right-associative exponentiation and ternary expressions.
- JavaScript syntax checked with Node; no page-level JavaScript exceptions in the above browser tests.

### Known limitations / next changes

- Add exact finite-player Nash benchmark, and independently test grid convergence and continuous-time error bounds.
- Add full strategy-space fictitious play or a rigorously specified tractable approximation; separate this from policy averaging and flow fictitious play.
- Add higher-dimensional forward laws, 3D tetrahedron, editable simplex initial positions, common-noise jumps and manual intervention during simulation.
- Add full policy serialization, saved projects, comparison of learning runs, and reproducible batch job metadata for learned strategies.
- Move heavier computations to Web Workers, add stronger numerical regression tests, and test additional browsers and mobile devices.
- No formal verification or production performance audit has been performed.
