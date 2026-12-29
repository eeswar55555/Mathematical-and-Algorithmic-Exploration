# Mathematical & Algorithmic Exploration: Resources

Goal: discover things through experiments, patterns, conjectures, proofs and algorithms (like the Dobble exploration), not only drill DSA.

## Two tracks

| Track | Focus | Time |
|---|---|---|
| A: DSA Mastery | CSES, LeetCode, Codeforces | ~70% |
| B: Math & Algorithmic Exploration | Project Euler, Jane Street, recreational math | ~30% |

Rule: don't look up the solution right away. Experiment, simulate, make wrong conjectures, refine.

## Platforms

| Platform | What it offers | Rating | Status |
|---|---|---|---|
| [Project Euler](https://projecteuler.net) | Math puzzles that need code and clever observations | 5/5 | Start here |
| [Jane Street Puzzles](https://www.janestreet.com/puzzles/) | Logic, probability, creative puzzles | 5/5 | |
| [CSES Problem Set](https://cses.fi/problemset/) | Algorithmic problems with math insight | 5/5 | |
| [OEIS](https://oeis.org) | Look up sequences you find by experiment | 5/5 | |
| [Puzzling StackExchange](https://puzzling.stackexchange.com/) | Logic, combinatorics, unusual puzzles | 4/5 | |
| [Codeforces](https://codeforces.com) | Observation-heavy algorithm problems | 4/5 | |
| [Advent of Code](https://adventofcode.com) | Story-style programming challenges | 4/5 | |
| [Brilliant](https://brilliant.org) | Interactive math and logic | 4/5 | |
| [NRICH](https://nrich.maths.org/) | Exploratory math, patterns, investigations | 4/5 | |

Top 3: Project Euler, Jane Street Puzzles, OEIS.

## Challenges

| # | Challenge | Category | Hint | Status |
|---|---|---|---|---|
| 1 | 100 Prisoners | Probability + algorithms | A strategy can lift the odds a lot | [ ] |
| 2 | Counterfeit Coin (12 coins, 3 weighings) | Information theory | Design weighings that maximise information | [ ] |
| 3 | Josephus Problem | Recurrences | Tabulate n = 1..20 before coding | [ ] |
| 4 | Light Bulb Switching (100 bulbs) | Number theory | Simulate, then generalise to n | [ ] |
| 5 | Max Regions (pizza cuts) | Combinatorics | Try 0 to 4 cuts, find the formula | [ ] |
| 6 | Egg Dropping (2 eggs, 100 floors) | Optimisation | Derive the strategy before using DP | [ ] |
| 7 | 15-Puzzle solvability | Invariants | Find the rule for solvable states | [ ] |

## Fields to explore

- Combinatorics: card arrangements, counting, graph colouring
- Number theory: primes, modular arithmetic, divisibility
- Probability: Monty Hall, birthday paradox, random processes
- Graph theory: Eulerian paths, Hamiltonian cycles
- Game theory: Nim, winning strategies, impartial games
- Information theory: optimal guessing, weighing puzzles, encoding
- Computational geometry: closest pairs, intersections
- Recreational math: magic squares, Latin squares
- Simulation: cellular automata, Conway's Game of Life
- Next direction: finite geometry and combinatorial designs (the maths behind Dobble)

## Suggested repo layout

```
explorations/
├── dobble-card-generation/
│   ├── discovery.md
│   └── solution.cpp
├── josephus-problem/
├── counterfeit-coin/
├── 100-prisoners/
└── mathematical-patterns/
```

## Template for each exploration (`discovery.md`)

1. **Problem**: what am I trying to discover?
2. **Experiments**: which small cases did I try?
3. **Observations**: what patterns appeared?
4. **Conjecture**: what do I think the general rule is?
5. **Proof**: why should it always work?
6. **Algorithm**: can I implement it?
7. **Further questions**: what if the constraints change?

Lesson from Dobble: a formula that fits small cases is not a proof that a valid construction exists for every input. That gap is a good problem in itself.

## Progress log

| Date | Exploration | Notes |
|---|---|---|
| | | |
