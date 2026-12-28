# Report: Residual Optics Current (2026-12-27), orange seat (Claude)

## Result
- Final VP (driver brief at game end):
  - blue (Spire): 105
  - orange (us): 91
  - black (Ecoline): 91
- We tied for 2nd. If the tiebreak is M€, black (54) beats us (52), which would make us 3rd.
- The game ended in generation 10, the generation in which all tracks were completed (TERRAFORMED).
- Our VP breakdown: TR 37, milestones 5 (Specialist), awards 7 (1st Collector, 2nd Thermalist), greeneries 5, city 5, cards 32.

## Setup and plan (gen 1)
- Picks:
  - Corporation: Polyphemos (each card costs 5 to buy).
  - Preludes: Main Belt Asteroids and Albedo Plants.
  - Bought Deimos Down and Artificial Lake.
- Hunt themes: space cards and Ti sinks, plant tags, asteroid events.
- Target ~70 VP. Engine cutoff gen 5.
- Playbook lines committed to: stock-needs-sink, draft-own-net, draft-receiver, buy-by-net, action-cards-used, trade-idle-fleet, milestone-first, award-fund-lead, endgame-solver, last-gen-reading.

## Forecasts (with the gen each was made)
| gen | last-gen forecast | projected final VP |
|---|---|---|
| 1 | 8 (range 7-9) | us target ~70 |
| 2 | 8 (capacity 10) | us ~70, black 70, blue 73 |
| 4 | 8-9 (buy advice 9) | us 80, black 76, blue 71 |
| 6 | 9 (history), capacity 11 | black 84, us 76, blue 75 |
| 8 | 9 ("one more generation") | blue 80, black 79, us 78 |
| 9 | 10 (one more generation by history) | gen-10 draft: blue 91, us 90, black 88 |
| actual | 10 | blue 105, us 91, black 91 |

The last generation came one gen later than the gen 1-8 forecasts said. All three of our final-VP projections were too low (forecast 70-80, actual 91). Blue gained about 14 VP more in the last generation than projected.

## Key decisions
- Gen 1:
  - Played Deimos Down on space 21 and removed 6 plants from black.
  - Built a Pluto colony with the standard project.
- Gen 3:
  - Built a Luna colony (SP), which took MC production to 10.
  - Claimed Specialist (5 VP). The plan was made in gen 2: hold Black Polar Dust until after the claim.
- Gen 4:
  - Played St. Joseph; cathedrals followed later.
  - Banked Titan Shuttles floaters. Miner was planned, then dropped in gen 6 because blue had 18 metal.
- Gen 6: never built a city before gen 8. The plan file flagged this as a gap; the first city (SP) went to space 15 in gen 8.
- Gen 8:
  - Hate-drafted Interstellar Colony Ship (blue had 12 science tags).
  - Funded Collector at us 8, black 6, blue 6.
  - Plan: keep resource types diverse.
  - Final Collector score: us 10, blue 9, black 6.
- Gen 9:
  - Played Jovian Embassy and Impactor Swarm (removed 2 plants from blue).
  - Converted heat.
  - Sold 3 dead cards: Artificial Lake, Minority Refuge, Directed Impactors.
- Gen 10 (endgame solver order):
  - Placed Mangrove on space 04, which gave 2 steel (a new Collector type).
  - SP greenery at 14, next to our city.
  - Main Belt Asteroids action and Security Fleet action.
  - St. Joseph cathedral, paid in M€ to keep steel for Collector.
  - Shuttles: converted 3 of 4 floaters to Ti, kept 1 floater as a Collector type.
  - Luna trade (3 Ti).
  - Small Animals.
  - Rego Plastics: paid 8 M€ + 1 steel so both MC and steel stayed above 0.
- Not done: did not convert heat at max temperature, kept it as a Collector type. Did not fund a third award; the solver said all of them were "NEVER".

## Deviations from the playbook
- Bought few cards because of Polyphemos's 5 M€ premium. 22 of 36 drafted cards were not bought.
- Miner: decided in gen 4 to fund it last generation. Dropped in gen 6, when blue's metal tied or beat ours.

## Driver notes
- The autopilot stops with UNKNOWN PROMPT on the Pluto colony bonus discard. Handled by hand with `pick`.
- A player-select prompt (Small Animals plant-production target) has no builder command. Used `send '{"type":"player","player":"blue"}'`.
- A `["pay",...]` step after the St. Joseph action was skipped because a space prompt came first.
- Cost: not measured (cost.js cannot run in the sandbox; the runner records it).
