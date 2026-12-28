# Erratic Fusion Link (2026-12-27) — orange seat report

## Result
- Final (gen 11, TERRAFORMED): blue (Valley Trust) 121, black (Saturn Systems) 120, orange (us, EcoTec) 89 — 3rd.
- Our VP: TR 50, milestones 5 (Ecologist), awards 4 (2nd Banker, 2nd Tourist), greeneries 9, cities 2, cards 19.
- Blue: 78 card VP (Physics Complex, Venusian Insects accumulators), 10 ms. Black: 60 card VP, 14 tile VP, 10 award VP.
- Drafted and not bought: 21 of 40 picks. Left at end: 76 M€ after final production (cash not convertible), 3 steel, 4 hand cards (Kelp Farming, Io Sulphur Research, Venus Magnetizer, Project Inspection).

## Plan (gen 1)
- EcoTec + Eccentric Sponsor (-> Protected Valley) + Applied Science (wild tag). Claim Ecologist gen 1 (done, first action).
- Engine: plant prod + Venus floaters (Extractor Balloons), Callisto Penal Mines/Airliners for M€. Target final VP ~70 (3P).
- Award candidate: Banker. City-early via Rover Construction / SP.

## Forecasts (as written at the time)
| gen | forecast | outcome |
|---|---|---|
| 1 | last gen 8 (7..9), engine cutoff 5, target ~70 VP | last gen 11; we scored 89 |
| 5 | last gen 10 (9..11), cutoff 7 | 11 |
| 9 | table history -> 11; RACE blue 102 / us 81 / black 77 | blue 121 / us 89 / black 120 |
| 11 | RACE blue 109-110, black 104, us 90 | rivals +11/+16 above projection |
| 11 endgame | solver: +11 VP available | we gained ~+10 VP (89 vs 79 at turn start) |

## Decisions (playbook ids)
1. milestone-first: Ecologist claimed as first action of gen 1 (wild tag counted). Blue then took the other 2 milestones by gen 4; we did not contest them.
2. draft-receiver: gen 2 took Comet to deny blue a space tag for V.Spacefarer; gen 4 hate-drafted Mercurian Alloys from blue; gen 10 drafted Orbital Cleanup (denial, model said +37 for blue) and did not buy it.
3. buy-by-net: bought by » lines most gens, but 21/40 picks never bought; gen 11 bought nothing (last gen).
4. city-early: DEVIATED. First own city on Mars came late (SP city at 34 only in gen 11; Rover Construction played gen 1 but no city card followed). Most greeneries (7 of 9) sat beside no own city.
5. trade-idle-fleet: traded Luna gen 4 (17 M€), Ganymede gen 5 and gen 11; several gens with an idle fleet and no trade.
6. accumulator-early: Cloud Tourism bought gen 5 and played soon after; ended at 9 floaters (3 VP).
7. endgame-solver (gen 11): ran endgame; followed CT action, Sky Docks, Ganymede trade, fund Tourist, final greenery. Skipped Venus Magnetizer (solver listed +1 TR but its action needs energy production, we had 0). Used Corroder Suits (7 M€) to put a floater on Extractor Balloons and raised Venus with it (+1 TR) — not in solver list.
8. award-fund-lead (gen 11): funded Tourist at 14 M€ when `awards` said FUND, lead of 1 over blue (us 8, black not shown as a threat). Black then placed a city at 11 and other tiles: final Tourist black 13, us 10 -> black +5, us +2. Funding before rivals' last tile placements gave black 5 VP for our 14 M€.
9. Final greenery placed at 24 (ranked 5th by RANKED) instead of top 42, because a local count showed 24 raised our Tourist count 8->10 vs black's 9 at that moment; black's later placements took it to 13 anyway, so this cost ~1 VP (42 was beside our city).
10. Banker: funded by a rival; we finished 2nd (17 vs black 44).

## Driver issues
- Red Ships action returned 0 M€ every use while the model expected ~+4.
- `endgame` scored Venus Magnetizer action as +1 TR with 0 energy production.
- `awards` FUND for Tourist did not account for black's tile placements remaining in the last generation (black finished 13 vs our 10).
- `space 24` at the final-greenery prompt errored ("Not a valid OrOptionsResponse"); `greenery 24` worked.
- Red Ships, GHG, Extractor Balloons, Applied Science actions were used most generations.
