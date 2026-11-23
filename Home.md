# Kansas 2022 vs 2026 Governor Race: ΔG Method

> **\*2026 figures are UNOFFICIAL.** They are the Kansas Secretary of State (SOS) election-night results ([ent.sos.ks.gov](https://ent.sos.ks.gov/)), county pages last updated 11/08/2026 9:15 PM CST, re-downloaded for all 105 counties on 11/19/2026 and unchanged. They exclude provisional ballots; county canvasses were due Nov 16, 2026 and the State Board of Canvassers certifies the results Dec 1, 2026. 2022 figures are SOS official results. Governor race only. Denominator: total governor votes, all candidates, in both years (never ballots cast; see [Locked Kansas Formula](Locked-Kansas-Formula)). Registration: all registered voters, active + inactive, SOS county reports of Nov 1, 2022 and Oct 1, 2026 (the Nov 2026 report is not posted). These pages measure a pattern; they make no claim about intent, fraud or cause.

Method developed by Morissa Benson (CD3 Vice Chair, Nebraska GOP). It began with her [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) on the [Nebraska Election Analysis wiki](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki), the origin of the ΔG method. This wiki applies the same county-by-county arithmetic to all 105 Kansas counties, using Kansas SOS numbers only, with one Kansas-specific change: the denominator is total governor votes in both years, because the Kansas ballots-cast data is not usable (see [Locked Kansas Formula](Locked-Kansas-Formula)). Compiled Nov 19 2026.

**New here? Start with the [README](README).** &nbsp;|&nbsp; **[Resources](Resources): ten shareable county graphics and a Guarantee Clause graphic.**

## Contents

Start with the Cedar County audit in Nebraska. That is where the method began. The Kansas pages then build up from one county (Seward) to the six largest counties, to all 105 counties, and to the formula.

1. [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) (Nebraska wiki): where the method started
2. [Bottom-Up Reverse Math](Reverse-Math): Seward → the six largest counties → all 105 counties, and the Kansas-only constants fitted from Kansas data
3. [Locked Kansas Formula](Locked-Kansas-Formula): the equation, why Kansas uses governor votes, and a blank fill-in template
4. [Floor and Ceiling Counties](Floor-and-Ceiling): the counties at the top and bottom, the floor and ceiling constants, and the ballots-cast (over-ballot) check
5. [Graphs](Graphs): county slope chart, forward-fit scatter, ΔG by population, stacked share bars with registration loss
6. [Kansas County PDF Information](Kansas-County-PDF-Information): downloadable 105-county PDF of Democratic registration, Democratic governor votes and total governor votes, 2022 vs 2026\*

## Statewide at a glance

| Measure | 2022 (official) | 2026\* (unofficial) | Change |
|---|---|---|---|
| Democratic registration (active + inactive) | 523,317 | 521,669 | −1,648 |
| Total registration (active + inactive) | 1,975,535 | 2,027,520 | +51,985 |
| Democratic governor votes | 499,849 (Kelly) | 551,243\* (Holscher) | +51,394\* |
| Total governor votes, all candidates | 1,008,998 (4 candidates) | 1,094,842\* (2 candidates) | +85,844\* |
| Democratic share of governor votes | 49.54% | 50.35%\* | +0.81 pts\* |
| Democratic registration share | 26.49% | 25.73% | −0.76 pts |
| G = vote share − registration share | +23.05 | +24.62\* | ΔG +1.57\* |

## County results in brief

- **ΔG rose in 24 counties and fell in 81.** County median ΔG is −1.95\* (mean −1.50\*), ranging from −6.61\* (Russell) to +16.52\* (Seward). Democratic vote share rose in 17 counties; registered Democrats fell in 93 of 105.
- **Ceiling counties** (five largest ΔG): Seward +16.52\*, Ford +10.09\*, Finney +8.82\*, Wyandotte +8.18\*, Montgomery +5.90\*.
- **Floor counties** (most Republican baseline): Wallace has the lowest 2022 Democratic vote share in the state (11.61%). The ten-county floor cluster is Wallace, Chautauqua, Sheridan, Ness, Wichita, Cheyenne, Scott, Morton, Gove, Logan; its median ΔG, the **floor constant**, is −0.62\*.
- **Size slope:** ΔG rises +2.85 points for every tenfold increase in population (r = 0.43, p = 4.8e-06). The **ceiling constant** (median ΔG of Johnson, Sedgwick, Wyandotte) is +2.83\*; with Douglas, Riley and Shawnee added it is +0.94\*.
- **Kansas-only constants** (least squares, S = m·(D/100) + b, Kansas data only): 2022 m = 40.16, b = 11.10 (R² 0.304, residual SD 4.38 pts); 2026\* m = 67.60, b = 6.30 (R² 0.681, residual SD 3.31 pts). The Kansas multiplier m sits well above the Nebraska / Iowa / South Dakota range in both years. See [Bottom-Up Reverse Math](Reverse-Math#kansas-only-constants-forward-surplus-fit).

## Read this before using the numbers

- **Kansas moved little overall, and unevenly.** Statewide ΔG is +1.57\*, and most counties fell. The largest rises are concentrated in southwest Kansas (Seward, Ford, Finney) and in Wyandotte.
- **The field changed.** 2022 had four governor candidates (Kelly, Schmidt, Pyle, Cordell; 31,558 votes went to Pyle and Cordell). 2026 had two. Because the denominator is all governor votes, some of the change in Democratic share reflects the smaller field.
- **A large ΔG is not evidence of altered votes.** Candidate choice, crossover voting by Republicans and unaffiliated voters, turnout differences, and registration-list maintenance all move these numbers. The arithmetic cannot separate them.
- **2026 is unofficial.** Every 2026 figure is marked \* and will be re-run after the Dec 1, 2026 state certification.

## Verification

Every county figure on these pages was computed twice, by two independently written programs reading the raw SOS files: pass A (pandas) and pass B (openpyxl/csv with exact fractions, and 2026 votes re-read from the 105 SOS county pages downloaded again on Nov 19). Both passes checked 105 counties × 16 fields = 1,680 figures, with **0 mismatches** between them and 0 mismatches against the published county CSV. County sums equal the SOS statewide totals in both years (2022: Kelly 499,849, Schmidt 477,591; 2026\*: Holscher 551,243, Masterson 543,599). Every number written into these pages was then checked against the pass outputs by script. Reports are in the repo's `verification/` folder.

## Sources

All election and registration numbers come from the Kansas Secretary of State. Population (used only for sort order and the size slope) is from the U.S. Census Bureau. Retrieved Nov 15–19, 2026 (America/Chicago).

| Data | Status | URL |
|---|---|---|
| 2022 general, governor results by precinct (county totals) | OFFICIAL | https://sos.ks.gov/elections/election-results.html (Governor/Lt. Governor 2022 General Election) |
| 2022 general, official vote totals (statewide check) | OFFICIAL | https://sos.ks.gov/elections/election-results.html (2022 Official General Election Results) |
| 2022 general, turnout information (ballots cast, advance ballots returned by mail) | OFFICIAL, but broken in 6 counties (see [Floor and Ceiling](Floor-and-Ceiling#ballots-cast-check-texas-style)) | https://sos.ks.gov/elections/election-results.html (2022 General Election Turnout Information) |
| 2026 general, governor results by county (Holscher D, Masterson R) | **UNOFFICIAL\*** (last updated 11/08/2026 9:15 PM; all 4,168 precincts reporting) | https://ent.sos.ks.gov/ (county pages, e.g. https://ent.sos.ks.gov/Seward.html) |
| Voter registration by county and party, Nov 1, 2022 | SOS monthly report | https://sos.ks.gov/elections/voter-registration-statistics.html (11-2022-Voter-Registration-Numbers-by-County.xlsx) |
| Voter registration by county and party, Oct 1, 2026 (latest posted) | SOS monthly report | https://sos.ks.gov/elections/voter-registration-statistics.html (10-2026-Voter-Registration-Numbers-by-County.xlsx) |
| County population, July 1, 2025 | U.S. Census Bureau Vintage 2025 | https://www2.census.gov/programs-surveys/popest/datasets/2020-2025/counties/totals/co-est2025-alldata.csv |

Data files, charts and scripts: [mbenson8989/Kansas-Election-Analysis](https://github.com/mbenson8989/Kansas-Election-Analysis).

**Other state wikis:** [Nebraska](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki) · [Iowa](https://github.com/mbenson8989/Iowa-Election-Analysis/wiki) · [South Dakota](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki) · [Texas](https://github.com/mbenson8989/Texas-Election-Analysis/wiki) · [Michigan](https://github.com/mbenson8989/Michigan-Election-Analysis/wiki)

## Added Nov 19, 2026: expected-loss residual layer

At Morissa Benson's request, [Bottom-Up Reverse Math](Reverse-Math#expected-loss-residual-and-backward-solved-offset-votes-neiasd-method) now has a separate, labelled section that applies the Nebraska / Iowa / South Dakota reverse step: residual = ΔG − expected loss from the registration-share decline, then solved backward for offset votes, still on the governor-votes denominator. The locked G and ΔG above are unchanged. Statewide, the residual is +0.81\* points (+8,868\* votes pooled); the county median is −2.93\*, and the residual is negative in 88 of 105 counties. 2026 figures are unofficial.

---
**Related:** [Bottom-Up Reverse Math](Reverse-Math) · [Locked Kansas Formula](Locked-Kansas-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
