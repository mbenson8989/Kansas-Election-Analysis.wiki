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

| County | Population | Dem gov votes 2022 | Total gov votes 2022 | Dem reg 2022 | Total reg 2022 | G 2022 | Dem gov votes 2026\* | Total gov votes 2026\* | Dem reg 2026 | Total reg 2026 | G 2026\* | ΔG\* |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Johnson | 636,906 | 155,104 | 262,697 | 151,045 | 463,528 | +26.46 | 181,336 | 295,428 | 159,036 | 475,032 | +27.90 | +1.44 |
| Sedgwick | 538,433 | 77,727 | 155,206 | 87,841 | 333,718 | +23.76 | 95,071 | 181,679 | 90,047 | 349,829 | +26.59 | +2.83 |
| Shawnee | 178,607 | 39,312 | 65,914 | 36,863 | 117,336 | +28.22 | 39,734 | 69,600 | 35,880 | 117,658 | +26.59 | −1.63 |
| Wyandotte | 170,597 | 23,772 | 35,044 | 44,524 | 92,225 | +19.56 | 31,277 | 42,904 | 42,849 | 94,886 | +27.74 | +8.18 |
| Douglas | 120,920 | 35,796 | 47,396 | 37,265 | 82,198 | +30.19 | 38,599 | 50,732 | 36,810 | 80,985 | +30.63 | +0.44 |
| Leavenworth | 84,590 | 12,480 | 26,893 | 13,744 | 54,257 | +21.07 | 13,210 | 28,286 | 13,182 | 58,584 | +24.20 | +3.13 |
| Riley | 72,598 | 10,849 | 18,195 | 11,014 | 39,003 | +31.39 | 11,710 | 19,946 | 11,370 | 40,629 | +30.72 | −0.66 |
| Butler | 69,484 | 9,042 | 23,756 | 7,874 | 46,499 | +21.13 | 9,595 | 25,933 | 7,998 | 50,639 | +21.21 | +0.08 |
| Reno | 61,539 | 8,813 | 20,776 | 8,633 | 41,774 | +21.75 | 8,645 | 21,644 | 7,706 | 41,881 | +21.54 | −0.21 |
| Saline | 53,377 | 8,036 | 17,731 | 7,240 | 36,696 | +25.59 | 8,028 | 19,520 | 7,277 | 37,791 | +21.87 | −3.72 |
| Crawford | 39,008 | 5,432 | 11,834 | 7,445 | 26,600 | +17.91 | 5,610 | 12,188 | 6,967 | 28,071 | +21.21 | +3.30 |
| Finney | 37,505 | 2,924 | 7,191 | 4,720 | 21,380 | +18.59 | 4,553 | 9,191 | 4,647 | 20,992 | +27.40 | +8.82 |
| Geary | 36,338 | 3,094 | 6,075 | 4,392 | 18,253 | +26.87 | 3,360 | 6,716 | 4,314 | 19,198 | +27.56 | +0.69 |
| Miami | 36,240 | 5,050 | 13,494 | 4,795 | 25,888 | +18.90 | 5,352 | 14,042 | 4,593 | 26,437 | +20.74 | +1.84 |
| Cowley | 34,382 | 4,327 | 10,671 | 4,386 | 20,629 | +19.29 | 3,927 | 10,453 | 3,938 | 20,655 | +18.50 | −0.79 |
| Ford | 33,993 | 2,348 | 5,994 | 3,813 | 15,812 | +15.06 | 3,519 | 7,183 | 4,096 | 17,181 | +25.15 | +10.09 |
| Harvey | 33,580 | 6,206 | 12,917 | 5,854 | 23,637 | +23.28 | 6,306 | 13,653 | 5,569 | 23,244 | +22.23 | −1.05 |
| Lyon | 32,266 | 5,380 | 10,128 | 5,331 | 21,057 | +27.80 | 5,751 | 11,216 | 5,057 | 20,783 | +26.94 | −0.86 |
| Montgomery | 30,177 | 2,746 | 9,611 | 3,881 | 20,461 | +9.60 | 2,971 | 9,016 | 3,733 | 21,400 | +15.51 | +5.90 |
| McPherson | 30,064 | 4,158 | 11,044 | 2,923 | 18,937 | +22.21 | 4,100 | 11,482 | 2,965 | 19,632 | +20.61 | −1.61 |
| Ellis | 29,075 | 4,248 | 10,552 | 3,755 | 19,526 | +21.03 | 3,832 | 10,623 | 3,633 | 20,620 | +18.45 | −2.57 |
| Pottawatomie | 27,186 | 3,789 | 10,503 | 2,648 | 18,122 | +21.46 | 3,583 | 10,798 | 2,689 | 19,319 | +19.26 | −2.20 |
| Franklin | 26,299 | 3,823 | 9,535 | 3,758 | 19,660 | +20.98 | 3,733 | 9,758 | 3,378 | 19,490 | +20.92 | −0.06 |
| Barton | 24,790 | 2,645 | 8,095 | 2,309 | 16,279 | +18.49 | 2,445 | 8,429 | 2,242 | 17,140 | +15.93 | −2.56 |
| Sumner | 22,312 | 2,926 | 7,890 | 3,014 | 17,084 | +19.44 | 2,706 | 8,083 | 2,508 | 15,686 | +17.49 | −1.95 |
| Seward | 21,073 | 1,104 | 2,944 | 2,457 | 10,919 | +15.00 | 2,274 | 4,174 | 2,637 | 11,483 | +31.52 | +16.52 |
| Labette | 19,685 | 2,287 | 5,927 | 2,807 | 13,259 | +17.42 | 2,219 | 5,819 | 2,662 | 13,728 | +18.74 | +1.33 |
| Cherokee | 19,105 | 1,833 | 6,433 | 3,145 | 14,666 | +7.05 | 1,809 | 6,027 | 2,808 | 15,814 | +12.26 | +5.21 |
| Dickinson | 18,637 | 2,414 | 6,943 | 1,854 | 13,820 | +21.35 | 2,093 | 7,160 | 1,708 | 13,932 | +16.97 | −4.38 |
| Jefferson | 18,296 | 3,380 | 7,622 | 2,669 | 13,244 | +24.19 | 3,008 | 7,880 | 2,591 | 14,214 | +19.94 | −4.25 |
| Atchison | 16,172 | 2,185 | 5,480 | 2,662 | 11,376 | +16.47 | 2,038 | 5,168 | 2,278 | 11,191 | +19.08 | +2.61 |
| Osage | 15,693 | 2,449 | 6,285 | 2,066 | 12,020 | +21.78 | 1,993 | 6,062 | 1,835 | 12,176 | +17.81 | −3.97 |
| Neosho | 15,637 | 1,854 | 5,106 | 1,993 | 11,451 | +18.91 | 1,641 | 4,895 | 1,774 | 11,090 | +17.53 | −1.38 |
| Bourbon | 14,319 | 1,474 | 4,839 | 2,431 | 12,184 | +10.51 | 1,319 | 4,578 | 2,156 | 12,797 | +11.96 | +1.46 |
| Jackson | 13,438 | 2,081 | 5,089 | 1,800 | 9,146 | +21.21 | 1,902 | 5,270 | 1,634 | 9,285 | +18.49 | −2.72 |
| Allen | 12,302 | 1,579 | 4,138 | 1,470 | 8,834 | +21.52 | 1,438 | 4,067 | 1,282 | 8,886 | +20.93 | −0.59 |
| Marion | 11,634 | 1,709 | 4,815 | 1,062 | 8,045 | +22.29 | 1,476 | 4,681 | 1,015 | 8,149 | +19.08 | −3.22 |
| Nemaha | 10,054 | 1,276 | 4,609 | 1,113 | 7,384 | +12.61 | 901 | 4,466 | 907 | 7,477 | +8.04 | −4.57 |
| Linn | 9,950 | 979 | 3,723 | 1,019 | 7,312 | +12.36 | 846 | 3,620 | 963 | 7,873 | +11.14 | −1.22 |
| Marshall | 9,852 | 1,523 | 3,899 | 1,330 | 7,041 | +20.17 | 1,167 | 3,885 | 1,174 | 7,246 | +13.84 | −6.34 |
| Rice | 9,266 | 985 | 3,112 | 929 | 6,428 | +17.20 | 928 | 3,215 | 815 | 6,596 | +16.51 | −0.69 |
| Pratt | 9,117 | 1,168 | 3,128 | 780 | 5,514 | +23.19 | 1,043 | 3,280 | 760 | 5,721 | +18.51 | −4.68 |
| Brown | 9,104 | 1,180 | 3,367 | 1,005 | 6,513 | +19.62 | 1,044 | 3,355 | 964 | 6,632 | +16.58 | −3.03 |
| Cloud | 8,833 | 1,014 | 3,205 | 862 | 5,892 | +17.01 | 833 | 3,147 | 707 | 5,765 | +14.21 | −2.80 |
| Coffey | 8,467 | 1,049 | 3,443 | 823 | 6,160 | +17.11 | 914 | 3,359 | 737 | 6,062 | +15.05 | −2.05 |
| Wilson | 8,299 | 769 | 3,290 | 601 | 5,240 | +11.90 | 660 | 2,764 | 513 | 5,042 | +13.70 | +1.80 |
| Anderson | 8,018 | 835 | 2,908 | 945 | 5,537 | +11.65 | 772 | 2,845 | 874 | 5,848 | +12.19 | +0.54 |
| Clay | 7,990 | 1,105 | 3,301 | 612 | 5,740 | +22.81 | 903 | 3,314 | 631 | 6,085 | +16.88 | −5.93 |
| Thomas | 7,725 | 782 | 2,888 | 558 | 5,298 | +16.55 | 666 | 2,834 | 522 | 5,456 | +13.93 | −2.61 |
| Doniphan | 7,594 | 648 | 2,644 | 582 | 4,887 | +12.60 | 588 | 2,558 | 527 | 5,044 | +12.54 | −0.06 |
| Kingman | 7,029 | 971 | 3,100 | 691 | 5,396 | +18.52 | 822 | 3,095 | 649 | 5,674 | +15.12 | −3.40 |
| Grant | 7,028 | 489 | 1,613 | 484 | 3,760 | +17.44 | 486 | 1,644 | 465 | 3,806 | +17.34 | −0.10 |
| Wabaunsee | 7,018 | 1,257 | 3,353 | 783 | 5,321 | +22.77 | 1,004 | 3,246 | 732 | 5,341 | +17.23 | −5.55 |
| Russell | 6,581 | 886 | 2,717 | 552 | 4,589 | +20.58 | 630 | 2,535 | 503 | 4,621 | +13.97 | −6.61 |
| Ellsworth | 6,257 | 866 | 2,238 | 711 | 4,030 | +21.05 | 691 | 2,229 | 589 | 3,842 | +15.67 | −5.38 |
| Pawnee | 5,991 | 827 | 2,155 | 578 | 3,786 | +23.11 | 624 | 2,047 | 460 | 3,584 | +17.65 | −5.46 |
| Greenwood | 5,826 | 753 | 2,320 | 563 | 4,859 | +20.87 | 567 | 2,207 | 483 | 4,631 | +15.26 | −5.61 |
| Sherman | 5,763 | 484 | 2,052 | 354 | 3,747 | +14.14 | 397 | 1,893 | 331 | 3,703 | +12.03 | −2.11 |
| Ottawa | 5,744 | 695 | 2,388 | 472 | 4,386 | +18.34 | 512 | 2,434 | 351 | 3,912 | +12.06 | −6.28 |
| Gray | 5,652 | 428 | 1,718 | 421 | 3,283 | +12.09 | 366 | 1,647 | 377 | 3,307 | +10.82 | −1.27 |
| Mitchell | 5,590 | 718 | 2,375 | 519 | 4,160 | +17.76 | 554 | 2,480 | 415 | 4,213 | +12.49 | −5.27 |
| Washington | 5,533 | 511 | 2,257 | 280 | 3,571 | +14.80 | 391 | 2,159 | 232 | 3,278 | +11.03 | −3.77 |
| Harper | 5,370 | 577 | 1,979 | 485 | 3,618 | +15.75 | 445 | 1,847 | 458 | 3,867 | +12.25 | −3.50 |
| Morris | 5,348 | 942 | 2,244 | 607 | 3,918 | +26.49 | 819 | 2,315 | 564 | 4,046 | +21.44 | −5.05 |
| Norton | 5,288 | 473 | 1,799 | 328 | 3,309 | +16.38 | 376 | 1,798 | 304 | 3,464 | +12.14 | −4.24 |
| Stevens | 4,984 | 302 | 1,401 | 284 | 3,246 | +12.81 | 290 | 1,358 | 302 | 3,365 | +12.38 | −0.43 |
| Scott | 4,815 | 346 | 1,699 | 277 | 3,438 | +12.31 | 340 | 1,649 | 271 | 3,494 | +12.86 | +0.55 |
| Phillips | 4,728 | 465 | 2,187 | 291 | 3,930 | +13.86 | 327 | 1,971 | 251 | 3,995 | +10.31 | −3.55 |
| Rooks | 4,646 | 541 | 2,104 | 315 | 3,650 | +17.08 | 396 | 1,931 | 309 | 3,589 | +11.90 | −5.18 |
| Republic | 4,640 | 494 | 1,970 | 386 | 3,489 | +14.01 | 430 | 1,930 | 351 | 3,505 | +12.27 | −1.75 |
| Barber | 4,083 | 403 | 1,745 | 310 | 2,913 | +12.45 | 322 | 1,655 | 256 | 2,857 | +10.50 | −1.96 |
| Stafford | 4,005 | 458 | 1,571 | 277 | 2,567 | +18.36 | 376 | 1,507 | 264 | 2,637 | +14.94 | −3.42 |
| Kearny | 3,888 | 220 | 957 | 279 | 2,237 | +10.52 | 237 | 1,030 | 249 | 2,202 | +11.70 | +1.19 |
| Meade | 3,852 | 309 | 1,312 | 341 | 3,373 | +13.44 | 298 | 1,356 | 294 | 3,190 | +12.76 | −0.68 |
| Haskell | 3,599 | 250 | 994 | 240 | 2,337 | +14.88 | 252 | 1,010 | 231 | 2,237 | +14.62 | −0.26 |
| Smith | 3,566 | 403 | 1,645 | 296 | 2,753 | +13.75 | 297 | 1,519 | 272 | 2,849 | +10.01 | −3.74 |
| Chautauqua | 3,321 | 200 | 1,182 | 230 | 2,493 | +7.69 | 215 | 1,109 | 186 | 2,308 | +11.33 | +3.63 |
| Osborne | 3,285 | 394 | 1,440 | 354 | 2,654 | +14.02 | 262 | 1,293 | 287 | 2,573 | +9.11 | −4.91 |
| Woodson | 3,118 | 324 | 1,185 | 260 | 2,172 | +15.37 | 278 | 1,113 | 219 | 2,260 | +15.29 | −0.08 |
| Lincoln | 2,861 | 344 | 1,204 | 237 | 2,126 | +17.42 | 280 | 1,278 | 213 | 2,115 | +11.84 | −5.59 |
| Rush | 2,845 | 390 | 1,328 | 248 | 2,226 | +18.23 | 314 | 1,287 | 209 | 2,209 | +14.94 | −3.29 |
| Jewell | 2,830 | 268 | 1,208 | 191 | 2,162 | +13.35 | 174 | 1,199 | 170 | 2,228 | +6.88 | −6.47 |
| Trego | 2,740 | 342 | 1,263 | 288 | 2,097 | +13.34 | 274 | 1,347 | 257 | 2,088 | +8.03 | −5.31 |
| Decatur | 2,716 | 283 | 1,132 | 227 | 2,132 | +14.35 | 200 | 1,089 | 194 | 2,031 | +8.81 | −5.54 |
| Logan | 2,661 | 237 | 1,105 | 164 | 1,879 | +12.72 | 205 | 1,103 | 132 | 1,919 | +11.71 | −1.01 |
| Edwards | 2,640 | 333 | 1,093 | 292 | 1,930 | +15.34 | 248 | 1,019 | 221 | 1,840 | +12.33 | −3.01 |
| Gove | 2,631 | 248 | 1,161 | 178 | 1,889 | +11.94 | 161 | 952 | 159 | 1,897 | +8.53 | −3.41 |
| Ness | 2,617 | 208 | 1,157 | 196 | 1,929 | +7.82 | 170 | 1,071 | 168 | 1,966 | +7.33 | −0.49 |
| Cheyenne | 2,604 | 207 | 1,018 | 187 | 1,966 | +10.82 | 197 | 1,065 | 159 | 2,018 | +10.62 | −0.20 |
| Chase | 2,572 | 463 | 1,185 | 294 | 1,886 | +23.48 | 360 | 1,145 | 263 | 1,876 | +17.42 | −6.06 |
| Hamilton | 2,500 | 175 | 605 | 153 | 1,372 | +17.77 | 144 | 568 | 122 | 1,312 | +16.05 | −1.72 |
| Morton | 2,470 | 167 | 808 | 213 | 2,002 | +10.03 | 141 | 761 | 207 | 2,060 | +8.48 | −1.55 |
| Elk | 2,458 | 283 | 1,076 | 226 | 1,826 | +13.92 | 199 | 997 | 181 | 1,889 | +10.38 | −3.55 |
| Kiowa | 2,432 | 234 | 944 | 137 | 1,471 | +15.47 | 169 | 881 | 134 | 1,513 | +10.33 | −5.15 |
| Rawlins | 2,431 | 308 | 1,148 | 193 | 2,042 | +17.38 | 211 | 1,073 | 152 | 1,957 | +11.90 | −5.48 |
| Sheridan | 2,427 | 197 | 1,112 | 181 | 1,843 | +7.89 | 133 | 1,061 | 134 | 1,833 | +5.22 | −2.67 |
| Graham | 2,371 | 280 | 1,033 | 194 | 1,781 | +16.21 | 234 | 1,012 | 176 | 1,819 | +13.45 | −2.77 |
| Wichita | 2,031 | 138 | 712 | 136 | 1,363 | +9.40 | 127 | 692 | 120 | 1,238 | +8.66 | −0.74 |
| Stanton | 1,986 | 124 | 517 | 143 | 1,086 | +10.82 | 121 | 524 | 120 | 1,000 | +11.09 | +0.27 |
| Clark | 1,900 | 220 | 852 | 185 | 1,539 | +13.80 | 163 | 747 | 160 | 1,468 | +10.92 | −2.88 |
| Comanche | 1,673 | 188 | 744 | 116 | 1,135 | +15.05 | 142 | 630 | 105 | 1,130 | +13.25 | −1.80 |
| Hodgeman | 1,619 | 181 | 807 | 142 | 1,290 | +11.42 | 150 | 727 | 121 | 1,273 | +11.13 | −0.29 |
| Lane | 1,508 | 164 | 681 | 89 | 1,127 | +16.19 | 125 | 649 | 85 | 1,122 | +11.68 | −4.50 |
| Wallace | 1,441 | 78 | 672 | 55 | 1,131 | +6.74 | 69 | 592 | 51 | 1,168 | +7.29 | +0.54 |
| Greeley | 1,182 | 114 | 453 | 42 | 851 | +20.23 | 100 | 440 | 43 | 847 | +17.65 | −2.58 |

---
**Related:** [Home](Home) · [Locked Kansas Formula](Locked-Kansas-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
