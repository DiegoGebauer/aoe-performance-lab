![AoE Performance Lab, by Kepawer Labs. Helping players become better players.](assets/banner.svg)

## Helping players become better players.

**Status: early experimental prototype · not publicly released · nothing to download yet**

AoE Performance Lab helps **Age of Empires II: Definitive Edition** players learn from their own finished games. It reads a game recording and turns it into a short review: what was ordered, when, and what may be worth looking at next time.

Recorded commands do not directly expose the full evolving game state. That single fact shapes the whole product: every figure says how it was obtained, and what cannot be known is shown as unavailable.

## What it offers a player

- **Understand a game quickly**: ages, economy, military and up to three points to review on one screen.
- **See when things happened**: a timeline of age-ups, military orders, technologies and construction.
- **See where orders went**: a tactical map of the recorded construction and movement orders.
- **Judge the evidence yourself**: readings are labelled, and review points link back to the moments behind them.

## A look at the prototype

> All screenshots show **synthetic demo games** with our own artwork. The names, ratings, figures and review texts are invented to illustrate the interface. They are not the analysis of a real match.

![Match Review with economy, military, age progression and review points](assets/screenshots/match-review.png)

| Tactical Map | Timeline |
|---|---|
| ![Tactical map with construction orders for both players](assets/screenshots/tactical-map.png) | ![Timeline of ages, orders, technologies and construction](assets/screenshots/timeline.png) |

### Military, Strategy and Macro

![Unit orders, composition over time and technologies](assets/screenshots/military.png)

![Opening, transition and plan reading for both players](assets/screenshots/strategy.png)

![Age-up rhythm and commands per minute](assets/screenshots/macro.png)

## Evidence labels

| Label | Meaning |
|---|---|
| **Observed** | Read directly from a recorded order |
| **Reconstructed** | Rebuilt from several orders using game rules |
| **Estimated** | Calculated from orders plus a model, with limits |
| **Unavailable** | The recording cannot tell. Never shown as zero |

## Learn more

- [Capabilities](docs/capabilities.md): what each engine does for the player
- [Roadmap](docs/roadmap.md): developed, experimental and future work
- [Research principles](docs/research-principles.md): how we decide what to show
- [Changelog](CHANGELOG.md): selected milestones

## Contact

Questions, ideas or interest in collaborating: please open an issue in this repository. Do not attach game recordings or personal data to an issue.

---

© 2026 Kepawer Labs. All rights reserved.

*Age of Empires II: Definitive Edition is a trademark of Microsoft Corporation. AoE Performance Lab is an independent project, not affiliated with, endorsed or sponsored by Microsoft or World's Edge.*
