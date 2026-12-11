# Finite-state game laboratory — v0.1.0

A local, dependency-free HTML/CSS/JavaScript research prototype for continuous-time finite-state, finite-player games and their mean-field counterparts.

## Launch

Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari), keeping `style.css` and `app.js` in the same directory. Alternatively, open `standalone.html`, which embeds both source files. No server, package installation, internet connection or account is required. All numerical computations run in the browser. A static host can serve the same files if desired.

## Quick start

1. **Game builder** — select a preset or edit the running cost, terminal cost, transition graph, horizon and initial integer counts. Set whether a player excludes itself from the empirical measure. States are numbered 0 through d−1.
2. **Simulation** — select a behavioral rule and generate a trajectory. Press Play, scrub the timeline, or click a player. Use the population distribution, imbalance/simplex, accumulated costs and instantaneous drift to inspect the process.
3. **Learning** — choose an algorithm. The default N=20, d=2 game is suitable for finite-player damped best response. For restricted fictitious play, first reduce N to 12 or fewer (try 6). Click **Simulate learned behavior** to simulate the last evaluated policy or mixture.
4. **Experiments** — repeat trajectories or sweep initial offsets, N, or (T, η). The forward-law mode is available for two-state symmetric Markov feedback. Use the mean absolute imbalance phase statistic to distinguish concentration near the tie from symmetric branch selection.
5. Export game settings, sample trajectories and exact jump logs, or experiment/learning tables. The seed controls random sampling. To reproduce learned-policy experiments, rerun learning with the same game, algorithm, initialization, step, damping and iteration count; full learned policy import/export is not yet included.

## Mathematical specification

For N ≥ 2, d states, and enabled directed transitions, qᵢⱼ = η + aⱼ, where 0 ≤ aⱼ ≤ A; disabled edges have rate zero. Diagonal rates make each generator row sum to zero. With self-exclusion enabled, m is the empirical measure of the N−1 other players; otherwise it includes the focal player. Minimize expected running cost integrated from 0 to T plus terminal cost.

- Quadratic mode: `L = f(i,m,t) + c/2 * sumSq(a)`, c > 0.
- Custom mode: edit the full `L(i,m,a,t)` directly; rates of disabled edges and the focal state's own entry are zero. For HJB optimization, the custom action space is a finite Cartesian grid on enabled outgoing edges, not a continuous minimization.
- `g(i,m)` is the terminal cost. Explicit time dependence is permitted in running costs and manual policies, not in terminal costs.

Expression examples:

```text
-beta*m[i]
-beta*m[i]+0.5*c*sumSq(a)
-beta*m[i]+0.5*c*sumSq(a)+0.1*sin(t)
-gamma*m[i]
(i==0 ? 1 : 0) + beta*m[i]
max(0,beta*(m[j]-m[i]))
```

The last expression is for a manual transition rate; `j` is the destination. Expressions are evaluated by a small local parser (not JavaScript `eval`). Supported operators: `+ - * / % ^ **`, comparisons, logical operators, ternary, parentheses and array indexing. Functions: `min,max,abs,exp,log,sqrt,pow,sin,cos,tanh,floor,ceil,sum,sumSq`. Constants/variables: `i,m,t,N,d,T,beta,gamma,c,eta,cap,pi`; `a` is available in full running costs, `j` in manual rates. Use numeric outputs, not booleans. Array indices are zero-based. `N` is the total player count (not N+1); to reproduce a paper using n=N+1, enter n in this UI.

## Numerical methods and scope

### Simulation

Event-driven Gillespie-style sampling. For time-dependent inputs, time is frozen on user-chosen cells; rates are re-evaluated after each jump. With no explicit time dependence, this samples the specified bounded CTMC exactly up to floating-point arithmetic. The 101 regularly spaced samples are for charts; player states in playback also use the full jump log. Displayed accumulated costs are sampled, with terminal cost included only at T. The anticipatory rule freezes the current population and solves a small single-player HJB, so it is a heuristic.

### Finite-player damped best response

Under symmetric count-feedback policies, tag one player and use (i,k), with k the opponent count vector. There are d * binomial(N+d−2,d−1) tagged states. Each opponent transition uses the shared policy at that opponent's own state and opponent counts. Evaluate the current policy and solve the unilateral best response using backward explicit Euler with a step bounded by 0.8 divided by a total rate bound. Quadratic control uses the clipped analytic minimizer. Custom costs use a finite action grid and undamped grid-policy updates to preserve admissibility. The residuals compare expected costs of the current and best-response policies under the same discretization. The maximum over initial occupied tagged states and over all time-grid/tagged states is displayed separately. The last evaluated profile is retained, not an unevaluated final update. These numerical residuals are not rigorous continuous-time error certificates.

### Finite-player restricted fictitious play

For N≤12 and d≤3, each player maintains empirical weights on the library of fixed policies: stay, constant rate, myopic, crowd, avoid, and one favor-state policy per state. Opponent policies are independently sampled at the start of each episode. Each player estimates candidate expected costs against opponents' mixtures via common random seeds and updates empirical policy weights. This is a finite normal-form restriction with Monte Carlo best responses. Residuals are noisy and only relative to the library; a small residual does not imply full-game equilibrium.

### Mean-field flow fictitious play

A representative player best responds to a fixed averaged population flow. A forward Euler equation produces the induced flow, which is averaged with the historical flow. Reported unilateral gains concern the frozen flow; they do not establish finite-player NE. The displayed last evaluated policy is usable as a finite-population time/state policy for comparison.

### Forward probability law

For two-state symmetric Markov feedback, solve the finite birth–death forward equation on K=0,…,N with a positivity-preserving explicit Euler discretization. The solver is deterministic and conserves probability up to rounding. It is not an exact matrix-exponential computation. Independently mixed individual policies cannot use this count-only solver.

### Experiments

The strict state-0 majority event is K(T)>N/2, not necessarily the event of exiting along a limiting equilibrium branch. Tie and unique winner frequencies are distinguished. For offset sweeps, r=K(0)−N/2 must be integer for even N and half-integer for odd N. Wilson intervals quantify only independent Monte Carlo sampling uncertainty, not discretization or model error. The ensemble chart displays up to 60 trajectories; summaries include every completed trial. The phase map supports mean absolute imbalance, majority probability or tie frequency.

## Practical limits

- Up to 6 states; interactive individual playback up to 2,000 players, subject to work limits.
- Finite-player HJB: two or three states, nominal N≤300 or N≤60 respectively; grid size and runtime budget may impose tighter limits.
- Restricted finite-player fictitious play: N≤12, d≤3, with Monte Carlo work limits.
- Custom-cost mean-field HJB: at most three states; quadratic mode up to six.
- Forward law: two states only, with a grid work budget.
- Computation is on the main browser thread, yielding between learning iterations or experiment batches. Stop is cooperative and can take until the current computation finishes.
- Common noise, a general Nash solver, heterogeneous transition graphs, higher-dimensional simplex visualization, manual mid-trajectory perturbations, learned-policy serialization and full unrestricted finite-player fictitious play are not implemented in v0.1.0.

## Source layout

- `index.html` — semantic interface, form fields and tab panels.
- `style.css` — responsive styling and scientific visualization layout.
- `app.js` — parser, game specification, CTMC simulation, numerical solvers, experiment runner, plots and UI handlers.
- `standalone.html` — generated single-file distribution; edit the three source files and rebuild it when changing the project.
- `CHANGELOG.md` — release notes, tests, limitations and next steps.

Rebuild standalone manually by replacing the stylesheet link in `index.html` with an inline `<style>` containing `style.css` and the script tag with an inline `<script>` containing `app.js`.
