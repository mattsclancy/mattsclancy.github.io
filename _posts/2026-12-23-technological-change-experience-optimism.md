---
layout: post
title: "Does living through technological change make people more optimistic about technology?"
subtitle: "Replacing lifetime GDP growth with TFP growth, the spread of electricity, phones and the internet, and gains in life expectancy"
date: 2026-12-23
categories: [data, economics, growth, technology]
---

*Drafted by Claude Code from an analysis I directed and reviewed.*

Tl:dr; Measuring technological change directly does not change the result of my [previous post](https://mattsclancy.github.io/2026/12/13/growth-experience-technology-optimism.html). People who lived through faster TFP growth, faster adoption of electricity, telephones and the internet, or faster gains in life expectancy are not noticeably more positive about technology than other generations in the same country. When growth is split into the part driven by technology and the part driven by capital and schooling, it is the second part that leans positive.

## Introduction

My [previous post](https://mattsclancy.github.io/2026/12/13/growth-experience-technology-optimism.html) applied the method of Besley, Dann and Dray ([2026](https://doi.org/10.1093/qje/qjaf056)) to attitudes towards technology. It compared people in the same country and survey year who had lived through different rates of GDP per capita growth. Lifetime growth experience did not predict agreeing that "more emphasis on the development of technology" would be a good thing. The estimates ruled out large effects but not small ones.

A reader asked whether that holds if you look at growth caused by technological change rather than growth in general. GDP can grow because people invest more, because more of them go to school, or because they get better at turning those inputs into output, which is where new technology shows up. Someone whose country grew by building factories and roads may have a different experience from someone whose country grew because new technology arrived. This post replaces lifetime GDP growth with three measures that are closer to technological change.

## Three measures of technological change

**TFP growth.** Total factor productivity is the part of growth that is not explained by more capital per worker or more education per worker. It is the standard economic measure of growth due to technology. I use the [Penn World Table 11.0](https://doi.org/10.34894/FABVLR), which covers 120 countries from 1955. The remaining part of growth, which I call factor accumulation, is growth in capital per worker and human capital per worker. TFP growth plus factor accumulation equals growth in GDP per worker exactly, so each person's lifetime growth can be split into the two.

TFP is a residual. Besides technology, it picks up anything else that changes output for given inputs: booms and recessions that change how intensively factories run, shifts of workers between more and less productive sectors, oil price swings in oil exporters, and errors in measuring capital.

**Technology adoption.** TFP measures technology indirectly, through its effect on output. People more directly experience technology when it arrives in their own lives. I built an index from three technologies with data on their spread across most of the world from the 1950s to 2023:

- **Electricity**, measured by electricity use per person and rescaled to run from 0 to 1. The floor of 30 kWh per person is the typical level in countries where fewer than 10% of people have access. The ceiling of 2,000 kWh is the typical level where 97–99.5% do. Data are from the Comin and Hobijn [CHAT dataset](https://www.nber.org/papers/w15319) until about 2001 and the World Bank afterwards.
- **Telephones**, measured by fixed plus mobile subscriptions per person, capped at one.
- **Internet**, measured by the share of the population using it, zero before 1990.

Each runs from 0 (no one has it) to 1 (everyone does). The index is their average, so it also runs from 0 to 1. The measure of technological change is how fast this index rose each year: someone whose country went from 0.2 to 0.8 over twenty years experienced change of 3 index points a year.

[![Technology-adoption index for South Korea, the United States, India and Nigeria](/assets/images/growthtech_fig5_core3_countries.png)](/assets/images/growthtech_fig5_core3_countries.png)

*Technology-adoption index, 1950–2023, with each third showing one technology's share of the population. Electricity is electricity use per person rescaled between 30 and 2,000 kWh; telephone is fixed plus mobile subscriptions per person, capped at one; internet is the share of the population using it. Sources: CHAT (Comin and Hobijn 2009), World Bank World Development Indicators.*

The chart shows how the index differs across countries. In the US, electricity was already at its ceiling in 1950 and telephones spread slowly until mobile phones and the internet arrived in the 1990s. South Korea went from almost nothing in the mid-1950s to almost everything by the mid-2000s, first through electrification and then through phones and the internet. India electrified slowly from the late 1950s, and Nigeria from the 1970s, and both saw most of their change after 2000, when mobile phones spread. Which technology drives the index depends on the decade: electricity from the 1950s to the 1970s, telephones in the 1990s and 2000s (mostly mobile), and the internet from the 2000s on.

The index differs from GDP growth in a way that is easiest to see with an example. A South Korean born in 1950 and surveyed in 2018 has lived through technology adoption of about 1.5 index points a year, against 0.8 for an American of the same age. A Japanese person born in 1990 lived through 1.7 points a year, more than the Korean born in 1950, because mobile phones and the internet spread through Japan during their lifetime. Yet Japan's GDP per capita grew 0.9% a year over that person's life, against 5.4% a year over the Korean's. On the GDP measure, the Korean's experience is six times the Japanese person's; on the adoption index, the Japanese person's is higher.

**Life expectancy.** The most widely felt results of science are probably in health: vaccines, antibiotics, sanitation and medical technology. I measure this as the years of life expectancy at birth gained each year in the respondent's country, from the [UN World Population Prospects 2024](https://population.un.org/wpp/). Life expectancy also depends on income and public health policy, so this is a looser measure of technology than the other two.

## How these relate to GDP growth

[![Long-run TFP growth against growth in GDP per worker, by country](/assets/images/growthtech_fig4_tfp_vs_growth.png)](/assets/images/growthtech_fig4_tfp_vs_growth.png)

*Average annual TFP growth against average annual growth in GDP per worker, 1955–2022, for 81 countries with at least 50 years of data. Points below the dashed line had positive factor accumulation. Source: Penn World Table 11.0.*

Across countries, long-run TFP growth and growth in GDP per worker are closely related, with a correlation of 0.71. Most countries sit well below the dashed line, which means most of their growth came from capital and schooling. China grew 5.7% a year per worker, of which 1.8 points were TFP. Year to year, the correlation between TFP growth and GDP per capita growth is 0.70. TFP and factor accumulation are almost uncorrelated with each other (−0.07).

The adoption index and life expectancy are much less related to GDP growth. Year to year, the correlation with GDP per capita growth is 0.20 for the adoption index, 0.13 for life expectancy gains, and 0.03 for internet adoption alone.

What matters for the regressions is the variation within a country and survey year, after the controls. There, the correlation between lifetime GDP growth and the new measures is:

| Measure | Equal weight on every year | Recent years weighted more |
|---|---|---|
| TFP growth | 0.36 | 0.64 |
| Technology adoption index | 0.34 | 0.24 |
| Life expectancy gains | −0.03 | 0.09 |

The new measures capture different experiences from lifetime GDP growth. Each can also be added alongside GDP growth in the same regression, to ask whether it predicts attitudes beyond what GDP growth does.

## Method and data

The method is the same as in the [previous post](https://mattsclancy.github.io/2026/12/13/growth-experience-technology-optimism.html). Each respondent's lifetime experience is the average of the measure over the years between their birth and the survey. One version weights every year equally, and the other gives more weight to recent years, in proportion to how long after birth each year occurred. The regressions only compare people surveyed in the same country in the same year, and control for age, year of birth within each UN world subregion, sex, marital status, religion, education and GDP per capita in the year of birth. Standard errors are clustered by country. Coefficients are standardized: the change in the outcome, in standard deviations, for a one standard deviation increase in lifetime experience.

The outcomes are the same three questions. The main one is whether "more emphasis on the development of technology" would be a good thing, from the [World Values Survey](https://www.worldvaluessurvey.org/) and [European Values Study](https://europeanvaluesstudy.eu/), 1981–2022. The second rates whether the world is better off because of science and technology, asked since 2005. The third is the [World Risk Poll](https://wrp.lrfoundation.org.uk/) question asking whether AI will mostly help or mostly harm, 2019 and 2021. Life satisfaction, from the same respondents who answered the technology question, serves as a comparison: an effect specific to technology should show up for the technology questions and not for life satisfaction.

A respondent is included only if the measure covers at least 90% of the years of their life. TFP data start in 1955, so the TFP sample is smaller: 267,000 respondents in 86 countries for the technology question, against 368,000 in 94 countries for the adoption index and 381,000 in 111 countries for life expectancy. Each measure is compared with lifetime GDP growth on its own sample.

The design, including which estimates would be the headline results and what would count as support, was written down before any of these regressions were run. It is in `PLAN_tech_change.md` in the repository.

## Results

[![Coefficient plot of technological change experience on technology attitudes](/assets/images/growthtech_fig6_tech_change_coefficients.png)](/assets/images/growthtech_fig6_tech_change_coefficients.png)

*Standardized coefficients with 95% confidence intervals, standard errors clustered by country. Each block is estimated on one sample: GDP growth (grey) is the measure from the previous post, re-estimated on the sample for which the measure below it is available. "Controlling for" rows include both measures in the same regression. Open circles weight every year of life equally; filled squares weight recent years more. Life satisfaction is estimated on respondents who answered the technology question.*

**TFP growth.** For the technology question, the coefficient is −0.017 (standard error 0.011) with equal weights and −0.025 (0.012) with recent years weighted more. The second is just significant at the 5% level. In percentage points, an extra percentage point of lifetime TFP growth is associated with 0.6 percentage points less agreement, with a 95% confidence interval from −1.4 to +0.2. For the science and AI questions, the TFP coefficients range from −0.009 to +0.010 and none is significant.

When TFP growth and factor accumulation enter the same regression, factor accumulation is the one with the positive coefficient: +0.015 (0.013) with equal weights and +0.038 (0.015) with recent years weighted more, against −0.011 and −0.021 for TFP. The TFP coefficient moves to roughly zero when the 9 oil exporters in the sample are dropped (+0.003 and −0.007), which is consistent with oil price swings contributing to measured TFP there. The positive coefficient on factor accumulation does not change (+0.012 and +0.038).

**Technology adoption.** The coefficients are positive but not statistically significant. For the technology question, the coefficient is +0.031 (0.019) with equal weights and +0.022 (0.016) with recent years weighted more. In percentage points, the difference between the Korean and American born in 1950 (0.65 index points a year) is associated with 1.5 percentage points more agreement, with a 95% confidence interval of −0.3 to +3.3. For the science and technology question the coefficients are +0.027 and +0.026. Adding GDP growth as a control makes little difference to the technology question (+0.032 and +0.023) and raises the science and technology coefficients slightly (+0.034 and +0.032, p = 0.09 and 0.07). For AI, the coefficients are +0.017 and −0.006.

Life satisfaction responds about as much as the technology questions: +0.025 with equal weights and +0.011 with recent years weighted more. The positive coefficients are therefore not specific to technology.

Of the three technologies, electricity has the largest coefficient on its own for the technology question (+0.026, standard error 0.010, with equal weights). Telephones give +0.023 (0.013) and internet −0.022 (0.018). The result depends on how the telephone component is measured: without the cap at one subscription per person, which lets countries with many mobile subscriptions per person keep rising, the index coefficient falls to +0.004.

**Life expectancy.** Gains in life expectancy have no relationship with any of the outcomes, and the estimates are precise. For the science and technology question, the coefficient is −0.003 (0.006) with equal weights and +0.004 (0.011) with recent years weighted more. For the technology question, it is −0.001 (0.006) and −0.014 (0.010).

## Falsification test and robustness

In the previous post, growth in the 10 years before a respondent's birth predicted their attitude towards technology, which it should not. The same test for the new measures passes. TFP growth, adoption and life expectancy gains in the 10 years before birth have coefficients of +0.004 (0.005), +0.006 (0.004) and +0.003 (0.003) for the technology question. On the same samples, pre-birth GDP growth again fails: +0.012 (0.005) on the adoption sample and +0.012 (0.004) on the life expectancy sample.

Restricting to surveys from 2005 on, when the internet and mobile phones had begun to spread, the adoption coefficient for the technology question is +0.040 (0.023) with equal weights and +0.029 (0.016) with recent years weighted more. Counting a TFP respondent as covered if TFP data cover 90% of the years since 1955, rather than 90% of their life, adds 82,000 older respondents and gives −0.013 (0.010) and −0.014 (0.014). Alternative ways of scaling electricity in the adoption index give +0.021 to +0.027 with equal weights. A version built from six technologies in the CHAT dataset (electricity, telephones, cars, televisions, radios and tractors), which mostly ends around 2000, gives +0.022 (0.011) and −0.006 (0.016).

Across the 48 secondary estimates, 2 are significant at the 5% level, about the number expected by chance.

## Reproducing this analysis

The code is in the [growth-experience-technology](https://github.com/mattsclancy/growth-experience-technology) repository, alongside the code for the previous post. The pre-specified design and a log of every change made to it are in `PLAN_tech_change.md`.

### Data

| File | Source |
|------|--------|
| `data/raw/pwt/` | [Penn World Table 11.0](https://doi.org/10.34894/FABVLR), CC BY 4.0 |
| `data/raw/wdi/` | World Bank [World Development Indicators](https://data.worldbank.org/): internet users, mobile and fixed telephone subscriptions, electricity use and access, CC BY 4.0 |
| `data/raw/chat/` | [CHAT dataset](https://www.nber.org/papers/w15319) (Comin and Hobijn 2009), via the [DataHub mirror](https://datahub.io/technology/historical-adoption-of-technology), ODC-PDDL |
| `data/raw/wpp/` | [UN World Population Prospects 2024](https://population.un.org/wpp/), demographic indicators |

All four are downloaded by `00_download.py`. The survey and growth data are as in the [previous post](https://mattsclancy.github.io/2026/12/13/growth-experience-technology-optimism.html#reproducing-this-analysis).

### Running

After the steps for the previous post:

```
python 02b_tech_proxies.py        # country-year TFP, adoption index and life expectancy series
python 03b_tech_experience.py     # lifetime experience of each measure
python 07_proxy_correlations.py   # correlations with GDP growth
python 08_tech_change_regress.py  # regressions -> output/tech_change_results.csv
python 09_tech_change_figures.py  # charts
```

### Citation

Clancy, Matt. 2026. "Does living through technological change make people more optimistic about technology?" December 23, 2026. https://mattsclancy.github.io/2026/12/23/technological-change-experience-optimism.html

*Related: [Does living through fast growth make people more optimistic about technology?](https://mattsclancy.github.io/2026/12/13/growth-experience-technology-optimism.html) is the post this one follows up, using lifetime GDP per capita growth.*

*Related: [How fast do economies 100 years behind the frontier grow?](https://mattsclancy.github.io/2026/11/29/catch-up-growth-rates.html) uses the Penn World Table to document the catch-up growth episodes, such as South Korea's, that produce the fastest technology adoption in the index used here.*
