# Graphs

> **\*2026 figures are UNOFFICIAL.** They are the Kansas Secretary of State (SOS) election-night results ([ent.sos.ks.gov](https://ent.sos.ks.gov/)), county pages last updated 11/08/2026 9:15 PM CST, re-downloaded for all 105 counties on 11/19/2026 and unchanged. They exclude provisional ballots; county canvasses were due Nov 16, 2026 and the State Board of Canvassers certifies the results Dec 1, 2026. 2022 figures are SOS official results. Governor race only. Denominator: total governor votes, all candidates, in both years (never ballots cast; see [Locked Kansas Formula](Locked-Kansas-Formula)). Registration: all registered voters, active + inactive, SOS county reports of Nov 1, 2022 and Oct 1, 2026 (the Nov 2026 report is not posted). These pages measure a pattern; they make no claim about intent, fraud or cause.

All charts use the governor-votes denominator in both years and list counties largest to smallest population unless the title says otherwise. Images are stored in the [Kansas-Election-Analysis repo](https://github.com/mbenson8989/Kansas-Election-Analysis).

## 1. County slope chart

![County slope chart, G 2022 to G 2026](https://raw.githubusercontent.com/mbenson8989/Kansas-Election-Analysis/main/KS_Slope_G2022_to_G2026_County_Slope_Chart.png)

*Each gray line is one county, from its 2022 surplus G to its 2026\* surplus G. G rose in 24 counties and fell in 81. Orange: the five ceiling counties, the largest upward shifts (Seward +16.52\*, Ford +10.09\*, Finney +8.82\*, Wyandotte +8.18\*, Montgomery +5.90\*). Blue: the ten floor counties (most Republican baseline). Each highlighted line is labeled with its ΔG.*

## 2. Forward surplus fit: S against D

![Forward surplus fit, S = m(D/100) + b, 2022 and 2026](https://raw.githubusercontent.com/mbenson8989/Kansas-Election-Analysis/main/KS_Forward_Surplus_Fit_S_vs_D.png)

*Kansas-only least-squares lines. 2022: S = 40.16·(D/100) + 11.10, R² 0.304, residual SD 4.38. 2026\*: S = 67.60·(D/100) + 6.30, R² 0.681, residual SD 3.31. Shaded band: ±1 residual SD.*

## 3. ΔG by population

![Delta-G for all 105 counties in population order, floor and ceiling marked](https://raw.githubusercontent.com/mbenson8989/Kansas-Election-Analysis/main/KS_DeltaG_Bars_by_Population.png)

*All 105 counties in population order. Ceiling: Seward is the highest ΔG\*. Dotted lines: floor constant −0.62 and metro ceiling constant +2.83.*

![Delta-G by county with names, trend against log population](https://raw.githubusercontent.com/mbenson8989/Kansas-Election-Analysis/main/KS_DeltaG_by_Population_Scatter_Names.png)

*ΔG\* by county with the trend against log population (+2.85 points per tenfold population). Red: Seward, the ceiling. Orange: the five lowest ΔG (Russell, Jewell, Marshall, Ottawa, Chase).*

## 4. Stacked share bars with registration loss

![Democratic vote share with gain stacked, registered-Democrat loss below, by population](https://raw.githubusercontent.com/mbenson8989/Kansas-Election-Analysis/main/KS_Stacked_Share_Reg_Loss_by_Population.png)

*Blue: 2022 Democratic share of governor votes. Amber stacked on top: the 2022 to 2026\* gain. Dotted outline: where the share fell. Navy below zero (right axis, head count): the drop in registered Democrats. Democratic share rose in 17 counties; registered Democrats fell in 93.*

![The same bars sorted by 2022 Democratic share](https://raw.githubusercontent.com/mbenson8989/Kansas-Election-Analysis/main/KS_Stacked_Share_Reg_Loss_by_2022_Dem_Share.png)

*The same bars sorted by 2022 Democratic share, highest to lowest. Floor: Wallace (lowest 2022 share). Ceiling: Seward (highest ΔG).*

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Locked Kansas Formula](Locked-Kansas-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
