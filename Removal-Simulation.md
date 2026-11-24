# Removal Simulation (hypothetical what-if)

> **This page is a hypothetical simulation, not a finding.** A county's residual is its statistical distance from the fitted surplus line on the [Locked Kansas Formula](Locked-Kansas-Formula) page. It is **not evidence of injected votes**. Treating the residual as if it were injected Democratic votes is the stated assumption **for this simulation only**, so the page can show what the statewide results would look like under that assumption. Any manipulation, if it exists at all, would be multifaceted; this is one lens.

> **\*2026 figures are UNOFFICIAL.** Kansas SOS election-night results ([ent.sos.ks.gov](https://ent.sos.ks.gov/)), county pages last updated 11/08/2026 9:15 PM CST, downloaded for all 105 counties on 11/19/2026. Provisional ballots are not included. The State Board of Canvassers certifies the results Dec 1, 2026.

> **The Attorney General race is excluded by design** (standing rule for this analysis). It is not computed anywhere on this page.

## Assumptions (read first)

1. **The residual is treated as the injected amount and removed entirely.** In the main scenario every county with a positive residual (Democratic governor share above the fitted line) has that many Democratic votes taken out. Nothing is scaled down or partially removed.
2. **The equation is the 2026\* governor surplus fit from the Locked page, unchanged:** S\* = 67.6004 × (D/100) + 6.3014, where S = Democratic governor votes ÷ total governor votes × 100 − Democratic registered ÷ total registered × 100 (active + inactive), and D = Democratic registration share in percent (Oct 1, 2026 registration).
3. **Residual (points)** = actual S − fitted S. **Residual (votes)** = residual points ÷ 100 × the county's total governor votes, rounded to the nearest whole vote.
4. **Two ways to take the votes out.** Variant 1 (removal): the votes leave the Democratic total and the race's total votes shrink by the same amount, as if the ballots had never been cast. Variant 2 ("flip"): the votes are moved from the Democratic candidate to the Republican candidate, so the race total does not change.
5. **Other statewide races are an extrapolation.** The equation was fit only on the governor race. For US Senate, Secretary of State, State Treasurer and Commissioner of Insurance, each county's **governor-derived residual in votes** is applied unchanged to that race's Democratic candidate. Votes, not share points, are used because the hypothesis being simulated is a fixed number of ballots per county, and a ballot carries a vote in every race on it. The alternative (each county's residual in share points × that race's county total) was also run as a check: in the main removal scenario it gives statewide margins within 0.02 points of the vote method in every race, so the choice does not change any conclusion.
6. Margin = Democratic share − Republican share of all votes in that race (third-party candidates stay in the denominator). **Competitive** means a margin within 5 points. Changes in margin are computed from unrounded margins, so they can differ by 0.01 from subtracting the rounded figures.

## Constants used

| Constant | Value on the Locked page | Raw refit today (105 counties) |
|---|---|---|
| Multiplier m | 67.6004 | 67.6004 |
| Offset b | 6.3014 | 6.3014 |

The published four-decimal constants are used for every residual below. Because they are rounded, the 105 point residuals sum to −0.0047 instead of exactly 0.

## Statewide results before and after

Positive residuals: 53 counties, 14,733 votes. Negative residuals: 52 counties, 13,277 votes. Net of all residuals: +1,456 votes.

### Before (2026\* as reported)

| Race | Democrat | Republican | D share | R share | Margin | Status |
|---|---|---|---|---|---|---|
| Governor | Cindy Holscher | Ty Masterson | 50.35% | 49.65% | D +0.70 (7,644 votes) | D (competitive) |
| US Senate | Adam Hamilton | Roger Marshall | 51.02% | 45.96% | D +5.05 (55,585 votes) | D |
| Secretary of State | Jennifer Day | Pat Proctor | 47.48% | 48.29% | R +0.81 (8,817 votes) | R (competitive) |
| State Treasurer | Juan C. Luengo | Steven Johnson | 44.29% | 51.18% | R +6.88 (74,556 votes) | R |
| Commissioner of Insurance | Dinah Sykes | Daniel Hawkins | 47.41% | 49.00% | R +1.59 (17,203 votes) | R (competitive) |

### Main scenario, variant 1: positive residuals removed (D votes and race total both reduced)

| Race | D share before → after | Margin before | Margin after | Change in margin (pts) | Status after |
|---|---|---|---|---|---|
| Governor | 50.35% → 49.67% | D +0.70 (7,644 votes) | R +0.66 (7,089 votes) | −1.35 | R (competitive) |
| US Senate | 51.02% → 50.35% | D +5.05 (55,585 votes) | D +3.76 (40,852 votes) | −1.29 | D (competitive) |
| Secretary of State | 47.48% → 46.75% | R +0.81 (8,817 votes) | R +2.20 (23,550 votes) | −1.39 | R (competitive) |
| State Treasurer | 44.29% → 43.52% | R +6.88 (74,556 votes) | R +8.36 (89,289 votes) | −1.47 | R |
| Commissioner of Insurance | 47.41% → 46.69% | R +1.59 (17,203 votes) | R +2.99 (31,936 votes) | −1.40 | R (competitive) |

### Main scenario, variant 2 ("flip"): positive residuals reassigned from D to R (race total unchanged)

| Race | D share before → after | Margin before | Margin after | Change in margin (pts) | Status after |
|---|---|---|---|---|---|
| Governor | 50.35% → 49.00% | D +0.70 (7,644 votes) | R +1.99 (21,822 votes) | −2.69 | R (competitive) |
| US Senate | 51.02% → 49.68% | D +5.05 (55,585 votes) | D +2.37 (26,119 votes) | −2.68 | D (competitive) |
| Secretary of State | 47.48% → 46.12% | R +0.81 (8,817 votes) | R +3.52 (38,283 votes) | −2.71 | R (competitive) |
| State Treasurer | 44.29% → 42.93% | R +6.88 (74,556 votes) | R +9.60 (104,022 votes) | −2.72 | R |
| Commissioner of Insurance | 47.41% → 46.05% | R +1.59 (17,203 votes) | R +4.31 (46,669 votes) | −2.72 | R (competitive) |

### Secondary scenario, variant 1: all residuals applied (positive removed, negative added back to D; race total moves with them)

| Race | D share before → after | Margin before | Margin after | Change in margin (pts) | Status after |
|---|---|---|---|---|---|
| Governor | 50.35% → 50.28% | D +0.70 (7,644 votes) | D +0.57 (6,188 votes) | −0.13 | D (competitive) |
| US Senate | 51.02% → 50.95% | D +5.05 (55,585 votes) | D +4.93 (54,129 votes) | −0.13 | D (competitive) |
| Secretary of State | 47.48% → 47.40% | R +0.81 (8,817 votes) | R +0.95 (10,273 votes) | −0.14 | R (competitive) |
| State Treasurer | 44.29% → 44.22% | R +6.88 (74,556 votes) | R +7.03 (76,012 votes) | −0.14 | R |
| Commissioner of Insurance | 47.41% → 47.34% | R +1.59 (17,203 votes) | R +1.73 (18,659 votes) | −0.14 | R (competitive) |

### Secondary scenario, variant 2 ("flip"): all residuals applied as D↔R reassignment (race total unchanged)

| Race | D share before → after | Margin before | Margin after | Change in margin (pts) | Status after |
|---|---|---|---|---|---|
| Governor | 50.35% → 50.22% | D +0.70 (7,644 votes) | D +0.43 (4,732 votes) | −0.27 | D (competitive) |
| US Senate | 51.02% → 50.89% | D +5.05 (55,585 votes) | D +4.79 (52,673 votes) | −0.26 | D (competitive) |
| Secretary of State | 47.48% → 47.34% | R +0.81 (8,817 votes) | R +1.08 (11,729 votes) | −0.27 | R (competitive) |
| State Treasurer | 44.29% → 44.16% | R +6.88 (74,556 votes) | R +7.15 (77,468 votes) | −0.27 | R |
| Commissioner of Insurance | 47.41% → 47.28% | R +1.59 (17,203 votes) | R +1.86 (20,115 votes) | −0.27 | R (competitive) |

## What flips or becomes competitive

- **Governor flips in both main-scenario variants.** Holscher's reported lead of D +0.70 (7,644 votes) becomes R +0.66 (7,089 votes) with removal and R +1.99 (21,822 votes) with the flip assumption.
- **US Senate becomes competitive but does not flip.** Hamilton's reported D +5.05 (55,585 votes) narrows to D +3.76 (40,852 votes) with removal and D +2.37 (26,119 votes) with the flip assumption, inside the 5-point line in both.
- **Secretary of State:** R +0.81 (8,817 votes) → R +2.20 (23,550 votes) (removal) or R +3.52 (38,283 votes) (flip). Already Republican and competitive; stays competitive.
- **Commissioner of Insurance:** R +1.59 (17,203 votes) → R +2.99 (31,936 votes) (removal) or R +4.31 (46,669 votes) (flip). Already Republican and competitive; stays competitive.
- **State Treasurer:** R +6.88 (74,556 votes) → R +8.36 (89,289 votes) (removal) or R +9.60 (104,022 votes) (flip). Already Republican and not competitive; the gap widens.
- **Secondary scenario (all residuals):** no race changes winner. The Governor stays D +0.57 (6,188 votes) (removal). The US Senate moves from D +5.05 (55,585 votes) to D +4.93 (54,129 votes), just inside the 5-point line.

### Why the all-residuals scenario nets near zero

This is built into the method. A least-squares line is placed so that the residuals above it and below it cancel: the 105 point residuals sum to zero (to −0.0047 with the rounded constants). Removing every positive residual and adding back every negative one therefore takes back almost nothing. In votes the net is +1,456 rather than exactly 0, only because each county's points are multiplied by its own vote total, so larger counties weigh more. The all-residuals scenario is shown for completeness; it cannot produce a large statewide change by construction.

## Top ten residual counties, before and after (governor)

Ranked by residual votes, largest first (not by population; Lyon and McPherson both round to 470 and are ordered by the unrounded value). Main scenario. The county margin columns show both variants.

| Rank | County | Population (2025) | D reg share | Actual S | Fitted S | Residual (pts) | Residual (votes removed) | Holscher votes before → after | Governor total before → after (removal) | Holscher share before → after (removal) | County margin before | Margin after (removal) | Margin after (flip) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Sedgwick | 538,433 | 25.74% | 26.59 | 23.70 | +2.89 | 5,245 | 95,071 → 89,826 | 181,679 → 176,434 | 52.33% → 50.91% | D +4.66 | D +1.82 | R +1.12 |
| 2 | Riley | 72,598 | 27.98% | 30.72 | 25.22 | +5.50 | 1,098 | 11,710 → 10,612 | 19,946 → 18,848 | 58.71% → 56.30% | D +17.42 | D +12.61 | D +6.41 |
| 3 | Butler | 69,484 | 15.79% | 21.21 | 16.98 | +4.23 | 1,096 | 9,595 → 8,499 | 25,933 → 24,837 | 37.00% → 34.22% | R +26.00 | R +31.56 | R +34.45 |
| 4 | Leavenworth | 84,590 | 22.50% | 24.20 | 21.51 | +2.69 | 760 | 13,210 → 12,450 | 28,286 → 27,526 | 46.70% → 45.23% | R +6.60 | R +9.54 | R +11.97 |
| 5 | Reno | 61,539 | 18.40% | 21.54 | 18.74 | +2.80 | 607 | 8,645 → 8,038 | 21,644 → 21,037 | 39.94% → 38.21% | R +20.12 | R +23.58 | R +25.73 |
| 6 | Finney | 37,505 | 22.14% | 27.40 | 21.27 | +6.13 | 564 | 4,553 → 3,989 | 9,191 → 8,627 | 49.54% → 46.24% | R +0.92 | R +7.52 | R +13.20 |
| 7 | Saline | 53,377 | 19.26% | 21.87 | 19.32 | +2.55 | 498 | 8,028 → 7,530 | 19,520 → 19,022 | 41.13% → 39.59% | R +17.75 | R +20.83 | R +22.85 |
| 8 | Lyon | 32,266 | 24.33% | 26.94 | 22.75 | +4.19 | 470 | 5,751 → 5,281 | 11,216 → 10,746 | 51.27% → 49.14% | D +2.55 | R +1.71 | R +5.83 |
| 9 | McPherson | 30,064 | 15.10% | 20.61 | 16.51 | +4.09 | 470 | 4,100 → 3,630 | 11,482 → 11,012 | 35.71% → 32.96% | R +28.58 | R +34.07 | R +36.77 |
| 10 | Geary | 36,338 | 22.47% | 27.56 | 21.49 | +6.07 | 407 | 3,360 → 2,953 | 6,716 → 6,309 | 50.03% → 46.81% | D +0.06 | R +6.39 | R +12.06 |

These ten counties hold 11,215 of the 14,733 removed votes.

## All 105 counties (sorted by population, largest first)

Residual votes are removed only where positive (main scenario). Negative residuals are used only in the secondary scenario.

| County | Population (2025) | D reg share | Actual S | Fitted S | Residual (pts) | Residual (votes) | Removed in main scenario |
|---|---|---|---|---|---|---|---|
| Johnson | 636,906 | 33.48% | 27.90 | 28.93 | −1.03 | −3,048 | 0 |
| Sedgwick | 538,433 | 25.74% | 26.59 | 23.70 | +2.89 | +5,245 | 5,245 |
| Shawnee | 178,607 | 30.50% | 26.59 | 26.92 | −0.32 | −224 | 0 |
| Wyandotte | 170,597 | 45.16% | 27.74 | 36.83 | −9.09 | −3,899 | 0 |
| Douglas | 120,920 | 45.45% | 30.63 | 37.03 | −6.40 | −3,245 | 0 |
| Leavenworth | 84,590 | 22.50% | 24.20 | 21.51 | +2.69 | +760 | 760 |
| Riley | 72,598 | 27.98% | 30.72 | 25.22 | +5.50 | +1,098 | 1,098 |
| Butler | 69,484 | 15.79% | 21.21 | 16.98 | +4.23 | +1,096 | 1,096 |
| Reno | 61,539 | 18.40% | 21.54 | 18.74 | +2.80 | +607 | 607 |
| Saline | 53,377 | 19.26% | 21.87 | 19.32 | +2.55 | +498 | 498 |
| Crawford | 39,008 | 24.82% | 21.21 | 23.08 | −1.87 | −228 | 0 |
| Finney | 37,505 | 22.14% | 27.40 | 21.27 | +6.13 | +564 | 564 |
| Geary | 36,338 | 22.47% | 27.56 | 21.49 | +6.07 | +407 | 407 |
| Miami | 36,240 | 17.37% | 20.74 | 18.05 | +2.69 | +378 | 378 |
| Cowley | 34,382 | 19.07% | 18.50 | 19.19 | −0.69 | −72 | 0 |
| Ford | 33,993 | 23.84% | 25.15 | 22.42 | +2.73 | +196 | 196 |
| Harvey | 33,580 | 23.96% | 22.23 | 22.50 | −0.27 | −37 | 0 |
| Lyon | 32,266 | 24.33% | 26.94 | 22.75 | +4.19 | +470 | 470 |
| Montgomery | 30,177 | 17.44% | 15.51 | 18.09 | −2.58 | −233 | 0 |
| McPherson | 30,064 | 15.10% | 20.61 | 16.51 | +4.09 | +470 | 470 |
| Ellis | 29,075 | 17.62% | 18.45 | 18.21 | +0.24 | +26 | 26 |
| Pottawatomie | 27,186 | 13.92% | 19.26 | 15.71 | +3.55 | +384 | 384 |
| Franklin | 26,299 | 17.33% | 20.92 | 18.02 | +2.91 | +284 | 284 |
| Barton | 24,790 | 13.08% | 15.93 | 15.14 | +0.78 | +66 | 66 |
| Sumner | 22,312 | 15.99% | 17.49 | 17.11 | +0.38 | +31 | 31 |
| Seward | 21,073 | 22.96% | 31.52 | 21.83 | +9.69 | +404 | 404 |
| Labette | 19,685 | 19.39% | 18.74 | 19.41 | −0.67 | −39 | 0 |
| Cherokee | 19,105 | 17.76% | 12.26 | 18.30 | −6.05 | −364 | 0 |
| Dickinson | 18,637 | 12.26% | 16.97 | 14.59 | +2.38 | +171 | 171 |
| Jefferson | 18,296 | 18.23% | 19.94 | 18.62 | +1.32 | +104 | 104 |
| Atchison | 16,172 | 20.36% | 19.08 | 20.06 | −0.98 | −51 | 0 |
| Osage | 15,693 | 15.07% | 17.81 | 16.49 | +1.32 | +80 | 80 |
| Neosho | 15,637 | 16.00% | 17.53 | 17.12 | +0.41 | +20 | 20 |
| Bourbon | 14,319 | 16.85% | 11.96 | 17.69 | −5.73 | −262 | 0 |
| Jackson | 13,438 | 17.60% | 18.49 | 18.20 | +0.29 | +16 | 16 |
| Allen | 12,302 | 14.43% | 20.93 | 16.05 | +4.88 | +198 | 198 |
| Marion | 11,634 | 12.46% | 19.08 | 14.72 | +4.35 | +204 | 204 |
| Nemaha | 10,054 | 12.13% | 8.04 | 14.50 | −6.46 | −288 | 0 |
| Linn | 9,950 | 12.23% | 11.14 | 14.57 | −3.43 | −124 | 0 |
| Marshall | 9,852 | 16.20% | 13.84 | 17.25 | −3.42 | −133 | 0 |
| Rice | 9,266 | 12.36% | 16.51 | 14.65 | +1.85 | +60 | 60 |
| Pratt | 9,117 | 13.28% | 18.51 | 15.28 | +3.23 | +106 | 106 |
| Brown | 9,104 | 14.54% | 16.58 | 16.13 | +0.45 | +15 | 15 |
| Cloud | 8,833 | 12.26% | 14.21 | 14.59 | −0.39 | −12 | 0 |
| Coffey | 8,467 | 12.16% | 15.05 | 14.52 | +0.53 | +18 | 18 |
| Wilson | 8,299 | 10.17% | 13.70 | 13.18 | +0.52 | +14 | 14 |
| Anderson | 8,018 | 14.95% | 12.19 | 16.40 | −4.21 | −120 | 0 |
| Clay | 7,990 | 10.37% | 16.88 | 13.31 | +3.57 | +118 | 118 |
| Thomas | 7,725 | 9.57% | 13.93 | 12.77 | +1.16 | +33 | 33 |
| Doniphan | 7,594 | 10.45% | 12.54 | 13.36 | −0.83 | −21 | 0 |
| Kingman | 7,029 | 11.44% | 15.12 | 14.03 | +1.09 | +34 | 34 |
| Grant | 7,028 | 12.22% | 17.34 | 14.56 | +2.78 | +46 | 46 |
| Wabaunsee | 7,018 | 13.71% | 17.23 | 15.57 | +1.66 | +54 | 54 |
| Russell | 6,581 | 10.89% | 13.97 | 13.66 | +0.31 | +8 | 8 |
| Ellsworth | 6,257 | 15.33% | 15.67 | 16.66 | −1.00 | −22 | 0 |
| Pawnee | 5,991 | 12.83% | 17.65 | 14.98 | +2.67 | +55 | 55 |
| Greenwood | 5,826 | 10.43% | 15.26 | 13.35 | +1.91 | +42 | 42 |
| Sherman | 5,763 | 8.94% | 12.03 | 12.34 | −0.31 | −6 | 0 |
| Ottawa | 5,744 | 8.97% | 12.06 | 12.37 | −0.30 | −7 | 0 |
| Gray | 5,652 | 11.40% | 10.82 | 14.01 | −3.19 | −52 | 0 |
| Mitchell | 5,590 | 9.85% | 12.49 | 12.96 | −0.47 | −12 | 0 |
| Washington | 5,533 | 7.08% | 11.03 | 11.09 | −0.05 | −1 | 0 |
| Harper | 5,370 | 11.84% | 12.25 | 14.31 | −2.06 | −38 | 0 |
| Morris | 5,348 | 13.94% | 21.44 | 15.72 | +5.71 | +132 | 132 |
| Norton | 5,288 | 8.78% | 12.14 | 12.23 | −0.10 | −2 | 0 |
| Stevens | 4,984 | 8.97% | 12.38 | 12.37 | +0.01 | +0 | 0 |
| Scott | 4,815 | 7.76% | 12.86 | 11.54 | +1.32 | +22 | 22 |
| Phillips | 4,728 | 6.28% | 10.31 | 10.55 | −0.24 | −5 | 0 |
| Rooks | 4,646 | 8.61% | 11.90 | 12.12 | −0.22 | −4 | 0 |
| Republic | 4,640 | 10.01% | 12.27 | 13.07 | −0.81 | −16 | 0 |
| Barber | 4,083 | 8.96% | 10.50 | 12.36 | −1.86 | −31 | 0 |
| Stafford | 4,005 | 10.01% | 14.94 | 13.07 | +1.87 | +28 | 28 |
| Kearny | 3,888 | 11.31% | 11.70 | 13.95 | −2.24 | −23 | 0 |
| Meade | 3,852 | 9.22% | 12.76 | 12.53 | +0.23 | +3 | 3 |
| Haskell | 3,599 | 10.33% | 14.62 | 13.28 | +1.34 | +14 | 14 |
| Smith | 3,566 | 9.55% | 10.01 | 12.76 | −2.75 | −42 | 0 |
| Chautauqua | 3,321 | 8.06% | 11.33 | 11.75 | −0.42 | −5 | 0 |
| Osborne | 3,285 | 11.15% | 9.11 | 13.84 | −4.73 | −61 | 0 |
| Woodson | 3,118 | 9.69% | 15.29 | 12.85 | +2.44 | +27 | 27 |
| Lincoln | 2,861 | 10.07% | 11.84 | 13.11 | −1.27 | −16 | 0 |
| Rush | 2,845 | 9.46% | 14.94 | 12.70 | +2.24 | +29 | 29 |
| Jewell | 2,830 | 7.63% | 6.88 | 11.46 | −4.58 | −55 | 0 |
| Trego | 2,740 | 12.31% | 8.03 | 14.62 | −6.59 | −89 | 0 |
| Decatur | 2,716 | 9.55% | 8.81 | 12.76 | −3.95 | −43 | 0 |
| Logan | 2,661 | 6.88% | 11.71 | 10.95 | +0.76 | +8 | 8 |
| Edwards | 2,640 | 12.01% | 12.33 | 14.42 | −2.09 | −21 | 0 |
| Gove | 2,631 | 8.38% | 8.53 | 11.97 | −3.44 | −33 | 0 |
| Ness | 2,617 | 8.55% | 7.33 | 12.08 | −4.75 | −51 | 0 |
| Cheyenne | 2,604 | 7.88% | 10.62 | 11.63 | −1.01 | −11 | 0 |
| Chase | 2,572 | 14.02% | 17.42 | 15.78 | +1.64 | +19 | 19 |
| Hamilton | 2,500 | 9.30% | 16.05 | 12.59 | +3.47 | +20 | 20 |
| Morton | 2,470 | 10.05% | 8.48 | 13.09 | −4.61 | −35 | 0 |
| Elk | 2,458 | 9.58% | 10.38 | 12.78 | −2.40 | −24 | 0 |
| Kiowa | 2,432 | 8.86% | 10.33 | 12.29 | −1.96 | −17 | 0 |
| Rawlins | 2,431 | 7.77% | 11.90 | 11.55 | +0.35 | +4 | 4 |
| Sheridan | 2,427 | 7.31% | 5.22 | 11.24 | −6.02 | −64 | 0 |
| Graham | 2,371 | 9.68% | 13.45 | 12.84 | +0.60 | +6 | 6 |
| Wichita | 2,031 | 9.69% | 8.66 | 12.85 | −4.19 | −29 | 0 |
| Stanton | 1,986 | 12.00% | 11.09 | 14.41 | −3.32 | −17 | 0 |
| Clark | 1,900 | 10.90% | 10.92 | 13.67 | −2.75 | −21 | 0 |
| Comanche | 1,673 | 9.29% | 13.25 | 12.58 | +0.66 | +4 | 4 |
| Hodgeman | 1,619 | 9.51% | 11.13 | 12.73 | −1.60 | −12 | 0 |
| Lane | 1,508 | 7.58% | 11.68 | 11.42 | +0.26 | +2 | 2 |
| Wallace | 1,441 | 4.37% | 7.29 | 9.25 | −1.96 | −12 | 0 |
| Greeley | 1,182 | 5.08% | 17.65 | 9.73 | +7.92 | +35 | 35 |

## Sources and verification

- **2026\* results (unofficial):** Kansas SOS election-night county pages, [ent.sos.ks.gov](https://ent.sos.ks.gov/), all 105 counties, last updated 11/08/2026 9:15 PM CST, downloaded 11/19/2026. For every race used here the 105 county figures add up exactly to the statewide figures on the same pages.
- **Registration:** Kansas SOS, Voter Registration Numbers by County, Oct 1, 2026 (all registered voters, active + inactive).
- **Population:** US Census Bureau county estimates, July 1, 2025 (co-est2025-alldata).
- **Races included:** Governor / Lt. Governor, US Senate (on the 2026 Kansas ballot: Hamilton D, Marshall R, Graham L), Secretary of State, State Treasurer and Commissioner of Insurance, which are all the partisan statewide contests in the 2026\* data apart from the excluded Attorney General race. The constitutional amendment and Supreme Court retention questions have no Democratic candidate and are not used.
- **Verification:** two independent scripts (one parsing the raw SOS pages with an HTML parser and pandas, one with regular expressions, openpyxl and the csv module) computed every figure from the raw files and agreed with 0 mismatches. A third script then checked every number on this page against the second script, with 0 mismatches.

*Prepared for Morissa Benson. Analytical observations only; no accusation is made against any person, county or official. 2026 figures are unofficial until the Dec 1, 2026 certification.*

## Top-of-ballot races, including the four US House districts

> Added Nov 24, 2026. Scope: every top-of-ballot race on the 2026\* Kansas ballot, federal and state: US Senate, US House KS-1 to KS-4, Governor, Secretary of State, State Treasurer and Commissioner of Insurance. **The Attorney General race is excluded by design** and is not computed. Legislative and State Board of Education races are not included. Same hypothetical what-if, constants and residuals as above; the residual is still a statistical distance from a fitted line, **not evidence of injected votes**. \*2026 figures are UNOFFICIAL (SOS election night, last updated 11/08/2026 9:15 PM CST; certification Dec 1, 2026).

### Assumptions for this section

1. Same equation and residuals as the sections above: S\* = 67.6004 × (D/100) + 6.3014 on the governor race, residual votes = residual points ÷ 100 × county governor votes, rounded to whole votes. The residual is treated as the injected amount and removed entirely.
2. **US House allocation.** A county's residual votes go to the US House district that contains it. Four counties are split between two districts (Douglas, Jackson, Pawnee and Wyandotte). In those, the county's residual votes are divided between the districts in proportion to each district's share of the county's total US House votes, using the SOS county-by-district results, and rounded to whole votes by the largest-remainder method so the pieces add up to the county's residual exactly.
3. Applying a governor-fit residual to US House races is an extrapolation; the equation was fit only on the governor race.
4. Variants are as above: removal (D votes and race total both reduced) and flip (votes moved from D to R, total unchanged). Margin is D share − R share of all votes in the race (Libertarian candidates stay in the denominator). Competitive means within 5 points.
5. The statewide rows (US Senate, Governor, Secretary of State, Treasurer, Insurance) are the same verified figures as in the tables above.

### Combined top-of-ballot summary (margins)

| Level | Race | Before | Main: removal | Main: flip | All residuals: removal | All residuals: flip | Winner change (main scenario) |
|---|---|---|---|---|---|---|---|
| Federal | US Senate | D +5.05 | D +3.76 | D +2.37 | D +4.93 | D +4.79 | No |
| Federal | US House KS-1 | R +21.57 | R +24.03 | R +25.54 | R +22.35 | R +22.84 | No |
| Federal | US House KS-2 | R +6.17 | R +7.23 | R +8.14 | R +5.05 | R +4.03 | No |
| Federal | US House KS-3 | D +21.19 | D +21.03 | D +20.80 | D +22.09 | D +23.50 | No |
| Federal | US House KS-4 | R +9.46 | R +12.32 | R +14.55 | R +12.21 | R +14.36 | No |
| State | Governor | D +0.70 | R +0.66 | R +1.99 | D +0.57 | D +0.43 | Flips D → R |
| State | Secretary of State | R +0.81 | R +2.20 | R +3.52 | R +0.95 | R +1.08 | No |
| State | State Treasurer | R +6.88 | R +8.36 | R +9.60 | R +7.03 | R +7.15 | No |
| State | Commissioner of Insurance | R +1.59 | R +2.99 | R +4.31 | R +1.73 | R +1.86 | No |

### Seats and offices won, before and after

| Group | Before | Main: removal | Main: flip | All residuals: removal | All residuals: flip |
|---|---|---|---|---|---|
| Federal: US Senate + 4 US House seats | 2 D, 3 R | 2 D, 3 R | 2 D, 3 R | 2 D, 3 R | 2 D, 3 R |
| US House only (4 seats) | 1 D, 3 R | 1 D, 3 R | 1 D, 3 R | 1 D, 3 R | 1 D, 3 R |
| State: 4 statewide offices (AG excluded) | 1 D, 3 R | 0 D, 4 R | 0 D, 4 R | 1 D, 3 R | 1 D, 3 R |

### US House districts in detail

| District | Democrat | Republican | Counties | Votes removed (main) | D share before → after (removal) | Margin before | After (removal) | After (flip) | Status after (removal) |
|---|---|---|---|---|---|---|---|---|---|
| KS-1 | Lauren Reinhold | Tracey Mann | 60 | 5,038 | 37.86% → 36.60% | R +21.57 (54,633 votes) | R +24.03 (59,671 votes) | R +25.54 (64,709 votes) | R |
| KS-2 | Don Coover | Derek Schmidt | 27 | 2,419 | 45.04% → 44.50% | R +6.17 (15,166 votes) | R +7.23 (17,585 votes) | R +8.14 (20,004 votes) | R |
| KS-3 | Sharice L. Davids | Eric Jenkins | 5 | 662 | 59.57% → 59.49% | D +21.19 (71,513 votes) | D +21.03 (70,851 votes) | D +20.80 (70,189 votes) | D |
| KS-4 | Katy Tyndell | Ron Estes | 17 | 6,614 | 44.08% → 42.62% | R +9.46 (24,587 votes) | R +12.32 (31,201 votes) | R +14.55 (37,815 votes) | R |

The four districts' removed votes add up to 14,733, the statewide total of positive residual votes.

Secondary scenario (all residuals applied):

| District | Net votes applied | Margin before | After (removal) | After (flip) | Status after (flip) |
|---|---|---|---|---|---|
| KS-1 | +1,616 | R +21.57 (54,633 votes) | R +22.35 (56,249 votes) | R +22.84 (57,865 votes) | R |
| KS-2 | −2,628 | R +6.17 (15,166 votes) | R +5.05 (12,538 votes) | R +4.03 (9,910 votes) | R (competitive) |
| KS-3 | −3,901 | D +21.19 (71,513 votes) | D +22.09 (75,414 votes) | D +23.50 (79,315 votes) | D |
| KS-4 | +6,369 | R +9.46 (24,587 votes) | R +12.21 (30,956 votes) | R +14.36 (37,325 votes) | R |

A negative net means the district's counties sit below the fitted line on balance, so the secondary scenario adds Democratic votes there.

### Split counties: how residual votes were divided (sorted by population)

| County | Population (2025) | District | US House votes in county | Share of county's US House votes | County residual votes | Allocated (main) | Allocated (all residuals) |
|---|---|---|---|---|---|---|---|
| Wyandotte | 170,597 | KS-2 | 27,488 | 64.22% | −3,899 | 0 | −2,504 |
| Wyandotte | 170,597 | KS-3 | 15,313 | 35.78% | −3,899 | 0 | −1,395 |
| Douglas | 120,920 | KS-1 | 39,518 | 78.16% | −3,245 | 0 | −2,536 |
| Douglas | 120,920 | KS-2 | 11,045 | 21.84% | −3,245 | 0 | −709 |
| Jackson | 13,438 | KS-1 | 4,940 | 94.26% | +16 | 15 | +15 |
| Jackson | 13,438 | KS-2 | 301 | 5.74% | +16 | 1 | +1 |
| Pawnee | 5,991 | KS-1 | 1,016 | 49.34% | +55 | 27 | +27 |
| Pawnee | 5,991 | KS-4 | 1,043 | 50.66% | +55 | 28 | +28 |

Douglas and Wyandotte have negative residuals, so nothing is removed from them in the main scenario.

### What flips or becomes competitive (top of ballot)

- **Governor** is the only top-of-ballot race that changes winner: D +0.70 becomes R +0.66 (removal) or R +1.99 (flip).
- **US Senate** stays Democratic but becomes competitive: D +5.05 → D +3.76 (removal) or D +2.37 (flip).
- **US House: no seat changes in any scenario.** KS-3 stays Democratic (D +21.19 → D +21.03 with removal). KS-1, KS-2 and KS-4 stay Republican, and their Republican margins widen in the main scenario. The House delegation stays 1 D, 3 R.
- **KS-2** is the only district that moves inside 5 points, and only in the secondary scenario with the flip variant (R +6.17 → R +4.03), because its counties sit below the line on balance.
- **Secretary of State and Insurance** stay Republican and competitive; **Treasurer** stays Republican and not competitive.

**Verification for this section:** two independent scripts (HTML parser vs regular expressions, each with its own allocation code) computed every US House figure from the raw SOS county pages and agreed with 0 mismatches; for each district the county figures add up exactly to the statewide district totals on the SOS pages. A separate page check confirmed every number in this section with 0 mismatches. 2026 figures are unofficial until the Dec 1, 2026 certification.
