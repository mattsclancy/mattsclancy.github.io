---
layout: post
title: "Does living through fast growth make people more optimistic about technology?"
subtitle: "Lifetime growth experience and attitudes to technology, science and AI in the World and European Values Surveys and the World Risk Poll"
date: 2026-12-13
categories: [data, economics, growth, technology]
---

*Drafted by Claude Code from an analysis I directed and reviewed.*

Tl:dr; Across more than a hundred countries and several decades of international surveys, living through faster economic growth is not associated with noticeably different attitudes towards technology: the data rule out large effects, though small effects in either direction remain possible.

## Introduction

On every survey question about technology I looked at, China is near the top and the US is in the middle.

| | China | United States |
|---|---|---|
| "More emphasis on the development of technology" would be a good thing (WVS) | 94% (2018) | 55% (2017) |
| World is better off because of science and technology, 1–10 scale (WVS) | 8.6 (highest of 89 countries) | 7.6 |
| AI will mostly help rather than mostly harm (World Risk Poll, 2021) | 83% | 50% |
| Average annual GDP per capita growth over the 30 years before the survey | 5.4–5.8% | 1.3–1.5% |

China also has one of the fastest growth records of any country over the past four decades. One explanation that connects the two is experience. A Chinese adult surveyed in 2018 has spent most of their life watching incomes multiply and new technologies (electricity, refrigerators, mobile phones, high-speed rail) arrive and make life better. An American of the same age has seen incomes grow less than 2% a year. Someone who has repeatedly seen new technology pay off might reasonably expect the next technology to pay off too.

There is evidence that experiences shape beliefs in other domains. Ulrike Malmendier and Stefan Nagel found that Americans who lived through poor stock market returns invest less in stocks for decades afterwards ([2011](https://doi.org/10.1093/qje/qjq004)), and people who lived through high inflation expect more of it ([2016](https://doi.org/10.1093/qje/qjv037)). Paola Giuliano and Antonio Spilimbergo found that people who experienced a recession between the ages of 18 and 25 are more likely to believe success depends on luck rather than effort ([2014](https://doi.org/10.1093/restud/rdt040)). Most recently, Timothy Besley, Christopher Dann and Sacha Dray found that people who experienced faster GDP growth over their lifetime trust their governments more ([2026](https://doi.org/10.1093/qje/qjaf056)).

The question matters because of a long-running argument, associated with Joel Mokyr's *A Culture of Growth* and Deirdre McCloskey's work on bourgeois dignity, that a society's openness to innovation is one of the causes of growth. If growth in turn makes people more open to new technology, the two reinforce each other. Fast-growing countries would become more welcoming of the next technology, and slow-growing rich countries would grow more resistant to things like AI, nuclear power and genetically modified food.

## The cross-country pattern

China and the US are two countries. The chart below plots, for every country with data, the share with a positive view of technology against average growth over the 30 years before the survey.

[![Cross-country scatter of technology optimism against growth in the previous 30 years](/assets/images/growthtech_fig1_cross_country.png)](/assets/images/growthtech_fig1_cross_country.png)

*Left: share agreeing that more emphasis on the development of technology would be a good thing, latest World Values Survey or European Values Study wave since 2005, 90 countries. Right: share saying AI will mostly help rather than mostly harm, among those choosing one of the two, World Risk Poll 2021, 120 countries. Growth is the average annual change in log GDP per capita over the 30 years before the survey, from the Maddison Project Database 2023. The dashed line is an unweighted least-squares fit. China in red, the US in orange.*

The relationship is weak. The correlation with prior growth is 0.08 for the technology question and 0.12 for AI. Along the fitted lines, an extra percentage point of growth is associated with 0.6 percentage points more agreement on the technology question and 1.2 points more on AI, against a gap of 39 and 33 points between China and the US. Several slow-growing countries are as positive as China: Japan, Sweden and Germany are among the most positive about AI. Several fast-growing ones are not: Nigeria and India grew 3.4–3.9% a year and sit below the US on AI.

A cross-country comparison like this mixes the effect of growth with everything else that differs between countries: culture, religion, political system, education, and how respondents in different countries answer survey questions. China's 94% on the technology question may partly reflect a survey environment in which praising national development priorities is the safe answer. Neither a strong correlation nor a weak one would settle whether growth shapes attitudes.

## Comparing cohorts within a country

Besley, Dann and Dray's method uses the fact that people born in different years in the same country have lived through different growth. The regressor is each respondent's *lifetime growth experience*: the average annual growth in GDP per capita in their country between their birth and the year before the survey. I use two versions. One weights every year of life equally. The other, which Besley, Dann and Dray find matters most for trust in government, gives more weight to recent years, in proportion to how long after birth each year occurred.

[![Lifetime growth experience by birth year for five countries](/assets/images/growthtech_fig2_experience.png)](/assets/images/growthtech_fig2_experience.png)

*Average annual growth in log GDP per capita from the year after birth through 2019, for a respondent surveyed in 2020, by year of birth. Equal weight on every year. Source: Maddison Project Database 2023.*

The chart shows how this varies within a country. A South Korean born in 1960 has experienced average growth of 5.5% a year, and one born in 1990 has experienced 3.6%. A Japanese person born in 1960 has experienced 3.0%, and one born in 1990 has experienced 0.9%. In China it runs the other way: those born in 1990 have experienced faster growth (6.0%) than those born in 1960 (4.7%), because they missed the stagnation before the reforms of the late 1970s.

The regressions only compare people surveyed in the same country in the same year. Within a single survey, younger and older people differ for many reasons besides growth, so the regressions also control for age (the same age profile in every country) and for year of birth within each UN world subregion (such as Western Europe or South-Eastern Asia), which absorbs things like a generation's shared experience of the internet. What is left is whether the gap between young and old in a country lines up with the gap in their growth experience. In the example above, if growth breeds optimism, young Japanese should be less positive about technology relative to older Japanese than young Chinese are relative to older Chinese. The regressions also control for sex, marital status, religion, education, and GDP per capita in the year of birth. Standard errors are clustered by country.

Before turning to technology, I checked that I could apply the method correctly by re-estimating Besley, Dann and Dray's main trust-in-government result. They pool eleven surveys; I used only the World Values Survey and European Values Study portion of their data (the only ones in their set that ask a general question about attitudes towards technology; Latinobarómetro asks only about automation and jobs). With the comparison restricted to the same country and survey year, I get a standardized coefficient of 0.013, against their 0.012. My estimate is not statistically significant (standard error 0.010, p = 0.21). Their estimate is significant only at the 10% level (standard error 0.007), even with 3.3 million respondents across 166 countries. Because standard errors are clustered by country, precision depends more on the number of countries than on the number of respondents. This matters for reading the technology results below: the data used here can detect effects of roughly 0.03 standard deviations or larger, but an effect the size of the trust-in-government effect would not show up as statistically significant.

## Data

Attitudes come from the [World Values Survey](https://www.worldvaluessurvey.org/) time series, 1981–2022, and the [European Values Study](https://europeanvaluesstudy.eu/) trend file, 1981–2017, harmonized as in Besley, Dann and Dray, and from the Lloyd's Register Foundation [World Risk Poll](https://wrp.lrfoundation.org.uk/), 2019 and 2021. Growth is from the [Maddison Project Database 2023](https://www.rug.nl/ggdc/historicaldevelopment/maddison/), with interior gaps filled by log-linear interpolation. Respondents known to be born outside the survey country are dropped.

The main outcome is the World Values Survey question asking whether "more emphasis on the development of technology" in the future would be a good thing, a bad thing, or don't mind, coded 1 for "good thing" and 0 otherwise. It has been asked since 1981. The second is a 1–10 rating of whether "the world is better off, or worse off, because of science and technology," asked since 2005. The third is the World Risk Poll question asking whether artificial intelligence will "mostly help or mostly harm people in this country in the next 20 years," coded 1 for "mostly help" and 0 for "mostly harm," with "neither" and "don't know" dropped. The two value-survey questions are less closely related than you might expect: among respondents asked both, the correlation between them is 0.16.

## Results

[![Coefficient plot of growth experience on technology and other attitudes](/assets/images/growthtech_fig3_coefficients.png)](/assets/images/growthtech_fig3_coefficients.png)

*Standardized coefficients: the change in the outcome, in standard deviations, associated with a one standard deviation increase in lifetime growth experience (about 1.5 percentage points of average annual growth). Each regression compares respondents within the same country and survey year, with the controls described above. Bars are 95% confidence intervals with standard errors clustered by country. GM food and nuclear power were asked only in the 2019 World Risk Poll. The non-technology outcomes are estimated on the same respondents who answered the technology question.*

The technology question shows no relationship, but the estimate is not precise enough to rule out a small one. The standardized coefficient is +0.003 (standard error 0.010) with equal weights and +0.006 (0.011) with recent years weighted more. In percentage points, an extra percentage point of lifetime growth is associated with 0.08 percentage points more agreement, with a 95% confidence interval of −0.5 to +0.6. The China–US difference in lifetime growth is about 4 percentage points. At the top of the confidence interval, that would account for about 2.5 points of the 39-point gap between the two countries.

The confidence interval for the standardized coefficient runs up to +0.021 with equal weights and +0.028 with recent years weighted more. Besley, Dann and Dray's preferred estimate for trust in government, 0.012, falls inside both, so an effect of that size on technology attitudes cannot be ruled out. In real terms it would still be small: 0.012 standard deviations on the technology question is about 0.35 percentage points of agreement per percentage point of lifetime growth, or about 1.5 points of the 39-point China–US gap. The data can rule out growth experience as an explanation for large cross-country differences in technology optimism. They cannot settle whether growth experience has a small effect in either direction.

The other two technology measures lean negative. For "better off because of science and technology," the coefficient is −0.034 (0.014) with equal weights and −0.030 (0.012) with recent years weighted more, both statistically significant, from 227,000 respondents in 88 countries. An extra percentage point of lifetime growth is associated with a rating 0.05 points lower on the 1–10 scale. For AI, it is −0.025 (0.014) and −0.019 (0.012), from 188,000 respondents in 143 countries: about 0.8 percentage points fewer saying AI will mostly help per percentage point of lifetime growth, with a confidence interval of −1.7 to +0.1. In the 2019 World Risk Poll, GM food is also negative (−0.04 to −0.05), while nuclear power ranges from −0.005 to +0.037 depending on the weighting.

The lower panel shows that the negative values are not specific to technology. Faster lifetime growth is associated with slightly lower life satisfaction (−0.033 with equal weights), lower financial satisfaction (−0.024 to −0.028), and saying God is less important in one's life (−0.031 with equal weights), on coefficients of the same size as the technology measures. Trust in government, the outcome Besley, Dann and Dray study, is +0.009 to +0.010 on this sample, close to their estimate but, as in the full replication, not statistically significant.

The technology question is one of seven in a battery asking whether future changes would be good or bad. The other six are less emphasis on money and possessions, less importance placed on work, more emphasis on the individual, greater respect for authority, more emphasis on family life, and a simpler and more natural lifestyle. Controlling for how positively a respondent rated the other items, which captures a general tendency to welcome change, leaves the coefficient between +0.002 and +0.007. Controlling for life satisfaction and financial satisfaction leaves it between +0.002 and +0.005.

## A failed falsification test

Growth that happened before a person was born cannot have shaped their experience. Following Besley, Dann and Dray, I replace lifetime growth experience with average growth in the 5, 10 or 15 years before birth, using the same comparison and controls. In their data, pre-birth growth does not predict trust in government.

Here it predicts technology attitudes. Growth in the 10 years before birth has a standardized coefficient of +0.013 (0.004) for the technology question and +0.012 (0.005) for science and technology; the 15-year version gives +0.014 (0.005) and +0.016 (0.006). The 5-year versions are smaller (+0.005 and +0.009), and none of the pre-birth measures predicts the AI question.

This means generations within a country differ in their attitudes to technology in ways that line up with their country's growth history before they were born, and the controls do not fully remove those differences. Some of what the lifetime-growth coefficients pick up may come from the same source. Because the pre-birth coefficients are positive, removing that source would, if anything, push the lifetime estimates for the technology and science questions lower.

## Robustness

The technology question stays near zero across the checks I specified in advance. Dropping the 27 post-communist countries, whose growth collapsed in the 1990s, gives −0.001 (0.011) with equal weights. Using only the World Values Survey gives −0.001 (0.011). Using Besley, Dann and Dray's own cleaned growth series instead of mine gives +0.002 (0.009). Dropping the education control, which could absorb part of the effect if growth raises schooling, gives +0.005 (0.010). Counting "don't mind" as half-positive rather than negative gives +0.004 (0.009).

The AI coefficient is more negative without the post-communist countries: −0.043 (0.015) with equal weights. Counting "neither" and "don't know" together with "mostly harm" moves it toward zero, at −0.012 (0.013).

A looser comparison, which compares people within the same country but pools across survey years, gives more negative estimates for the technology question (−0.042 and −0.031) and AI (−0.051 for both weightings). That comparison relies partly on changes in a country's average attitudes from one survey wave to the next, which the World Values Survey and European Values Study, with a wave roughly every five to ten years, capture much more coarsely than the annual polls in Besley, Dann and Dray's pooled data. On trust in government, this comparison gives 0.006 in my data against 0.042 in theirs.

## Reproducing this analysis

The code is in the [growth-experience-technology](https://github.com/mattsclancy/growth-experience-technology) repository. The pre-specified design, including the decision rules, is in `PLAN_tech_attitudes.md`.

### Data

| File | Source |
|------|--------|
| `WVS_Time_Series_1981-2022_stata_v5_0.dta` | [World Values Survey](https://www.worldvaluessurvey.org/WVSDocumentationWVL.jsp) time series v5.0 (free registration; not redistributable) |
| `ZA7503_v3-0-0.dta.zip` | [EVS Trend File 1981–2017](https://search.gesis.org/research_data/ZA7503), GESIS (free registration) |
| `data/raw/bdd_replication/` | Besley, Dann and Dray [replication package](https://doi.org/10.7910/DVN/EYWTOW): country codes, regions and their harmonized survey file (downloaded by `00_download.py`) |
| `data/raw/maddison2023/` | [Maddison Project Database 2023](https://doi.org/10.34894/INZBF2) (downloaded by `00_download.py`) |
| `data/raw/world_risk_poll/` | [World Risk Poll](https://github.com/lrfoundation/world_risk_poll_data) 2019 and 2021, CC BY-SA 4.0 (downloaded by `00_download.py`) |

### Dependencies

```
pip install pandas numpy pyfixest pyarrow matplotlib
```

Python 3.10+ (pyfixest does not support 3.9).

### Running

```
python 00_download.py       # supporting data
python 01_build_ivs.py      # harmonize WVS and EVS
python 01b_build_wrp.py     # World Risk Poll
python 02_growth.py         # growth series from Maddison
python 03_experience.py     # lifetime growth experience by country, survey year and birth year
python 05_tech_regress.py   # regressions -> output/tech_results.csv
python 06_tech_figures.py   # charts
```

`04_regress.py` re-estimates Besley, Dann and Dray's trust-in-government results on the same data.

### Citation

Clancy, Matt. 2026. "Does living through fast growth make people more optimistic about technology?" December 13, 2026. https://mattsclancy.github.io/2026/12/13/growth-experience-technology-optimism.html

Method: Besley, Timothy, Christopher Dann and Sacha Dray (2026), "Growth Experiences and Trust in Government," *Quarterly Journal of Economics*, 1761–1822. https://doi.org/10.1093/qje/qjaf056

*Related: [Does Growth Itself Raise Happiness?](https://mattsclancy.github.io/2026/04/26/economic-growth-and-happiness.html) asks a parallel question about life satisfaction, testing whether countries and US regions that grew faster report higher life satisfaction once income level is held constant.*

*Related: [How fast do economies 100 years behind the frontier grow?](https://mattsclancy.github.io/2026/11/29/catch-up-growth-rates.html) documents the catch-up growth episodes (South Korea, Taiwan, China) that produce the largest differences in lifetime growth experience used here.*

*Related: [Income, Happiness, and Trust in Government Since 2016](https://mattsclancy.github.io/2026/08/30/gss-income-happiness-divergence.html) looks at trust in government, the outcome Besley, Dann and Dray link to growth experience, by income group in the US.*

*Related: [Does living through technological change make people more optimistic about technology?](https://mattsclancy.github.io/2026/12/23/technological-change-experience-optimism.html) follows up this post by replacing GDP growth with TFP growth, the spread of electricity, phones and the internet, and gains in life expectancy, and finds the same null.*
