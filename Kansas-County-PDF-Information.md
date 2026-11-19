# Kansas County PDF Information

> **\*2026 figures are UNOFFICIAL.** 2026 votes are the Kansas Secretary of State (SOS) election-night results ([ent.sos.ks.gov](https://ent.sos.ks.gov/)), county pages last updated 11/08/2026 9:15 PM; the State Board of Canvassers certifies the results Dec 1, 2026. 2022 figures are SOS official results. Governor race only. Votes are votes for the Democratic governor candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

This 3-page PDF covers all 105 Kansas counties, 2022 vs 2026\*, in the same layout as the Nebraska 93-county PDF. For each county it lists Democratic registration, Democratic governor votes and total governor votes, each with the change as a number and a percent. Counties are sorted by 2026 Democratic share of registration, highest first (Douglas first). The statewide total is the last row.

**[Download the Kansas 105-County PDF](https://github.com/mbenson8989/Kansas-Election-Analysis/raw/main/Kansas_105_County_Democratic_Registration_and_Vote_Change.pdf)** · [view it on GitHub](https://github.com/mbenson8989/Kansas-Election-Analysis/blob/main/Kansas_105_County_Democratic_Registration_and_Vote_Change.pdf)

## Columns

| Column | What it shows |
|---|---|
| County | Kansas county |
| Population (Jul 1, 2025) | U.S. Census Bureau Vintage 2025 estimate, shown for size only |
| Dem Reg Share 2026 % | Democratic registered voters ÷ all registered voters (active + inactive), SOS report of Oct 1, 2026. This is the sort order |
| Dem Reg 2022 (Nov 1) / Dem Reg 2026 (Oct 1) | Democratic registered voters, active + inactive, from the SOS county registration reports (the Nov 2026 report is not posted) |
| Reg Change # / % | Dem Reg 2026 − Dem Reg 2022, and that change ÷ Dem Reg 2022 × 100 |
| Dem Gov Votes 2022 / 2026\* | Votes for the Democratic governor candidate (Kelly 2022, Holscher 2026\*) |
| Vote Change # / % | Dem Gov Votes 2026\* − 2022, and that change ÷ 2022 votes × 100 |
| Total Gov Votes† 2022 / 2026\* | All votes cast in the governor race, all candidates (four in 2022, two in 2026) |
| Total Gov Vote Change # / % | Total Gov Votes 2026\* − 2022, and that change ÷ 2022 total × 100 |

Shading: rows shaded blue are counties where Democratic registration rose. Red vote-change figures mark counties where Democratic governor votes fell.

**†Why "total governor votes" and not "total ballots".** The Nebraska PDF uses total ballots. Kansas uses total governor votes in both years under its [locked method](Locked-Kansas-Formula#why-kansas-uses-governor-votes-not-ballots-cast): the SOS 2022 ballots-cast file is unusable in six counties, and 2026 ballots cast by county are not posted. Using one denominator in both years keeps the comparison consistent.

## Statewide totals row

| Dem Reg Share 2026 | Dem Reg 2022 | Dem Reg 2026 | Reg Change | Dem Gov Votes 2022 | Dem Gov Votes 2026\* | Vote Change | Total Gov Votes 2022 | Total Gov Votes 2026\* | Total Change |
|---|---|---|---|---|---|---|---|---|---|
| 25.7% | 523,317 | 521,669 | −1,648 (−0.3%) | 499,849 | 551,243\* | +51,394\* (+10.3%) | 1,008,998 | 1,094,842\* | +85,844\* (+8.5%) |

## Verification

Every cell was computed twice by independent programs, and then checked cell by cell against the raw SOS files: the 2022 precinct results workbook, the 2026 SOS county result pages, the Nov 1, 2022 and Oct 1, 2026 registration workbooks and the Census population file. The check recomputes each displayed figure at its displayed rounding and compares it with the text extracted from the PDF: 1,590 cells, 0 mismatches. Statewide sums match the SOS published totals. Scripts and reports are in the [repo](https://github.com/mbenson8989/Kansas-Election-Analysis) (`scripts/pdf_raw_check.py`, `verification/pdf_raw_cell_check.json`).

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Locked Kansas Formula](Locked-Kansas-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
