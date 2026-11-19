# Bottom-Up Reverse Math

> **\*2026 figures are UNOFFICIAL.** They are the Kansas Secretary of State (SOS) election-night results ([ent.sos.ks.gov](https://ent.sos.ks.gov/)), county pages last updated 11/08/2026 9:15 PM CST, re-downloaded for all 105 counties on 11/19/2026 and unchanged. They exclude provisional ballots; county canvasses were due Nov 16, 2026 and the State Board of Canvassers certifies the results Dec 1, 2026. 2022 figures are SOS official results. Governor race only. Denominator: total governor votes, all candidates, in both years (never ballots cast; see [Locked Kansas Formula](Locked-Kansas-Formula)). Registration: all registered voters, active + inactive, SOS county reports of Nov 1, 2022 and Oct 1, 2026 (the Nov 2026 report is not posted). These pages measure a pattern; they make no claim about intent, fraud or cause.

The same arithmetic at three levels, from one county up to the whole state, then the Kansas-only constants fitted across all 105 counties. Denominator: total governor votes, all candidates, both years. The method comes from the [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) in Nebraska.

## Step 1: Seward County (the ceiling county)

| Step | Value |
|---|---|
| Democratic share of governor votes | 37.50% (2022: 1,104 of 2,944) → 54.48%\* (2026: 2,274 of 4,174\*): **+16.98 points\*** |
| Democratic registration share | 22.50% (2,457 of 10,919) → 22.96% (2,637 of 11,483): **+0.46 points** |
| G 2022 = vote share − registration share | 37.50 − 22.50 = **+15.00** |
| G 2026\* | 54.48 − 22.96 = **+31.52\*** |
| ΔG = G 2026 − G 2022 | **+16.52 points\***, the largest in Kansas |
| Registered Democrats | 2,457 → 2,637 (+180): Seward is a **non-loss county** (raw numbers only, no registration-loss step) |

## Step 2: the six largest counties

Largest to smallest population.

| County | Population | Dem reg 2022 → 2026 | Dem gov votes 2022 → 2026\* | Total gov votes 2022 → 2026\* | G 2022 | G 2026\* | ΔG\* |
|---|---|---|---|---|---|---|---|
| Johnson | 636,906 | 151,045 → 159,036 | 155,104 → 181,336 | 262,697 → 295,428 | +26.46 | +27.90 | +1.44 |
| Sedgwick | 538,433 | 87,841 → 90,047 | 77,727 → 95,071 | 155,206 → 181,679 | +23.76 | +26.59 | +2.83 |
| Shawnee | 178,607 | 36,863 → 35,880 | 39,312 → 39,734 | 65,914 → 69,600 | +28.22 | +26.59 | −1.63 |
| Wyandotte | 170,597 | 44,524 → 42,849 | 23,772 → 31,277 | 35,044 → 42,904 | +19.56 | +27.74 | +8.18 |
| Douglas | 120,920 | 37,265 → 36,810 | 35,796 → 38,599 | 47,396 → 50,732 | +30.19 | +30.63 | +0.44 |
| Leavenworth | 84,590 | 13,744 → 13,182 | 12,480 → 13,210 | 26,893 → 28,286 | +21.07 | +24.20 | +3.13 |

Wyandotte (+8.18\*) is the only one of the six among the five ceiling counties. Shawnee is the only one of the six where ΔG fell. The six largest counties' median ΔG (+2.14\*) is above the state median (−1.95\*), which is the size slope described below.

## Step 3: all 105 counties

| Group | Counties | Dem vote share | Dem registration share | Vote-share change\* | Reg-share change | Pooled ΔG\* | County median ΔG\* (range) |
|---|---|---|---|---|---|---|---|
| Six largest counties | 6 | 58.03% → 59.71%\* | 32.48% → 32.10% | +1.68 | −0.38 | +2.06 | +2.14 (−1.63 to +8.18) |
| Other counties | 99 | 37.43% → 35.67%\* | 18.27% → 16.91% | −1.76 | −1.35 | −0.41 | −2.11 (−6.61 to +16.52) |
| All Kansas counties | 105 | 49.54% → 50.35%\* | 26.49% → 25.73% | +0.81 | −0.76 | +1.57 | −1.95 (−6.61 to +16.52) |

- ΔG rose in 24 of 105 counties and fell in 81. County-level SD of ΔG: 3.70 points.
- **Size slope:** ΔG = -12.76 + 2.85 × log10(population). That is +2.85 points per tenfold population (r = 0.43, R² = 0.185, p = 4.8e-06). Larger counties moved more toward the Democratic candidate than small ones, but county size explains under a fifth of the spread.

## Kansas-only constants (forward surplus fit)

Kansas's own constants are fitted from Kansas data only; no other state's constant is reused. For each county, S = G (Democratic vote share − Democratic registration share, in points) and D = Democratic registration share (%). Ordinary least squares across the 105 counties fits **S = m × (D/100) + b**.

| Fit | n | m (multiplier) | b (offset, pts) | R² | Residual SD (pts) | Counties within ±2 / ±5 pts of the line |
|---|---|---|---|---|---|---|
| 2022 (official) | 105 | 40.16 (95% CI 28.30 to 52.03) | 11.10 (9.09 to 13.12) | 0.304 | 4.38 | 35 / 77 |
| 2026\* (unofficial) | 105 | 67.60 (58.55 to 76.65) | 6.30 (4.88 to 7.72) | 0.681 | 3.31 | 52 / 92 |
| Pooled, both years | 210 | 54.26 (46.63 to 61.88) | 8.56 (7.31 to 9.80) | 0.486 | 4.00 | 88 / 165 |

**How to read it.** A county with D = 20% registered Democrats is expected to have S = m × 0.20 + b: in 2022 about 19.14 points, in 2026\* about 19.82 points. In both years the Democratic candidate ran further ahead of Democratic registration in counties with more registered Democrats.

**Tightness.** The residual SD (the typical distance of a county from the fitted line) tightened from 4.38 points in 2022 to 3.31 in 2026\*, and R² rose from 0.304 to 0.681. Testing both years in one model, the 2026 line is steeper (m larger by 27.44, p = 3.4e-04) with a lower offset (b lower by 4.80, p = 1.3e-04). In 2026\* county surplus followed registration share more closely than in 2022.

### Compared with neighboring states

Same fit, run on each state's own saved county files (Nebraska and Iowa recomputed here from their wiki CSVs; South Dakota from its saved fit). "Governor votes" is the Kansas-comparable denominator; Nebraska, Iowa and South Dakota's own wikis divide by ballots cast. Shown as m / b.

| State | 2022, governor votes | 2026\*, governor votes | 2022, ballots | 2026\*, ballots |
|---|---|---|---|---|
| Nebraska (93) | -11.32 / 3.12 | 29.85 / 3.26 | -13.08 / 3.02 | 27.25 / 3.19 |
| Iowa (99) | 21.98 / -0.91 | 34.20 / 16.44 | 21.26 / -0.95 | 33.49 / 16.14 |
| South Dakota (66) | -5.28 / 4.63 | 5.13 / 6.98 | -6.75 / 4.61 | 3.70 / 6.88 |
| **Kansas (105)** | **40.16 / 11.10** | **67.60 / 6.30** | not computed (ballots data unusable) | not computed (not posted) |

**Flag: Kansas's multiplier m is far outside the neighbor band in both years.** On the governor-votes basis, the 2022 band for m is −11.32 to 21.98, and Kansas is 18.18 above its top (3.0 Kansas standard errors). The 2026\* band is 5.13 to 34.20, and Kansas is 33.40 above its top (7.3 SE). Kansas's 95% confidence interval does not overlap the band in either year. The offset b is outside the band in 2022 (11.10 vs −0.91 to 4.63) and inside it in 2026\* (6.30 vs 3.26 to 16.44). Registration definitions differ by state (South Dakota's fit uses active registration), and several neighbors' 2026 figures are also unofficial, so the comparison is descriptive.

## Not computed here

The locked Kansas method has no expected-loss step, no registration-drop subtraction, and no backward-solved "implied extra votes" layer. ΔG is the reported number.

## What the arithmetic cannot tell you

- **Field size changed.** 2022 had four governor candidates and 2026 had two. With all governor votes as the denominator, a county where third-party voters in 2022 went Democratic in 2026 shows a larger ΔG for that reason alone.
- **Registered Democrats are not the only people who vote for Democrats.** Unaffiliated voters were 27.54% of registrants statewide on Nov 1, 2022 (544,000 of 1,975,535).
- **2026 is unofficial.** These totals come from the SOS election-night site and exclude provisional ballots. They will be re-run after the Dec 1 certification.

## All 105 counties

Largest to smallest population. G = 100 × Dem governor votes ÷ total governor votes − 100 × Dem registered ÷ total registered.

**Part A: 2022 (official).** Votes, registration and G.

| County | Population | Dem gov votes 2022 | Total gov votes 2022 | Dem reg 2022 | Total reg 2022 | G 2022 |
|---|---|---|---|---|---|---|
| Johnson | 636,906 | 155,104 | 262,697 | 151,045 | 463,528 | +26.46 |
| Sedgwick | 538,433 | 77,727 | 155,206 | 87,841 | 333,718 | +23.76 |
| Shawnee | 178,607 | 39,312 | 65,914 | 36,863 | 117,336 | +28.22 |
| Wyandotte | 170,597 | 23,772 | 35,044 | 44,524 | 92,225 | +19.56 |
| Douglas | 120,920 | 35,796 | 47,396 | 37,265 | 82,198 | +30.19 |
| Leavenworth | 84,590 | 12,480 | 26,893 | 13,744 | 54,257 | +21.07 |
| Riley | 72,598 | 10,849 | 18,195 | 11,014 | 39,003 | +31.39 |
| Butler | 69,484 | 9,042 | 23,756 | 7,874 | 46,499 | +21.13 |
| Reno | 61,539 | 8,813 | 20,776 | 8,633 | 41,774 | +21.75 |
| Saline | 53,377 | 8,036 | 17,731 | 7,240 | 36,696 | +25.59 |
| Crawford | 39,008 | 5,432 | 11,834 | 7,445 | 26,600 | +17.91 |
| Finney | 37,505 | 2,924 | 7,191 | 4,720 | 21,380 | +18.59 |
| Geary | 36,338 | 3,094 | 6,075 | 4,392 | 18,253 | +26.87 |
| Miami | 36,240 | 5,050 | 13,494 | 4,795 | 25,888 | +18.90 |
| Cowley | 34,382 | 4,327 | 10,671 | 4,386 | 20,629 | +19.29 |
| Ford | 33,993 | 2,348 | 5,994 | 3,813 | 15,812 | +15.06 |
| Harvey | 33,580 | 6,206 | 12,917 | 5,854 | 23,637 | +23.28 |
| Lyon | 32,266 | 5,380 | 10,128 | 5,331 | 21,057 | +27.80 |
| Montgomery | 30,177 | 2,746 | 9,611 | 3,881 | 20,461 | +9.60 |
| McPherson | 30,064 | 4,158 | 11,044 | 2,923 | 18,937 | +22.21 |
| Ellis | 29,075 | 4,248 | 10,552 | 3,755 | 19,526 | +21.03 |
| Pottawatomie | 27,186 | 3,789 | 10,503 | 2,648 | 18,122 | +21.46 |
| Franklin | 26,299 | 3,823 | 9,535 | 3,758 | 19,660 | +20.98 |
| Barton | 24,790 | 2,645 | 8,095 | 2,309 | 16,279 | +18.49 |
| Sumner | 22,312 | 2,926 | 7,890 | 3,014 | 17,084 | +19.44 |
| Seward | 21,073 | 1,104 | 2,944 | 2,457 | 10,919 | +15.00 |
| Labette | 19,685 | 2,287 | 5,927 | 2,807 | 13,259 | +17.42 |
| Cherokee | 19,105 | 1,833 | 6,433 | 3,145 | 14,666 | +7.05 |
| Dickinson | 18,637 | 2,414 | 6,943 | 1,854 | 13,820 | +21.35 |
| Jefferson | 18,296 | 3,380 | 7,622 | 2,669 | 13,244 | +24.19 |
| Atchison | 16,172 | 2,185 | 5,480 | 2,662 | 11,376 | +16.47 |
| Osage | 15,693 | 2,449 | 6,285 | 2,066 | 12,020 | +21.78 |
| Neosho | 15,637 | 1,854 | 5,106 | 1,993 | 11,451 | +18.91 |
| Bourbon | 14,319 | 1,474 | 4,839 | 2,431 | 12,184 | +10.51 |
| Jackson | 13,438 | 2,081 | 5,089 | 1,800 | 9,146 | +21.21 |
| Allen | 12,302 | 1,579 | 4,138 | 1,470 | 8,834 | +21.52 |
| Marion | 11,634 | 1,709 | 4,815 | 1,062 | 8,045 | +22.29 |
| Nemaha | 10,054 | 1,276 | 4,609 | 1,113 | 7,384 | +12.61 |
| Linn | 9,950 | 979 | 3,723 | 1,019 | 7,312 | +12.36 |
| Marshall | 9,852 | 1,523 | 3,899 | 1,330 | 7,041 | +20.17 |
| Rice | 9,266 | 985 | 3,112 | 929 | 6,428 | +17.20 |
| Pratt | 9,117 | 1,168 | 3,128 | 780 | 5,514 | +23.19 |
| Brown | 9,104 | 1,180 | 3,367 | 1,005 | 6,513 | +19.62 |
| Cloud | 8,833 | 1,014 | 3,205 | 862 | 5,892 | +17.01 |
| Coffey | 8,467 | 1,049 | 3,443 | 823 | 6,160 | +17.11 |
| Wilson | 8,299 | 769 | 3,290 | 601 | 5,240 | +11.90 |
| Anderson | 8,018 | 835 | 2,908 | 945 | 5,537 | +11.65 |
| Clay | 7,990 | 1,105 | 3,301 | 612 | 5,740 | +22.81 |
| Thomas | 7,725 | 782 | 2,888 | 558 | 5,298 | +16.55 |
| Doniphan | 7,594 | 648 | 2,644 | 582 | 4,887 | +12.60 |
| Kingman | 7,029 | 971 | 3,100 | 691 | 5,396 | +18.52 |
| Grant | 7,028 | 489 | 1,613 | 484 | 3,760 | +17.44 |
| Wabaunsee | 7,018 | 1,257 | 3,353 | 783 | 5,321 | +22.77 |
| Russell | 6,581 | 886 | 2,717 | 552 | 4,589 | +20.58 |
| Ellsworth | 6,257 | 866 | 2,238 | 711 | 4,030 | +21.05 |
| Pawnee | 5,991 | 827 | 2,155 | 578 | 3,786 | +23.11 |
| Greenwood | 5,826 | 753 | 2,320 | 563 | 4,859 | +20.87 |
| Sherman | 5,763 | 484 | 2,052 | 354 | 3,747 | +14.14 |
| Ottawa | 5,744 | 695 | 2,388 | 472 | 4,386 | +18.34 |
| Gray | 5,652 | 428 | 1,718 | 421 | 3,283 | +12.09 |
| Mitchell | 5,590 | 718 | 2,375 | 519 | 4,160 | +17.76 |
| Washington | 5,533 | 511 | 2,257 | 280 | 3,571 | +14.80 |
| Harper | 5,370 | 577 | 1,979 | 485 | 3,618 | +15.75 |
| Morris | 5,348 | 942 | 2,244 | 607 | 3,918 | +26.49 |
| Norton | 5,288 | 473 | 1,799 | 328 | 3,309 | +16.38 |
| Stevens | 4,984 | 302 | 1,401 | 284 | 3,246 | +12.81 |
| Scott | 4,815 | 346 | 1,699 | 277 | 3,438 | +12.31 |
| Phillips | 4,728 | 465 | 2,187 | 291 | 3,930 | +13.86 |
| Rooks | 4,646 | 541 | 2,104 | 315 | 3,650 | +17.08 |
| Republic | 4,640 | 494 | 1,970 | 386 | 3,489 | +14.01 |
| Barber | 4,083 | 403 | 1,745 | 310 | 2,913 | +12.45 |
| Stafford | 4,005 | 458 | 1,571 | 277 | 2,567 | +18.36 |
| Kearny | 3,888 | 220 | 957 | 279 | 2,237 | +10.52 |
| Meade | 3,852 | 309 | 1,312 | 341 | 3,373 | +13.44 |
| Haskell | 3,599 | 250 | 994 | 240 | 2,337 | +14.88 |
| Smith | 3,566 | 403 | 1,645 | 296 | 2,753 | +13.75 |
| Chautauqua | 3,321 | 200 | 1,182 | 230 | 2,493 | +7.69 |
| Osborne | 3,285 | 394 | 1,440 | 354 | 2,654 | +14.02 |
| Woodson | 3,118 | 324 | 1,185 | 260 | 2,172 | +15.37 |
| Lincoln | 2,861 | 344 | 1,204 | 237 | 2,126 | +17.42 |
| Rush | 2,845 | 390 | 1,328 | 248 | 2,226 | +18.23 |
| Jewell | 2,830 | 268 | 1,208 | 191 | 2,162 | +13.35 |
| Trego | 2,740 | 342 | 1,263 | 288 | 2,097 | +13.34 |
| Decatur | 2,716 | 283 | 1,132 | 227 | 2,132 | +14.35 |
| Logan | 2,661 | 237 | 1,105 | 164 | 1,879 | +12.72 |
| Edwards | 2,640 | 333 | 1,093 | 292 | 1,930 | +15.34 |
| Gove | 2,631 | 248 | 1,161 | 178 | 1,889 | +11.94 |
| Ness | 2,617 | 208 | 1,157 | 196 | 1,929 | +7.82 |
| Cheyenne | 2,604 | 207 | 1,018 | 187 | 1,966 | +10.82 |
| Chase | 2,572 | 463 | 1,185 | 294 | 1,886 | +23.48 |
| Hamilton | 2,500 | 175 | 605 | 153 | 1,372 | +17.77 |
| Morton | 2,470 | 167 | 808 | 213 | 2,002 | +10.03 |
| Elk | 2,458 | 283 | 1,076 | 226 | 1,826 | +13.92 |
| Kiowa | 2,432 | 234 | 944 | 137 | 1,471 | +15.47 |
| Rawlins | 2,431 | 308 | 1,148 | 193 | 2,042 | +17.38 |
| Sheridan | 2,427 | 197 | 1,112 | 181 | 1,843 | +7.89 |
| Graham | 2,371 | 280 | 1,033 | 194 | 1,781 | +16.21 |
| Wichita | 2,031 | 138 | 712 | 136 | 1,363 | +9.40 |
| Stanton | 1,986 | 124 | 517 | 143 | 1,086 | +10.82 |
| Clark | 1,900 | 220 | 852 | 185 | 1,539 | +13.80 |
| Comanche | 1,673 | 188 | 744 | 116 | 1,135 | +15.05 |
| Hodgeman | 1,619 | 181 | 807 | 142 | 1,290 | +11.42 |
| Lane | 1,508 | 164 | 681 | 89 | 1,127 | +16.19 |
| Wallace | 1,441 | 78 | 672 | 55 | 1,131 | +6.74 |
| Greeley | 1,182 | 114 | 453 | 42 | 851 | +20.23 |

**Part B: 2026\* (unofficial) and the change.** Votes, registration, G and ΔG = G 2026 − G 2022 (Part A). Same 105 counties, same order.

| County | Population | Dem gov votes 2026\* | Total gov votes 2026\* | Dem reg 2026 | Total reg 2026 | G 2026\* | ΔG\* |
|---|---|---|---|---|---|---|---|
| Johnson | 636,906 | 181,336 | 295,428 | 159,036 | 475,032 | +27.90 | +1.44 |
| Sedgwick | 538,433 | 95,071 | 181,679 | 90,047 | 349,829 | +26.59 | +2.83 |
| Shawnee | 178,607 | 39,734 | 69,600 | 35,880 | 117,658 | +26.59 | −1.63 |
| Wyandotte | 170,597 | 31,277 | 42,904 | 42,849 | 94,886 | +27.74 | +8.18 |
| Douglas | 120,920 | 38,599 | 50,732 | 36,810 | 80,985 | +30.63 | +0.44 |
| Leavenworth | 84,590 | 13,210 | 28,286 | 13,182 | 58,584 | +24.20 | +3.13 |
| Riley | 72,598 | 11,710 | 19,946 | 11,370 | 40,629 | +30.72 | −0.66 |
| Butler | 69,484 | 9,595 | 25,933 | 7,998 | 50,639 | +21.21 | +0.08 |
| Reno | 61,539 | 8,645 | 21,644 | 7,706 | 41,881 | +21.54 | −0.21 |
| Saline | 53,377 | 8,028 | 19,520 | 7,277 | 37,791 | +21.87 | −3.72 |
| Crawford | 39,008 | 5,610 | 12,188 | 6,967 | 28,071 | +21.21 | +3.30 |
| Finney | 37,505 | 4,553 | 9,191 | 4,647 | 20,992 | +27.40 | +8.82 |
| Geary | 36,338 | 3,360 | 6,716 | 4,314 | 19,198 | +27.56 | +0.69 |
| Miami | 36,240 | 5,352 | 14,042 | 4,593 | 26,437 | +20.74 | +1.84 |
| Cowley | 34,382 | 3,927 | 10,453 | 3,938 | 20,655 | +18.50 | −0.79 |
| Ford | 33,993 | 3,519 | 7,183 | 4,096 | 17,181 | +25.15 | +10.09 |
| Harvey | 33,580 | 6,306 | 13,653 | 5,569 | 23,244 | +22.23 | −1.05 |
| Lyon | 32,266 | 5,751 | 11,216 | 5,057 | 20,783 | +26.94 | −0.86 |
| Montgomery | 30,177 | 2,971 | 9,016 | 3,733 | 21,400 | +15.51 | +5.90 |
| McPherson | 30,064 | 4,100 | 11,482 | 2,965 | 19,632 | +20.61 | −1.61 |
| Ellis | 29,075 | 3,832 | 10,623 | 3,633 | 20,620 | +18.45 | −2.57 |
| Pottawatomie | 27,186 | 3,583 | 10,798 | 2,689 | 19,319 | +19.26 | −2.20 |
| Franklin | 26,299 | 3,733 | 9,758 | 3,378 | 19,490 | +20.92 | −0.06 |
| Barton | 24,790 | 2,445 | 8,429 | 2,242 | 17,140 | +15.93 | −2.56 |
| Sumner | 22,312 | 2,706 | 8,083 | 2,508 | 15,686 | +17.49 | −1.95 |
| Seward | 21,073 | 2,274 | 4,174 | 2,637 | 11,483 | +31.52 | +16.52 |
| Labette | 19,685 | 2,219 | 5,819 | 2,662 | 13,728 | +18.74 | +1.33 |
| Cherokee | 19,105 | 1,809 | 6,027 | 2,808 | 15,814 | +12.26 | +5.21 |
| Dickinson | 18,637 | 2,093 | 7,160 | 1,708 | 13,932 | +16.97 | −4.38 |
| Jefferson | 18,296 | 3,008 | 7,880 | 2,591 | 14,214 | +19.94 | −4.25 |
| Atchison | 16,172 | 2,038 | 5,168 | 2,278 | 11,191 | +19.08 | +2.61 |
| Osage | 15,693 | 1,993 | 6,062 | 1,835 | 12,176 | +17.81 | −3.97 |
| Neosho | 15,637 | 1,641 | 4,895 | 1,774 | 11,090 | +17.53 | −1.38 |
| Bourbon | 14,319 | 1,319 | 4,578 | 2,156 | 12,797 | +11.96 | +1.46 |
| Jackson | 13,438 | 1,902 | 5,270 | 1,634 | 9,285 | +18.49 | −2.72 |
| Allen | 12,302 | 1,438 | 4,067 | 1,282 | 8,886 | +20.93 | −0.59 |
| Marion | 11,634 | 1,476 | 4,681 | 1,015 | 8,149 | +19.08 | −3.22 |
| Nemaha | 10,054 | 901 | 4,466 | 907 | 7,477 | +8.04 | −4.57 |
| Linn | 9,950 | 846 | 3,620 | 963 | 7,873 | +11.14 | −1.22 |
| Marshall | 9,852 | 1,167 | 3,885 | 1,174 | 7,246 | +13.84 | −6.34 |
| Rice | 9,266 | 928 | 3,215 | 815 | 6,596 | +16.51 | −0.69 |
| Pratt | 9,117 | 1,043 | 3,280 | 760 | 5,721 | +18.51 | −4.68 |
| Brown | 9,104 | 1,044 | 3,355 | 964 | 6,632 | +16.58 | −3.03 |
| Cloud | 8,833 | 833 | 3,147 | 707 | 5,765 | +14.21 | −2.80 |
| Coffey | 8,467 | 914 | 3,359 | 737 | 6,062 | +15.05 | −2.05 |
| Wilson | 8,299 | 660 | 2,764 | 513 | 5,042 | +13.70 | +1.80 |
| Anderson | 8,018 | 772 | 2,845 | 874 | 5,848 | +12.19 | +0.54 |
| Clay | 7,990 | 903 | 3,314 | 631 | 6,085 | +16.88 | −5.93 |
| Thomas | 7,725 | 666 | 2,834 | 522 | 5,456 | +13.93 | −2.61 |
| Doniphan | 7,594 | 588 | 2,558 | 527 | 5,044 | +12.54 | −0.06 |
| Kingman | 7,029 | 822 | 3,095 | 649 | 5,674 | +15.12 | −3.40 |
| Grant | 7,028 | 486 | 1,644 | 465 | 3,806 | +17.34 | −0.10 |
| Wabaunsee | 7,018 | 1,004 | 3,246 | 732 | 5,341 | +17.23 | −5.55 |
| Russell | 6,581 | 630 | 2,535 | 503 | 4,621 | +13.97 | −6.61 |
| Ellsworth | 6,257 | 691 | 2,229 | 589 | 3,842 | +15.67 | −5.38 |
| Pawnee | 5,991 | 624 | 2,047 | 460 | 3,584 | +17.65 | −5.46 |
| Greenwood | 5,826 | 567 | 2,207 | 483 | 4,631 | +15.26 | −5.61 |
| Sherman | 5,763 | 397 | 1,893 | 331 | 3,703 | +12.03 | −2.11 |
| Ottawa | 5,744 | 512 | 2,434 | 351 | 3,912 | +12.06 | −6.28 |
| Gray | 5,652 | 366 | 1,647 | 377 | 3,307 | +10.82 | −1.27 |
| Mitchell | 5,590 | 554 | 2,480 | 415 | 4,213 | +12.49 | −5.27 |
| Washington | 5,533 | 391 | 2,159 | 232 | 3,278 | +11.03 | −3.77 |
| Harper | 5,370 | 445 | 1,847 | 458 | 3,867 | +12.25 | −3.50 |
| Morris | 5,348 | 819 | 2,315 | 564 | 4,046 | +21.44 | −5.05 |
| Norton | 5,288 | 376 | 1,798 | 304 | 3,464 | +12.14 | −4.24 |
| Stevens | 4,984 | 290 | 1,358 | 302 | 3,365 | +12.38 | −0.43 |
| Scott | 4,815 | 340 | 1,649 | 271 | 3,494 | +12.86 | +0.55 |
| Phillips | 4,728 | 327 | 1,971 | 251 | 3,995 | +10.31 | −3.55 |
| Rooks | 4,646 | 396 | 1,931 | 309 | 3,589 | +11.90 | −5.18 |
| Republic | 4,640 | 430 | 1,930 | 351 | 3,505 | +12.27 | −1.75 |
| Barber | 4,083 | 322 | 1,655 | 256 | 2,857 | +10.50 | −1.96 |
| Stafford | 4,005 | 376 | 1,507 | 264 | 2,637 | +14.94 | −3.42 |
| Kearny | 3,888 | 237 | 1,030 | 249 | 2,202 | +11.70 | +1.19 |
| Meade | 3,852 | 298 | 1,356 | 294 | 3,190 | +12.76 | −0.68 |
| Haskell | 3,599 | 252 | 1,010 | 231 | 2,237 | +14.62 | −0.26 |
| Smith | 3,566 | 297 | 1,519 | 272 | 2,849 | +10.01 | −3.74 |
| Chautauqua | 3,321 | 215 | 1,109 | 186 | 2,308 | +11.33 | +3.63 |
| Osborne | 3,285 | 262 | 1,293 | 287 | 2,573 | +9.11 | −4.91 |
| Woodson | 3,118 | 278 | 1,113 | 219 | 2,260 | +15.29 | −0.08 |
| Lincoln | 2,861 | 280 | 1,278 | 213 | 2,115 | +11.84 | −5.59 |
| Rush | 2,845 | 314 | 1,287 | 209 | 2,209 | +14.94 | −3.29 |
| Jewell | 2,830 | 174 | 1,199 | 170 | 2,228 | +6.88 | −6.47 |
| Trego | 2,740 | 274 | 1,347 | 257 | 2,088 | +8.03 | −5.31 |
| Decatur | 2,716 | 200 | 1,089 | 194 | 2,031 | +8.81 | −5.54 |
| Logan | 2,661 | 205 | 1,103 | 132 | 1,919 | +11.71 | −1.01 |
| Edwards | 2,640 | 248 | 1,019 | 221 | 1,840 | +12.33 | −3.01 |
| Gove | 2,631 | 161 | 952 | 159 | 1,897 | +8.53 | −3.41 |
| Ness | 2,617 | 170 | 1,071 | 168 | 1,966 | +7.33 | −0.49 |
| Cheyenne | 2,604 | 197 | 1,065 | 159 | 2,018 | +10.62 | −0.20 |
| Chase | 2,572 | 360 | 1,145 | 263 | 1,876 | +17.42 | −6.06 |
| Hamilton | 2,500 | 144 | 568 | 122 | 1,312 | +16.05 | −1.72 |
| Morton | 2,470 | 141 | 761 | 207 | 2,060 | +8.48 | −1.55 |
| Elk | 2,458 | 199 | 997 | 181 | 1,889 | +10.38 | −3.55 |
| Kiowa | 2,432 | 169 | 881 | 134 | 1,513 | +10.33 | −5.15 |
| Rawlins | 2,431 | 211 | 1,073 | 152 | 1,957 | +11.90 | −5.48 |
| Sheridan | 2,427 | 133 | 1,061 | 134 | 1,833 | +5.22 | −2.67 |
| Graham | 2,371 | 234 | 1,012 | 176 | 1,819 | +13.45 | −2.77 |
| Wichita | 2,031 | 127 | 692 | 120 | 1,238 | +8.66 | −0.74 |
| Stanton | 1,986 | 121 | 524 | 120 | 1,000 | +11.09 | +0.27 |
| Clark | 1,900 | 163 | 747 | 160 | 1,468 | +10.92 | −2.88 |
| Comanche | 1,673 | 142 | 630 | 105 | 1,130 | +13.25 | −1.80 |
| Hodgeman | 1,619 | 150 | 727 | 121 | 1,273 | +11.13 | −0.29 |
| Lane | 1,508 | 125 | 649 | 85 | 1,122 | +11.68 | −4.50 |
| Wallace | 1,441 | 69 | 592 | 51 | 1,168 | +7.29 | +0.54 |
| Greeley | 1,182 | 100 | 440 | 43 | 847 | +17.65 | −2.58 |

## Expected-Loss Residual and Backward-Solved Offset Votes (NE/IA/SD method)

> **Separate layer, added Nov 19, 2026 at Morissa Benson's request.** This section applies the reverse-factoring step used on the Nebraska, Iowa and South Dakota wikis. It is a separate layer on top of the locked Kansas formula. **Everything above this section is unchanged**, including G, ΔG, the Kansas-only forward fit and the 105-county table. The earlier note "Not computed here" describes that locked layer; this section adds the reverse step beside it. \*2026 figures are UNOFFICIAL (SOS election night, last updated 11/08/2026 9:15 PM; certification Dec 1, 2026).

### The formulas, exactly as the other states define them

- **Nebraska** (`nebraska-elections/statewide/scripts/analyze.py`): `regdrop = RD_2022 − RD_2026`; `resid = dG − regdrop` ("= change in D share of ballots"); `unexpl_votes = resid / 100 × ballots_2026`.
- **Iowa** (`iowa-wiki/repo/scripts/resolve.py`): `reg_share_loss = R22 − R26`; `residual = dG − reg_share_loss`; `residual_votes = D26 − S22 / 100 × ballots26`. The statewide offset need is "switched votes = s × N; added votes = s × N ÷ (1 − p + s)", where s is the registration-share decline (plus any cushion), N is 2026 ballots and p is the 2026 Democratic share.
- **South Dakota** (`south-dakota-elections/github_wiki_build_sd.py`): "Residual = ΔG − registration-share drop, where registration-share drop = Dem reg share 2022 − Dem reg share 2026"; "Implied extra (offset) votes = residual × 2026 ballots cast ÷ 100".

All three are the same arithmetic. Applied to Kansas:

- **Expected loss** (points) = Dem registration share 2022 − Dem registration share 2026
- **Residual** (points) = ΔG − expected loss = Dem share of governor votes 2026 − Dem share of governor votes 2022
- **Backward-solved offset votes** = residual ÷ 100 × 2026 total governor votes = 2026 Dem votes − (2022 Dem share × 2026 total governor votes)

### Where Kansas has to differ

1. **Denominator.** Nebraska's script, Iowa and South Dakota divide by ballots cast. Kansas uses **total governor votes** in both years, as locked. The 2022 ballots-cast file is broken in six counties, and 2026 county ballots cast are not posted. (The live Nebraska wiki also uses the governor-race total.) N in every formula here is the 2026 total governor votes, 1,094,842\* statewide.
2. **Candidate field.** 2022 had four governor candidates and 2026 had two. Because the residual equals the change in Democratic share of all governor votes, it includes wherever the 31,558 Pyle and Cordell votes of 2022 went in 2026.
3. **Registration snapshot.** 2026 registration is the Oct 1, 2026 SOS report; the Nov 2026 report is not posted.
4. **Non-loss counties.** South Dakota and Iowa run the residual step only for counties that lost registered Democrats. Kansas has 12 non-loss counties (Johnson, Sedgwick, Riley, Butler, Saline, Ford, McPherson, Pottawatomie, Seward, Clay, Stevens, Greeley). They are marked † below and shown for completeness, and statewide totals are given with and without them.
5. **Sign.** In Kansas the residual is negative in 88 of 105 counties: their Democratic share of governor votes fell. Their backward-solved figure is negative (fewer Democratic votes than the 2022 share would give on 2026 totals). Negative values are reported as computed, not set to zero.

### Kansas-only constants for this layer

Computed from Kansas data only; no other state's constant is used.

- **Statewide pooled:** expected loss +0.76 points (registration share 26.49% → 25.73%), ΔG +1.57\*, residual +0.81\*.
- **County residual:** median −2.93\*, mean −2.85\*, SD 3.86. Positive in 17 counties, negative in 88.
- **Registration constant** (South Dakota's check, fitted on Kansas): ΔG = −1.09 − 0.31 × expected loss across 105 counties (slope SE 0.41, R² 0.005). In Kansas the registration-share decline explains almost none of the county-to-county spread in ΔG; South Dakota's own fit had a slope near 1.

### Statewide backward solve

| Measure | Votes\* |
|---|---|
| Statewide, pooled: residual +0.81 pts × 1,094,842 2026 governor votes ÷ 100 | +8,868 |
| Sum of the 105 county figures (net) | +2,628 |
| … the 93 counties that lost registered Democrats | −7,746 |
| … the 12 non-loss counties † | +10,374 |
| Raw rise in Democratic governor votes | +51,394 = 8,868 share gain + 42,526 from more governor votes at the 2022 share |
| Offset need for the 0.76-point registration-share decline: switched / added votes | 8,326 / 16,516 |
| Same, with a 1-point cushion | 19,274 / 37,491 |
| Same, with a 2-point cushion | 30,223 / 57,665 |
| Comparison, Nebraska wiki "gap in votes" (2026 Dem votes − 2022 Dem votes × registration ratio), county sum | +52,875 |
| Comparison, Nebraska wiki "residual votes" (governor votes × ΔG ÷ 100), county sum | +9,634 |

The pooled figure and the county sum differ because pooling also counts where the votes were cast: counties above the 2022 statewide Democratic share cast 59.53% of governor votes in 2022 and 61.95%\* in 2026, while most smaller, more Republican counties lost Democratic share. The offset need uses Iowa's formula with s = the statewide registration-share decline and p = the 2026 Democratic share (50.35%\*).

### Worked example: Wyandotte

Registration share 48.28% → 45.16%: expected loss 3.12 points. ΔG +8.18\*. Residual +8.18 − 3.12 = **+5.07\*** (Democratic share of governor votes 67.83% → 72.90%\*; computed from unrounded shares). Backward-solved offset votes +5.07 × 42,904 ÷ 100 = **+2,173\***, the same as 31,277 − 67.83% × 42,904.

### Top and bottom counties

Five highest residuals (population order):

| County | Population | Dem reg share 2022 → 2026 | Expected loss (pts) | ΔG\* | Residual\* (pts) | Total gov votes 2026\* | Backward-solved offset votes\* |
|---|---|---|---|---|---|---|---|
| Wyandotte | 170,597 | 48.28% → 45.16% | +3.12 | +8.18 | +5.07 | 42,904 | +2,173 |
| Finney | 37,505 | 22.08% → 22.14% | −0.06 | +8.82 | +8.88 | 9,191 | +816 |
| Ford † | 33,993 | 24.11% → 23.84% | +0.27 | +10.09 | +9.82 | 7,183 | +705 |
| Montgomery | 30,177 | 18.97% → 17.44% | +1.52 | +5.90 | +4.38 | 9,016 | +395 |
| Seward † | 21,073 | 22.50% → 22.96% | −0.46 | +16.52 | +16.98 | 4,174 | +709 |

Five lowest residuals (population order):

| County | Population | Dem reg share 2022 → 2026 | Expected loss (pts) | ΔG\* | Residual\* (pts) | Total gov votes 2026\* | Backward-solved offset votes\* |
|---|---|---|---|---|---|---|---|
| Marshall | 9,852 | 18.89% → 16.20% | +2.69 | −6.34 | −9.02 | 3,885 | −351 |
| Russell | 6,581 | 12.03% → 10.89% | +1.14 | −6.61 | −7.76 | 2,535 | −197 |
| Pawnee | 5,991 | 15.27% → 12.83% | +2.43 | −5.46 | −7.89 | 2,047 | −162 |
| Ottawa | 5,744 | 10.76% → 8.97% | +1.79 | −6.28 | −8.07 | 2,434 | −196 |
| Mitchell | 5,590 | 12.48% → 9.85% | +2.63 | −5.27 | −7.89 | 2,480 | −196 |

By backward-solved votes, the largest positive figures are Johnson † +6,907\*, Sedgwick † +4,086\*, Wyandotte +2,173\*, Finney +816\*, Seward † +709\*. The largest negative figures are Shawnee −1,776\*, Saline † −819\*, Reno −536\*, Jefferson −486\*, Ellis −445\*. Large counties dominate the vote figures because the residual is multiplied by each county's vote total.

![Residual after the expected loss, by population](https://raw.githubusercontent.com/mbenson8989/Kansas-Election-Analysis/main/KS_Expected_Loss_Residual_Bars_by_Population.png)

*Residual (ΔG minus expected loss) for all 105 counties, largest to smallest population. Orange: ceiling counties. Blue: floor counties. Hatched: non-loss counties.*

> **Hypothesis label.** Turning the residual into "backward-solved offset votes" and calling them injected, switched or offset votes is Morissa Benson's hypothesis, which the arithmetic cannot test. The same number reflects candidate choice, the smaller 2026 field, crossover voting, turnout changes and any other cause. Candidate votes are not turnout, and registered Democrats are not the only people who vote for Democrats.

### All 105 counties, expected-loss layer

Largest to smallest population. † = non-loss county (registered Democrats did not fall). "Gap in votes" is the Nebraska wiki's comparison line: 2026 Dem votes − 2022 Dem votes × (Dem reg 2026 ÷ Dem reg 2022).

**Part A: registration and the expected loss.** Same 105 counties, same order.

| County | Population | Dem reg 2022 → 2026 | Dem reg share 2022 → 2026 | Expected loss (pts) |
|---|---|---|---|---|
| Johnson † | 636,906 | 151,045 → 159,036 | 32.59% → 33.48% | −0.89 |
| Sedgwick † | 538,433 | 87,841 → 90,047 | 26.32% → 25.74% | +0.58 |
| Shawnee | 178,607 | 36,863 → 35,880 | 31.42% → 30.50% | +0.92 |
| Wyandotte | 170,597 | 44,524 → 42,849 | 48.28% → 45.16% | +3.12 |
| Douglas | 120,920 | 37,265 → 36,810 | 45.34% → 45.45% | −0.12 |
| Leavenworth | 84,590 | 13,744 → 13,182 | 25.33% → 22.50% | +2.83 |
| Riley † | 72,598 | 11,014 → 11,370 | 28.24% → 27.98% | +0.25 |
| Butler † | 69,484 | 7,874 → 7,998 | 16.93% → 15.79% | +1.14 |
| Reno | 61,539 | 8,633 → 7,706 | 20.67% → 18.40% | +2.27 |
| Saline † | 53,377 | 7,240 → 7,277 | 19.73% → 19.26% | +0.47 |
| Crawford | 39,008 | 7,445 → 6,967 | 27.99% → 24.82% | +3.17 |
| Finney | 37,505 | 4,720 → 4,647 | 22.08% → 22.14% | −0.06 |
| Geary | 36,338 | 4,392 → 4,314 | 24.06% → 22.47% | +1.59 |
| Miami | 36,240 | 4,795 → 4,593 | 18.52% → 17.37% | +1.15 |
| Cowley | 34,382 | 4,386 → 3,938 | 21.26% → 19.07% | +2.20 |
| Ford † | 33,993 | 3,813 → 4,096 | 24.11% → 23.84% | +0.27 |
| Harvey | 33,580 | 5,854 → 5,569 | 24.77% → 23.96% | +0.81 |
| Lyon | 32,266 | 5,331 → 5,057 | 25.32% → 24.33% | +0.98 |
| Montgomery | 30,177 | 3,881 → 3,733 | 18.97% → 17.44% | +1.52 |
| McPherson † | 30,064 | 2,923 → 2,965 | 15.44% → 15.10% | +0.33 |
| Ellis | 29,075 | 3,755 → 3,633 | 19.23% → 17.62% | +1.61 |
| Pottawatomie † | 27,186 | 2,648 → 2,689 | 14.61% → 13.92% | +0.69 |
| Franklin | 26,299 | 3,758 → 3,378 | 19.11% → 17.33% | +1.78 |
| Barton | 24,790 | 2,309 → 2,242 | 14.18% → 13.08% | +1.10 |
| Sumner | 22,312 | 3,014 → 2,508 | 17.64% → 15.99% | +1.65 |
| Seward † | 21,073 | 2,457 → 2,637 | 22.50% → 22.96% | −0.46 |
| Labette | 19,685 | 2,807 → 2,662 | 21.17% → 19.39% | +1.78 |
| Cherokee | 19,105 | 3,145 → 2,808 | 21.44% → 17.76% | +3.69 |
| Dickinson | 18,637 | 1,854 → 1,708 | 13.42% → 12.26% | +1.16 |
| Jefferson | 18,296 | 2,669 → 2,591 | 20.15% → 18.23% | +1.92 |
| Atchison | 16,172 | 2,662 → 2,278 | 23.40% → 20.36% | +3.04 |
| Osage | 15,693 | 2,066 → 1,835 | 17.19% → 15.07% | +2.12 |
| Neosho | 15,637 | 1,993 → 1,774 | 17.40% → 16.00% | +1.41 |
| Bourbon | 14,319 | 2,431 → 2,156 | 19.95% → 16.85% | +3.10 |
| Jackson | 13,438 | 1,800 → 1,634 | 19.68% → 17.60% | +2.08 |
| Allen | 12,302 | 1,470 → 1,282 | 16.64% → 14.43% | +2.21 |
| Marion | 11,634 | 1,062 → 1,015 | 13.20% → 12.46% | +0.75 |
| Nemaha | 10,054 | 1,113 → 907 | 15.07% → 12.13% | +2.94 |
| Linn | 9,950 | 1,019 → 963 | 13.94% → 12.23% | +1.70 |
| Marshall | 9,852 | 1,330 → 1,174 | 18.89% → 16.20% | +2.69 |
| Rice | 9,266 | 929 → 815 | 14.45% → 12.36% | +2.10 |
| Pratt | 9,117 | 780 → 760 | 14.15% → 13.28% | +0.86 |
| Brown | 9,104 | 1,005 → 964 | 15.43% → 14.54% | +0.90 |
| Cloud | 8,833 | 862 → 707 | 14.63% → 12.26% | +2.37 |
| Coffey | 8,467 | 823 → 737 | 13.36% → 12.16% | +1.20 |
| Wilson | 8,299 | 601 → 513 | 11.47% → 10.17% | +1.29 |
| Anderson | 8,018 | 945 → 874 | 17.07% → 14.95% | +2.12 |
| Clay † | 7,990 | 612 → 631 | 10.66% → 10.37% | +0.29 |
| Thomas | 7,725 | 558 → 522 | 10.53% → 9.57% | +0.96 |
| Doniphan | 7,594 | 582 → 527 | 11.91% → 10.45% | +1.46 |
| Kingman | 7,029 | 691 → 649 | 12.81% → 11.44% | +1.37 |
| Grant | 7,028 | 484 → 465 | 12.87% → 12.22% | +0.65 |
| Wabaunsee | 7,018 | 783 → 732 | 14.72% → 13.71% | +1.01 |
| Russell | 6,581 | 552 → 503 | 12.03% → 10.89% | +1.14 |
| Ellsworth | 6,257 | 711 → 589 | 17.64% → 15.33% | +2.31 |
| Pawnee | 5,991 | 578 → 460 | 15.27% → 12.83% | +2.43 |
| Greenwood | 5,826 | 563 → 483 | 11.59% → 10.43% | +1.16 |
| Sherman | 5,763 | 354 → 331 | 9.45% → 8.94% | +0.51 |
| Ottawa | 5,744 | 472 → 351 | 10.76% → 8.97% | +1.79 |
| Gray | 5,652 | 421 → 377 | 12.82% → 11.40% | +1.42 |
| Mitchell | 5,590 | 519 → 415 | 12.48% → 9.85% | +2.63 |
| Washington | 5,533 | 280 → 232 | 7.84% → 7.08% | +0.76 |
| Harper | 5,370 | 485 → 458 | 13.41% → 11.84% | +1.56 |
| Morris | 5,348 | 607 → 564 | 15.49% → 13.94% | +1.55 |
| Norton | 5,288 | 328 → 304 | 9.91% → 8.78% | +1.14 |
| Stevens † | 4,984 | 284 → 302 | 8.75% → 8.97% | −0.23 |
| Scott | 4,815 | 277 → 271 | 8.06% → 7.76% | +0.30 |
| Phillips | 4,728 | 291 → 251 | 7.40% → 6.28% | +1.12 |
| Rooks | 4,646 | 315 → 309 | 8.63% → 8.61% | +0.02 |
| Republic | 4,640 | 386 → 351 | 11.06% → 10.01% | +1.05 |
| Barber | 4,083 | 310 → 256 | 10.64% → 8.96% | +1.68 |
| Stafford | 4,005 | 277 → 264 | 10.79% → 10.01% | +0.78 |
| Kearny | 3,888 | 279 → 249 | 12.47% → 11.31% | +1.16 |
| Meade | 3,852 | 341 → 294 | 10.11% → 9.22% | +0.89 |
| Haskell | 3,599 | 240 → 231 | 10.27% → 10.33% | −0.06 |
| Smith | 3,566 | 296 → 272 | 10.75% → 9.55% | +1.20 |
| Chautauqua | 3,321 | 230 → 186 | 9.23% → 8.06% | +1.17 |
| Osborne | 3,285 | 354 → 287 | 13.34% → 11.15% | +2.18 |
| Woodson | 3,118 | 260 → 219 | 11.97% → 9.69% | +2.28 |
| Lincoln | 2,861 | 237 → 213 | 11.15% → 10.07% | +1.08 |
| Rush | 2,845 | 248 → 209 | 11.14% → 9.46% | +1.68 |
| Jewell | 2,830 | 191 → 170 | 8.83% → 7.63% | +1.20 |
| Trego | 2,740 | 288 → 257 | 13.73% → 12.31% | +1.43 |
| Decatur | 2,716 | 227 → 194 | 10.65% → 9.55% | +1.10 |
| Logan | 2,661 | 164 → 132 | 8.73% → 6.88% | +1.85 |
| Edwards | 2,640 | 292 → 221 | 15.13% → 12.01% | +3.12 |
| Gove | 2,631 | 178 → 159 | 9.42% → 8.38% | +1.04 |
| Ness | 2,617 | 196 → 168 | 10.16% → 8.55% | +1.62 |
| Cheyenne | 2,604 | 187 → 159 | 9.51% → 7.88% | +1.63 |
| Chase | 2,572 | 294 → 263 | 15.59% → 14.02% | +1.57 |
| Hamilton | 2,500 | 153 → 122 | 11.15% → 9.30% | +1.85 |
| Morton | 2,470 | 213 → 207 | 10.64% → 10.05% | +0.59 |
| Elk | 2,458 | 226 → 181 | 12.38% → 9.58% | +2.79 |
| Kiowa | 2,432 | 137 → 134 | 9.31% → 8.86% | +0.46 |
| Rawlins | 2,431 | 193 → 152 | 9.45% → 7.77% | +1.68 |
| Sheridan | 2,427 | 181 → 134 | 9.82% → 7.31% | +2.51 |
| Graham | 2,371 | 194 → 176 | 10.89% → 9.68% | +1.22 |
| Wichita | 2,031 | 136 → 120 | 9.98% → 9.69% | +0.28 |
| Stanton | 1,986 | 143 → 120 | 13.17% → 12.00% | +1.17 |
| Clark | 1,900 | 185 → 160 | 12.02% → 10.90% | +1.12 |
| Comanche | 1,673 | 116 → 105 | 10.22% → 9.29% | +0.93 |
| Hodgeman | 1,619 | 142 → 121 | 11.01% → 9.51% | +1.50 |
| Lane | 1,508 | 89 → 85 | 7.90% → 7.58% | +0.32 |
| Wallace | 1,441 | 55 → 51 | 4.86% → 4.37% | +0.50 |
| Greeley † | 1,182 | 42 → 43 | 4.94% → 5.08% | −0.14 |

**Part B: residual and backward-solved votes.** Residual = ΔG − expected loss (Part A). Same 105 counties, same order.

| County | Population | ΔG\* | Residual\* (pts) | Total gov votes 2026\* | Backward-solved offset votes\* | Gap in votes\* (NE comparison) |
|---|---|---|---|---|---|---|
| Johnson † | 636,906 | +1.44 | +2.34 | 295,428 | +6,907 | +18,026 |
| Sedgwick † | 538,433 | +2.83 | +2.25 | 181,679 | +4,086 | +15,392 |
| Shawnee | 178,607 | −1.63 | −2.55 | 69,600 | −1,776 | +1,470 |
| Wyandotte | 170,597 | +8.18 | +5.07 | 42,904 | +2,173 | +8,399 |
| Douglas | 120,920 | +0.44 | +0.56 | 50,732 | +283 | +3,240 |
| Leavenworth | 84,590 | +3.13 | +0.30 | 28,286 | +84 | +1,240 |
| Riley † | 72,598 | −0.66 | −0.92 | 19,946 | −183 | +510 |
| Butler † | 69,484 | +0.08 | −1.06 | 25,933 | −276 | +411 |
| Reno | 61,539 | −0.21 | −2.48 | 21,644 | −536 | +778 |
| Saline † | 53,377 | −3.72 | −4.19 | 19,520 | −819 | −49 |
| Crawford | 39,008 | +3.30 | +0.13 | 12,188 | +16 | +527 |
| Finney | 37,505 | +8.82 | +8.88 | 9,191 | +816 | +1,674 |
| Geary | 36,338 | +0.69 | −0.90 | 6,716 | −60 | +321 |
| Miami | 36,240 | +1.84 | +0.69 | 14,042 | +97 | +515 |
| Cowley | 34,382 | −0.79 | −2.98 | 10,453 | −312 | +42 |
| Ford † | 33,993 | +10.09 | +9.82 | 7,183 | +705 | +997 |
| Harvey | 33,580 | −1.05 | −1.86 | 13,653 | −254 | +402 |
| Lyon | 32,266 | −0.86 | −1.85 | 11,216 | −207 | +648 |
| Montgomery | 30,177 | +5.90 | +4.38 | 9,016 | +395 | +330 |
| McPherson † | 30,064 | −1.61 | −1.94 | 11,482 | −223 | −118 |
| Ellis | 29,075 | −2.57 | −4.19 | 10,623 | −445 | −278 |
| Pottawatomie † | 27,186 | −2.20 | −2.89 | 10,798 | −312 | −265 |
| Franklin | 26,299 | −0.06 | −1.84 | 9,758 | −179 | +297 |
| Barton | 24,790 | −2.56 | −3.67 | 8,429 | −309 | −123 |
| Sumner | 22,312 | −1.95 | −3.61 | 8,083 | −292 | +271 |
| Seward † | 21,073 | +16.52 | +16.98 | 4,174 | +709 | +1,089 |
| Labette | 19,685 | +1.33 | −0.45 | 5,819 | −26 | +50 |
| Cherokee | 19,105 | +5.21 | +1.52 | 6,027 | +92 | +172 |
| Dickinson | 18,637 | −4.38 | −5.54 | 7,160 | −396 | −131 |
| Jefferson | 18,296 | −4.25 | −6.17 | 7,880 | −486 | −273 |
| Atchison | 16,172 | +2.61 | −0.44 | 5,168 | −23 | +168 |
| Osage | 15,693 | −3.97 | −6.09 | 6,062 | −369 | −182 |
| Neosho | 15,637 | −1.38 | −2.79 | 4,895 | −136 | −9 |
| Bourbon | 14,319 | +1.46 | −1.65 | 4,578 | −75 | +12 |
| Jackson | 13,438 | −2.72 | −4.80 | 5,270 | −253 | +13 |
| Allen | 12,302 | −0.59 | −2.80 | 4,067 | −114 | +61 |
| Marion | 11,634 | −3.22 | −3.96 | 4,681 | −185 | −157 |
| Nemaha | 10,054 | −4.57 | −7.51 | 4,466 | −335 | −139 |
| Linn | 9,950 | −1.22 | −2.93 | 3,620 | −106 | −79 |
| Marshall | 9,852 | −6.34 | −9.02 | 3,885 | −351 | −177 |
| Rice | 9,266 | −0.69 | −2.79 | 3,215 | −90 | +64 |
| Pratt | 9,117 | −4.68 | −5.54 | 3,280 | −182 | −95 |
| Brown | 9,104 | −3.03 | −3.93 | 3,355 | −132 | −88 |
| Cloud | 8,833 | −2.80 | −5.17 | 3,147 | −163 | +1 |
| Coffey | 8,467 | −2.05 | −3.26 | 3,359 | −109 | −25 |
| Wilson | 8,299 | +1.80 | +0.50 | 2,764 | +14 | +4 |
| Anderson | 8,018 | +0.54 | −1.58 | 2,845 | −45 | 0 |
| Clay † | 7,990 | −5.93 | −6.23 | 3,314 | −206 | −236 |
| Thomas | 7,725 | −2.61 | −3.58 | 2,834 | −101 | −66 |
| Doniphan | 7,594 | −0.06 | −1.52 | 2,558 | −39 | +1 |
| Kingman | 7,029 | −3.40 | −4.76 | 3,095 | −147 | −90 |
| Grant | 7,028 | −0.10 | −0.75 | 1,644 | −12 | +16 |
| Wabaunsee | 7,018 | −5.55 | −6.56 | 3,246 | −213 | −171 |
| Russell | 6,581 | −6.61 | −7.76 | 2,535 | −197 | −177 |
| Ellsworth | 6,257 | −5.38 | −7.69 | 2,229 | −172 | −26 |
| Pawnee | 5,991 | −5.46 | −7.89 | 2,047 | −162 | −34 |
| Greenwood | 5,826 | −5.61 | −6.77 | 2,207 | −149 | −79 |
| Sherman | 5,763 | −2.11 | −2.61 | 1,893 | −49 | −56 |
| Ottawa | 5,744 | −6.28 | −8.07 | 2,434 | −196 | −5 |
| Gray | 5,652 | −1.27 | −2.69 | 1,647 | −44 | −17 |
| Mitchell | 5,590 | −5.27 | −7.89 | 2,480 | −196 | −20 |
| Washington | 5,533 | −3.77 | −4.53 | 2,159 | −98 | −32 |
| Harper | 5,370 | −3.50 | −5.06 | 1,847 | −94 | −100 |
| Morris | 5,348 | −5.05 | −6.60 | 2,315 | −153 | −56 |
| Norton | 5,288 | −4.24 | −5.38 | 1,798 | −97 | −62 |
| Stevens † | 4,984 | −0.43 | −0.20 | 1,358 | −3 | −31 |
| Scott | 4,815 | +0.55 | +0.25 | 1,649 | +4 | +1 |
| Phillips | 4,728 | −3.55 | −4.67 | 1,971 | −92 | −74 |
| Rooks | 4,646 | −5.18 | −5.21 | 1,931 | −101 | −135 |
| Republic | 4,640 | −1.75 | −2.80 | 1,930 | −54 | −19 |
| Barber | 4,083 | −1.96 | −3.64 | 1,655 | −60 | −11 |
| Stafford | 4,005 | −3.42 | −4.20 | 1,507 | −63 | −61 |
| Kearny | 3,888 | +1.19 | +0.02 | 1,030 | 0 | +41 |
| Meade | 3,852 | −0.68 | −1.58 | 1,356 | −21 | +32 |
| Haskell | 3,599 | −0.26 | −0.20 | 1,010 | −2 | +11 |
| Smith | 3,566 | −3.74 | −4.95 | 1,519 | −75 | −73 |
| Chautauqua | 3,321 | +3.63 | +2.47 | 1,109 | +27 | +53 |
| Osborne | 3,285 | −4.91 | −7.10 | 1,293 | −92 | −57 |
| Woodson | 3,118 | −0.08 | −2.36 | 1,113 | −26 | +5 |
| Lincoln | 2,861 | −5.59 | −6.66 | 1,278 | −85 | −29 |
| Rush | 2,845 | −3.29 | −4.97 | 1,287 | −64 | −15 |
| Jewell | 2,830 | −6.47 | −7.67 | 1,199 | −92 | −65 |
| Trego | 2,740 | −5.31 | −6.74 | 1,347 | −91 | −31 |
| Decatur | 2,716 | −5.54 | −6.63 | 1,089 | −72 | −42 |
| Logan | 2,661 | −1.01 | −2.86 | 1,103 | −32 | +14 |
| Edwards | 2,640 | −3.01 | −6.13 | 1,019 | −62 | −4 |
| Gove | 2,631 | −3.41 | −4.45 | 952 | −42 | −61 |
| Ness | 2,617 | −0.49 | −2.10 | 1,071 | −23 | −8 |
| Cheyenne | 2,604 | −0.20 | −1.84 | 1,065 | −20 | +21 |
| Chase | 2,572 | −6.06 | −7.63 | 1,145 | −87 | −54 |
| Hamilton | 2,500 | −1.72 | −3.57 | 568 | −20 | +4 |
| Morton | 2,470 | −1.55 | −2.14 | 761 | −16 | −21 |
| Elk | 2,458 | −3.55 | −6.34 | 997 | −63 | −28 |
| Kiowa | 2,432 | −5.15 | −5.61 | 881 | −49 | −60 |
| Rawlins | 2,431 | −5.48 | −7.16 | 1,073 | −77 | −32 |
| Sheridan | 2,427 | −2.67 | −5.18 | 1,061 | −55 | −13 |
| Graham | 2,371 | −2.77 | −3.98 | 1,012 | −40 | −20 |
| Wichita | 2,031 | −0.74 | −1.03 | 692 | −7 | +5 |
| Stanton | 1,986 | +0.27 | −0.89 | 524 | −5 | +17 |
| Clark | 1,900 | −2.88 | −4.00 | 747 | −30 | −27 |
| Comanche | 1,673 | −1.80 | −2.73 | 630 | −17 | −28 |
| Hodgeman | 1,619 | −0.29 | −1.80 | 727 | −13 | −4 |
| Lane | 1,508 | −4.50 | −4.82 | 649 | −31 | −32 |
| Wallace | 1,441 | +0.54 | +0.05 | 592 | 0 | −3 |
| Greeley † | 1,182 | −2.58 | −2.44 | 440 | −11 | −17 |

**Verification of this layer:** two independent passes (pandas, and openpyxl/csv with exact fractions plus the re-downloaded SOS county pages), each re-reading the raw SOS files, compared 962 figures with 0 mismatches. Data: [KS_Expected_Loss_Residual_Offset_Votes_by_County.csv](https://github.com/mbenson8989/Kansas-Election-Analysis/blob/main/KS_Expected_Loss_Residual_Offset_Votes_by_County.csv).

---
**Related:** [Home](Home) · [Locked Kansas Formula](Locked-Kansas-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
