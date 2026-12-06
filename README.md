# Computer Modeling of Discrete-Event Systems

Coursework and labs for the 7th-semester course *Computer Modeling of Discrete-Event Systems* at Igor Sikorsky Kyiv Polytechnic Institute. The course goes from random number generators to queueing networks to stochastic Petri nets, and each lab builds its own simulation engine rather than using a ready-made one.

Almost everything is TypeScript on [Bun](https://bun.sh), with the statistics written by hand (χ², Kolmogorov, incomplete gamma, EM) and no simulation or math libraries. Results are reproducible because every run uses a seeded generator. Lab 6 uses Java with the [PetriObjModelPaint](https://github.com/StetsenkoInna/PetriObjModelPaint) library. The reports, lab READMEs and code comments are in Ukrainian.

## Coursework: how many runways should an airport build?

[`coursework/`](coursework) is a simulation model of aircraft landings, written as a stochastic Petri net, that finds the number of runways for which the extra runways pay for themselves fastest.

An airport with too few runways loses money two ways. Planes that wait too long need refuelling, and some leave for other airports. Every new runway cuts those losses but costs money, and each one adds less profit than the one before. Queueing formulas can't handle a queue where every plane has two timers of its own (refuel, then leave), so the answer comes from simulation.

![Petri net of the airport model](coursework/model/out/airport.png)

- **Model.** 13 places and 10 transitions. Plain Petri net tokens are anonymous, so one plane's timer could pull a different plane out of the queue. The engine adds object tokens (an id plus an arrival time) and arcs that take the tokens of one object, which keeps each timer to a single delayed transition.
- **Engine.** The Petri-object simulation algorithm, ported from Java to TypeScript and extended with object tokens: next-event time advance, multichannel transitions, information arcs, and conflicts resolved by priority and probability. It is checked on eleven input sets against Little's law and edge cases.
- **Experiment.** 51 one-year runs per runway count, after a one-day warm-up, which gives annual profit to ±1 million UAH at 95% confidence.

![Payback time by number of runways](coursework/model/out/payback.png)

**Result.** Two runways lose 42.5 million UAH a year: almost every plane refuels and two thirds leave. Payback is shortest at **seven runways** (five extra), under one month for a 15 million UAH build. At seven runways no plane leaves, the average wait drops from 132 to 9 minutes, and annual profit reaches 151 million UAH. A sensitivity run shows the optimum moves with traffic: 5 runways at 8 planes an hour, 8 at 12. So a sixth extra runway is worth planning for if traffic grows.

| Path | Contents |
|---|---|
| [`coursework/model/src`](coursework/model/src) | `petri.ts` (engine), `airport.ts` (the net), `experiments.ts`, `stats.ts`, `charts.ts` |
| [`coursework/model/tests`](coursework/model/tests) | Engine and model tests |
| [`coursework/report`](coursework/report) | LaTeX report; its tables are generated from the model's results |

## Labs

| Lab | Topic | What was built |
|---|---|---|
| [`lab1-rng`](lab1-rng) | Testing a random number generator | Exponential and congruential generators checked with χ² and correlation tests, including the RANDU flaw. Then identifies the distribution of a measured sorting delay among ten candidates (mixtures fitted with EM) and builds generators that reproduce it |
| [`lab2-oop-sim`](lab2-oop-sim) | Object-oriented simulation | Next-event simulator with CREATE / PROCESS / DISPOSE elements, multichannel service and routing with returns. Verified against M/M/c/K formulas |
| [`lab3-mo-net`](lab3-mo-net) | Queueing networks | General queueing network simulator: bounded queues, queue priorities, request types, and routing by probability, priority or condition. Checked against a Jackson network |
| [`lab4-complexity`](lab4-complexity) | Complexity of the simulation algorithm | Measures simulation time on serial and branched networks of N queues, counting events and element calls, and compares it with the theoretical O = ν·T·k |
| [`lab5-petri`](lab5-petri) | Stochastic Petri nets | Petri net simulator with time delays, multiple and information arcs, multichannel transitions and conflicts. Models a conveyor, a flexible manufacturing system with robots, buses and an inventory system. `trainer.html` is an interactive net trainer |
| [`lab6-petri-sim`](lab6-petri-sim) | Petri nets with PetriObjModelPaint | Lab 5's conveyor and inventory models rebuilt in Java on `PetriSim` and verified, plus two servers sharing a database. Checks the state equations of the net against simulation runs. Charts and `explorer.html` are generated in TypeScript from the Java results |

[`kr-prep`](kr-prep) holds practice nets and queueing models drawn for the tests, and [`lectures`](lectures) holds the course slides.

## Running

Each lab and `coursework/model` is its own Bun project:

```sh
cd coursework/model
bun install
bun start        # run the experiments, write results and charts to out/
bun test
bun run typecheck
```

Lab 6 also needs JDK 23+ and a built `petri-paint` jar (a local clone of PetriObjModelPaint, not in this repo); see its README.
