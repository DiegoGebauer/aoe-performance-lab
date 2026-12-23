# Capabilities

What each engine does and why it matters to a player. All of them work on **finished games**, read recordings without modifying them, and run locally in the current prototype.

**Maturity**: *Working* means it runs in the prototype. *Experimental* means it runs, but its accuracy is limited or not yet established.

| Engine | What it does | Value to the player | Evidence | Maturity |
|---|---|---|---|---|
| **Replay reading** | Reads the orders, players, map and starting objects of a recording | Review a game without watching it again | Observed | Working |
| **Game knowledge** | Looks up units, buildings and technologies for the game version of the recording | Readings use data for that game version, and are withheld where it is missing | Reference data | Working |
| **Timeline** | Places age-ups, orders, technologies and construction in game time | Find the moment something changed | Observed; arrivals may be estimated | Working |
| **Tactical map** | Shows terrain, starting resources and where orders were sent | See where you built and where you directed your army | Observed orders | Working |
| **Command rhythm** | Counts recorded commands per minute | See how your activity moved through the game | Observed | Working |
| **Production** | Shows units ordered and cancelled, and rebuilds what the production queues could have made | Compare army composition over time | Observed; rebuilt figures estimated | Experimental |
| **Economy** | Summarises Villager orders, nominal cost of orders and detected Town Center idle time | Spot gaps in your economic routine | Observed and estimated | Experimental |
| **Economic assignment** | Experimental reconstruction of how identified Villagers were assigned to food, wood, gold and stone over time | See how your economy shifted between resources | Reconstructed | Experimental |
| **Strategy reading** | Suggests an opening, a transition and a plan from the orders | Name what you were doing, and notice when signals were mixed | Estimated | Experimental |
| **Coach** | Proposes a few points to review, with the evidence behind them | Know what to practise next | Labelled per point | Experimental |

## What it does not tell you

Recorded commands do not directly expose the full evolving game state, so the prototype does not report:

- units or Villagers alive at a given moment, or losses in battle;
- resources collected, banked or actually spent;
- whether an ordered building was finished or is still standing;
- the paths units took, or the outcome of fights;
- why a game was won or lost.

## Reading the limits

- An **order is an intention**. The game may reject it, or the player may cancel it.
- **Town Center idle time** usually misses part of the real idle time. It is not a total.
- **Economic assignment** is not the number of Villagers working. Villagers that are never ordered do not appear, and Villagers that have died may remain.
- **Commands per minute** measures activity, not skill. It is not APM or eAPM.
- **Strategy and Coach readings** have not been validated as advice.
