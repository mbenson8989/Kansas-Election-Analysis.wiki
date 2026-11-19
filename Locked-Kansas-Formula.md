# Locked Kansas Formula

> **\*2026 figures are UNOFFICIAL.** They are the Kansas Secretary of State (SOS) election-night results ([ent.sos.ks.gov](https://ent.sos.ks.gov/)), county pages last updated 11/08/2026 9:15 PM CST, re-downloaded for all 105 counties on 11/19/2026 and unchanged. They exclude provisional ballots; county canvasses were due Nov 16, 2026 and the State Board of Canvassers certifies the results Dec 1, 2026. 2022 figures are SOS official results. Governor race only. Denominator: total governor votes, all candidates, in both years (never ballots cast; see [Locked Kansas Formula](Locked-Kansas-Formula)). Registration: all registered voters, active + inactive, SOS county reports of Nov 1, 2022 and Oct 1, 2026 (the Nov 2026 report is not posted). These pages measure a pattern; they make no claim about intent, fraud or cause.

## The equation

- **S** (Democratic vote share) = Democratic governor votes ÷ total governor votes (all candidates) × 100
- **D** (Democratic registration share) = Democratic registered voters ÷ total registered voters (active + inactive) × 100
- **G** = S − D (the Democratic surplus, in points)
- **ΔG** = G(2026) − G(2022). ΔG is the plotted number.

Locked by Morissa Benson on Nov 17, 2026 and confirmed Nov 19, 2026:
1. The denominator is **total governor votes** in both years. Never ballots cast, and never one denominator in 2022 and another in 2026.
2. No turnout adjustment, no expected-loss step, no registration-drop subtraction, no backward-solved layer.
3. Registration is all registered voters (active + inactive). The Kansas SOS does not publish active registration by party.

## Why Kansas uses governor votes, not ballots cast

The Nebraska and Iowa pages divide by ballots cast. Kansas can't, for two reasons.

**1. The 2022 SOS ballots-cast file is broken in six counties.** In the SOS "2022 General Election Turnout Information" file, ballots cast should be at least the governor-race total and no more than registered voters. Statewide, the median county has 1.12% of ballots with no governor vote (95th percentile 2.98%). Six counties fall outside any plausible range:

| County | Ballots cast (turnout file) | Governor votes | Registered (Nov 1, 2022) | Problem |
|---|---|---|---|---|
| Stevens | 7,979 | 1,401 | 3,246 | Ballots exceed registered voters by 4,733 |
| Sumner | 1,403 | 7,890 | 17,084 | Governor votes are 5.6 times ballots cast |
| Washington | 2,002 | 2,257 | 3,571 | Governor votes exceed ballots by 255 |
| Wilson | 3,107 | 3,290 | 5,240 | Governor votes exceed ballots by 183 |
| Rice | 3,027 | 3,112 | 6,428 | Governor votes exceed ballots by 85 |
| Montgomery | 11,168 | 9,611 | 20,461 | 13.9% of ballots show no governor vote (state median 1.12%) |

Sumner's listed ballots (1,403) are close to Stevens's governor votes (1,401), and Stevens's listed ballots (7,979) are close to Sumner's governor votes (7,890). That looks like the two counties' ballot figures were swapped in the file. **This is an inference only**; the SOS has not confirmed it, and nothing here has been corrected.

**2. 2026 ballots cast by county are not posted.** The SOS election-night site reports candidate votes only, and the SOS has not published 2026 county turnout. A ballots denominator would therefore mix denominators across years, which the locked method forbids.

## Blank template

| Line | Item | 2022 | 2026\* |
|---|---|---|---|
| 1 | Democratic governor votes | ______ | ______ |
| 2 | Total governor votes, all candidates | ______ | ______ |
| 3 | S = line 1 ÷ line 2 × 100 | ______ | ______ |
| 4 | Democratic registered voters, active + inactive | ______ | ______ |
| 5 | Total registered voters, active + inactive | ______ | ______ |
| 6 | D = line 4 ÷ line 5 × 100 | ______ | ______ |
| 7 | G = line 3 − line 6 | ______ | ______ |
| 8 | ΔG = G 2026 − G 2022 | | ______ |
| 9 | Fitted surplus for this county: m × (line 6 ÷ 100) + b, Kansas constants for that year | ______ | ______ |
| 10 | Distance from the Kansas line = line 7 − line 9 | ______ | ______ |

Kansas constants for line 9: 2022 m = 40.16, b = 11.10; 2026\* m = 67.60, b = 6.30. Residual SD 4.38 (2022) and 3.31 (2026\*).

## Worked example: Seward

| Line | Item | 2022 | 2026\* |
|---|---|---|---|
| 1 | Democratic governor votes | 1,104 | 2,274\* |
| 2 | Total governor votes | 2,944 | 4,174\* |
| 3 | S | 37.50 | 54.48\* |
| 4 | Democratic registered | 2,457 | 2,637 |
| 5 | Total registered | 10,919 | 11,483 |
| 6 | D | 22.50 | 22.96 |
| 7 | G | +15.00 | +31.52\* |
| 8 | ΔG | | +16.52\* |
| 9 | Fitted surplus | 20.14 | 21.83\* |
| 10 | Distance from the Kansas line | −5.14 | +9.69\* |

## Rules for using this formula

1. **Use one denominator in both years.** In Kansas that is total governor votes. If ballots cast are ever published for 2026, and the 2022 file is corrected, run both years on ballots as a separate sensitivity check. Don't mix.
2. **The starting point is different in every state. Don't assume Nebraska's numbers carry over.** Kansas's county median ΔG is −1.95\*, and its own constants are fitted from Kansas data only.
3. **Always pull out the ceiling and floor counties.** In Kansas the ceiling county is Seward (+16.52\*), and the most Republican baseline county is Wallace. See [Floor and Ceiling Counties](Floor-and-Ceiling).

**Terms used in this wiki** (full definitions on [Floor and Ceiling Counties](Floor-and-Ceiling#terminology)):
- **Ceiling counties**: the five largest ΔG (Seward, Ford, Finney, Wyandotte, Montgomery).
- **Floor counties**: the most Republican baseline, the ten-county bottom cluster led by Wallace.
- **Non-loss counties**: counties where registered Democrats did not fall (12 in Kansas). Raw numbers only.

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
