# README: Start Here

> **\*2026 numbers are UNOFFICIAL.** They come from the Kansas Secretary of State's election-night results (last updated 11/08/2026 9:15 PM). The state certifies the final results on December 1, 2026. Numbers may change a little.

Welcome. If you have never seen this wiki before, this page is for you. It explains what we did, where the numbers came from, and what they do and do not mean.

## 1. Where every number comes from

Every vote count and every voter-registration count on these pages comes straight from the **Kansas Secretary of State's official website**. We did not use polls. We did not use news reports. We did not use anyone's estimate. Population numbers come from the U.S. Census Bureau.

The exact pages and files we used:

| What | Where it came from |
|---|---|
| 2022 governor votes, every county | [Kansas SOS: 2022 General Election Governor results by precinct](https://sos.ks.gov/elections/22elec/2022-General-Election-Governor-Results-By-Precinct.xlsx) (listed on the [SOS election results page](https://sos.ks.gov/elections/election-results.html)) |
| 2022 statewide totals check | [Kansas SOS: 2022 General Official Vote Totals](https://sos.ks.gov/elections/22elec/2022-General-Official-Vote-Totals.pdf) |
| 2026 governor votes, every county (unofficial) | [Kansas SOS election-night results](https://ent.sos.ks.gov/), one page per county, last updated 11/08/2026 9:15 PM |
| Registered voters by party, Nov 1, 2022 | [Kansas SOS: 11-2022 Voter Registration Numbers by County](https://sos.ks.gov/elections/vr-statistics/2022/11-2022-Voter-Registration-Numbers-by-County.xlsx) |
| Registered voters by party, Oct 1, 2026 | [Kansas SOS: 10-2026 Voter Registration Numbers by County](https://sos.ks.gov/elections/vr-statistics/2026/10-2026-Voter-Registration-Numbers-by-County.xlsx) (more on the [SOS voter registration statistics page](https://sos.ks.gov/elections/voter-registration-statistics.html)) |
| County population | [U.S. Census Bureau, 2025 county estimates](https://www2.census.gov/programs-surveys/popest/datasets/2020-2025/counties/totals/co-est2025-alldata.csv) |

We checked every number twice, in two separate ways, against these original files.

## 2. See the data yourself

You do not have to take our word for anything. The sidebar has a page called **[Kansas County PDF Information](Kansas-County-PDF-Information)**. It links to a PDF with all 105 counties: Democratic registrations, Democratic votes for governor, and total votes for governor, 2022 next to 2026\*.

**[Open the Kansas 105-County PDF](https://github.com/mbenson8989/Kansas-Election-Analysis/raw/main/Kansas_105_County_Democratic_Registration_and_Vote_Change.pdf)**

Pick your own county. Check the numbers against the Secretary of State's website.

## 3. This is a hypothesis, not a settled fact

Please read this part carefully.

We are **not** saying we have proven anything. We are asking a question.

The idea is this. If election manipulation exists, it is probably not one trick. It would likely be many methods working together. Each one leaves its own kind of trace. This analysis looks at only one of them: the link between **who is registered** and **how people voted**. It is one lens, not the whole picture.

A pattern in the numbers is not proof of why the pattern is there. Other things can explain it: the candidates, who showed up to vote, voters switching sides, and more. We show the pattern so that people can look closer.

## 4. Morissa's write-up

Morissa Benson explains the full hypothesis, in her own words, on her Substack. Start with this post:

**[A pattern you can't unsee: What the paper trail shows](https://moebenson.substack.com/p/a-pattern-you-cant-unsee)**

More of her writing is at [moebenson.substack.com](https://moebenson.substack.com/).

## 5. What "reverse-factoring" means

Think of a recipe. A recipe tells you how much of each ingredient goes in. "Reverse-factoring" works the other way. You look at the finished dish and ask what the recipe must have been.

Here is how it works for one county.

1. **Look at who is registered.** Take the share of all registered voters who are Democrats. Call this **D**. If 30 out of 100 registered voters are Democrats, D is 30%.
2. **Look at the vote.** Take the share of governor votes that went to the Democratic candidate. Call this the vote share.
3. **Find the surplus.** Subtract: vote share minus D. The leftover is the **surplus**, called **S**. It is measured in percentage points. If Democrats are 30% of registered voters but get 40% of the votes, S is +10.
4. **Find the usual pattern.** Counties with more Democrats registered tend to have a bigger S. We draw the best straight line through all 105 Kansas counties. That line is the "usual" recipe.
5. **Run it backward.** For any county, we can ask: given its D, what S does the usual line expect? How far is the county's real S from that?

The line is written like this:

> **S = multiplier × (D ÷ 100) + offset**

- **S** is the surplus, in percentage points (Democratic vote share minus Democratic registration share).
- **D** is the Democratic share of registered voters, in percent.
- **multiplier** says how fast S climbs as D goes up.
- **offset** is where the line starts when D is zero.

The multiplier and offset are not borrowed from any other state. We worked them out from Kansas data only, for all 105 counties, once for 2022 and once for 2026\*. They are listed, with the full steps, on the [Locked Kansas Formula](Locked-Kansas-Formula) page. The step-by-step build, starting with one county, is on [Bottom-Up Reverse Math](Reverse-Math).

**How we count:**
- The vote share is the Democratic governor candidate's votes divided by **all governor votes** in that county, all candidates.
- Registered voters means **active plus inactive** voters. Kansas does not publish active voters by party, so we use both together.
- Governor race only.

## 6. How Morissa found these numbers

The method began in Nebraska. Morissa Benson built it while checking one small rural county, Cedar County, by hand ([Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)). She then carried the same arithmetic county by county across other states. For Kansas she used only Kansas numbers and followed the same steps for every one of the 105 counties. Nothing was skipped and no county was left out.

## 7. Where to go next

- [Home](Home): the full list of pages.
- [Resources](Resources): ten shareable county graphics and a Guarantee Clause graphic.
- [Bottom-Up Reverse Math](Reverse-Math): the step-by-step build.
- [Locked Kansas Formula](Locked-Kansas-Formula): the equation.
- [Floor and Ceiling Counties](Floor-and-Ceiling) and [Graphs](Graphs).

*These pages measure a pattern. They make no claim about anyone's intent.*
