# Game Theory Playground

A single-file, dependency-free HTML app for exploring game theory. Save `game_theory_playground.html` and open it in any modern browser. It uses vanilla HTML, CSS, JavaScript and inline SVG only, with no server, build step or external assets.

## How it works

**Select a game, then explore a concept.** The library home screen shows a card with an original SVG for each game. Opening a game shows a workspace with the game's illustration, scenario, rules, strategies and live payoff matrix at the top. Choose any of the eight concepts below it. The game stays active as you switch concepts, and your payoff edits carry over.

### Games

| Core | More |
|---|---|
| Prisoner's Dilemma, Coordination, Battle of the Sexes, Matching Pennies | Stag Hunt, Chicken, Rock Paper Scissors, Investment (3×3), Custom Matrix Lab |

Every game can be resized from 2×2 to 10×10, with a different strategy count per player. You can rename strategies, edit or randomize payoffs, and reset to defaults. Inputs are validated (numbers from −1000 to 1000).

### Concepts

1. **Payoff Matrix**: edit, resize, inspect a profile, and compare individual incentives with the collective outcome.
2. **Best Response**: fix an opponent strategy, see all optimal replies (including ties), step through best-response dynamics, and view best-response curves for 2×2 games.
3. **Nash Equilibrium**: all pure equilibria, a table of unilateral deviations, and a comparison with alternative outcomes.
4. **Multiple Nash Equilibria**: lists every pure equilibrium and explains how they differ. If there is one or none, it says why, and does not invent more.
5. **Dominant & Dominated Strategies**: strict and weak dominance with payoff comparisons, plus iterated elimination.
6. **Mixed Strategy Equilibrium**: closed-form probabilities for 2×2 games, support enumeration for larger games, indifference conditions, and an interactive demo.
7. **Evolutionary Game Theory**: replicator dynamics (RK4), a discrete replicator, or finite-population imitation with mutation. It has start, pause, resume, step and reset controls, plus charts and a per-strategy summary.
8. **Evolutionarily Stable Strategy**: an exact ESS test, an invasion experiment and a phase plot.

## Design principles

- **One source of truth.** The active game lives in `state.games[id]`, accessed through `G()` and `cur()`. Every concept reads from it, so no concept has its own example data.
- **General algorithms.** Best responses, equilibrium detection and dominance work for any m×n matrix, with ties handled. Nothing is hardcoded to a game, except optional "In this game" notes. Those notes appear only while the payoffs are the defaults.

## Code layout (inside the HTML file)

| Section | Contents |
|---|---|
| Engine (`GT`) | Pure functions with no DOM: best responses, pure and mixed Nash, dominance, ESS test, replicator models |
| UI helpers | Number validation, bar charts, the editable payoff-matrix component |
| Game library | One config object per game (name, rules, strategies, payoffs, SVG art, pose function) |
| State and navigation | Active game, library, overview, concept switching, reset and resize |
| Concept modules | One render function per concept |
| Wiring | Event handlers and start-up |

## Modelling notes and limits

- **Evolution model.** It is chosen from the game's structure:
  - A symmetric game uses one population.
  - An asymmetric game (Battle of the Sexes, Matching Pennies, non-square games) uses two populations, one per role.
  - The Prisoner's Dilemma also offers a repeated-game tournament (Always Cooperate, Always Defect, Tit for Tat, Random, Pavlov).
- **ESS in asymmetric games.** Strict pure Nash equilibria are the evolutionarily stable states, and mixed equilibria never are.
- **Mixed equilibria.** Support enumeration finds isolated equilibria. Games with payoff ties can have continua of equilibria, and the app flags this when it happens.
- **Dominance.** It is tested against pure strategies only. Dominance by a mixture is not detected.
- **Simulation winners.** Being the most common strategy in a finite simulation is not treated as proof of an ESS. The ESS tab checks the simulation's leader against the exact test.
