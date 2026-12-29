---
layout: post
title: "Should we track AI's impact with energy and industrial output instead of GDP?"
subtitle: "Energy, electricity and industrial value added compared with GDP as proxies for wellbeing and as measures of fast growth, 1950–2024"
date: 2026-12-29
categories: [data, economics, growth]
---

*Drafted by Claude Code from an analysis I directed and reviewed.*

Across countries, energy use, electricity consumption and industrial value added per person are about as closely tied to life satisfaction, life expectancy and literacy as GDP per person is. Among rich countries the physical measures fall away: life satisfaction still rises with GDP, but energy and electricity add no information about it once GDP is known. Over the long run they have also stopped moving with GDP in rich countries. Above roughly $40,000 per person, a decade of faster GDP growth comes with no extra growth in energy or electricity use. Fast growth is more common on the physical measures than on GDP, especially in countries far behind the frontier. But over a decade, nothing outside oil booms and diamond mining has reached the 21.9% per year that a "century of progress in a decade" requires.

## The case for looking beyond GDP

Suppose AI leads to an industrial explosion. Robots become ubiquitous, factories build factories, and the economy reorganizes around automated production. Labour markets, national security and much else are transformed. GDP adds up output at market prices. If the things this economy makes become very cheap, which is what rapid productivity growth tends to do, they get a small weight in GDP even if they are everywhere. This is the Baumol argument: as the fast-growing sectors' prices fall, aggregate growth comes to be dominated by the sectors that are not growing quickly. The world could be utterly transformed while measured GDP growth stays unremarkable.

If that is the worry, a natural response is to track things that are measured in physical units rather than prices. This post looks at three:

- **Primary energy consumption per person**, in kilowatt-hours, from [Our World in Data's energy dataset](https://github.com/owid/energy-data). This is all the energy a country uses before conversion: coal, oil and gas burned, plus nuclear and renewable electricity converted at an equivalent fossil-fuel input. It does not include traditional biomass such as firewood, which understates energy use in the poorest countries.
- **Electricity consumption per person**, also from Our World in Data. This is domestic generation plus net imports. I use consumption rather than generation, because generation treats a switch from imported to domestic power as growth. When Botswana commissioned a large coal plant in 2013, its generation rose more than sixfold over two years while its consumption rose by about 10%. Consumption is available for most countries from 2000.
- **Industrial value added per person**, from the World Bank's World Development Indicators, in constant 2015 US dollars. This is manufacturing, mining, construction and utilities.

The third is not a physical measure, and it matters how it differs from the other two. Industrial value added is a component of GDP, valued at prices and deflated the same way. A shift in the economy towards services does not shrink it, because its volume grows at its own rate. But it is built by weighting sub-sectors by price, so the Baumol problem still applies inside industry: if semiconductors become 100 times cheaper while screws do not, semiconductors' weight in industrial output falls. What industrial value added escapes is the drag from services, where productivity grows slowest. It sits between GDP and the physical measures.

GDP comes from the [Penn World Table 11.0](https://www.rug.nl/ggdc/productivity/pwt/). Levels compare countries at current PPPs (`cgdpo`) and growth uses constant national prices (`rgdpna`), per person in both cases. Countries with fewer than one million people are excluded.

## Do these measures track things we care about?

We don't intrinsically care about energy production or industrial output, or even GDP. We only care about them as proxies for other things. So if energy or industrial output change radically without showing up in GDP, would that matter for people's lives? I compared all four measures with four indicators of wellbeing:

- life satisfaction (the World Happiness Report's 0–10 ladder);
- adult literacy;
- annual hours worked per worker;
- life expectancy at birth.

All data come via [Our World in Data](https://ourworldindata.org). Each measure is in logs.

[![Correlations of wellbeing measures with GDP, energy, electricity and industrial output](/assets/images/nongdp_fig9_wellbeing_summary.png)](/assets/images/nongdp_fig9_wellbeing_summary.png)

*Top left: correlation across countries around 2019 between each measure (log, per person) and each wellbeing indicator. Top right: the same, after removing the part of both that is predicted by log GDP per person. Bottom left: correlation between the change in each wellbeing indicator and the change in each log measure, early 2000s to late 2010s (life satisfaction 2011–13 to 2021–23). Bottom right: the same, after removing the part predicted by GDP growth. Sources: Penn World Table 11.0, Our World in Data, World Bank.*

Across all countries, the four measures are almost interchangeable as correlates of wellbeing:

- **Life satisfaction:** correlation of 0.81 with GDP, 0.76 with energy and electricity, and 0.82 with industrial value added.
- **Life expectancy:** 0.88 with GDP and with electricity, 0.85 with energy, and 0.82 with industrial value added.
- **Literacy:** 0.71 to 0.82 across the four measures.

Hours worked is the exception. Its relationship with income is an inverted U: hours per worker rise with income among the poorest countries and fall among richer ones. A single correlation summarises that poorly.

The top-right panel asks whether each physical measure carries information that GDP does not. For two countries with the same GDP per person, does the one that uses more electricity have higher life satisfaction or longer lives? Electricity is the only measure that adds much. Its partial correlation is 0.46 with literacy and 0.32 with life expectancy. A plausible reason is that electricity tracks infrastructure that reaches most of the population, such as grids, clinics and schools, while GDP per person can be high when income is concentrated. Energy adds little. Industrial value added carries a negative partial correlation with life expectancy (−0.23), probably because oil and mining economies count as industrial.

Changes are far noisier than levels. Between the early 2000s and late 2010s, the correlation between GDP growth and the change in life satisfaction was 0.31. The figure was 0.25 for life expectancy and about zero for literacy. Energy and electricity growth do about as well, and none of the partial correlations exceeds 0.35.

### Rich countries

So these alternative proxies are about as good as GDP, in terms of a proxy for the things we care about. If we think transformative AI might change them more dramatically than GDP, maybe we should track them instead of GDP? But the case for physical measures rests on what happens at the frontier, so the comparison that matters is among rich countries. The chart below restricts the sample to the 36 countries with GDP per person above $30,000 in 2019 (2021 PPP dollars).

I exclude six countries where GDP per person is a poor guide to residents' income:

- the Gulf oil exporters, whose GDP largely reflects oil rents and whose populations are largely migrant workers;
- Ireland, whose GDP is inflated by multinational profit-shifting;
- Singapore and Hong Kong, city-states with a large gap between GDP and household income.

This choice favours GDP somewhat. The appendix shows the results with only the Gulf states excluded, and the conclusions are the same.

[![Rich countries: how each measure tracks wellbeing](/assets/images/nongdp_fig11_rich_summary.png)](/assets/images/nongdp_fig11_rich_summary.png)

*Countries with GDP per person of at least $30,000 (2021 PPP) in 2019, excluding the Gulf oil exporters, Ireland, Singapore and Hong Kong (36 countries). Panels as in the previous chart; the rightmost panel also holds fixed the starting level of the outcome and of GDP. Bars are 95% intervals from resampling countries. Sources: as above.*

Among these countries, GDP's correlation with life satisfaction is 0.81. Energy's and electricity's are both 0.56, and holding GDP fixed, neither adds any information (partial correlations of 0.03 and 0.00). For life expectancy, GDP's correlation is 0.62, energy's 0.34 and electricity's 0.48, again with no added information. Hours worked shows the familiar pattern: richer countries work fewer hours per worker (−0.60), while energy and electricity are essentially unrelated to hours (−0.14 and −0.18).

Industrial value added tracks life satisfaction about as well as GDP does (0.80). Much of that is a price effect rather than an industrial one. Industrial value added is measured at market exchange rates. Among rich countries, the gap between market-exchange-rate and PPP measures mostly reflects price levels, which are highest in the Nordic countries and Switzerland, and those countries also report the highest life satisfaction. GDP measured at market exchange rates correlates with life satisfaction at 0.74, against 0.64 for PPP GDP (in the sample that excludes only the Gulf states). Holding market-exchange-rate GDP fixed, industrial value added's partial correlation falls from 0.56 to 0.37.

These correlations fall as the sample is restricted further. Among the 22 countries above $40,000, GDP's correlation with life satisfaction is 0.52 and energy's and electricity's are 0.26 and 0.28. The drop in GDP's correlation should not be read as the link between income and life satisfaction breaking down. Within a narrow income band, income varies too little to show up against everything else that differs between countries.

The slope gives a cleaner reading than the correlation. Across all countries, life satisfaction rises by 0.75 points for each log point of GDP per person (a log point is roughly a 2.7-fold difference). Among the 22 countries above $40,000 the slope is 1.41, with a 95% interval of 0.62 to 2.61. That is consistent with Stevenson and Wolfers' finding that the relationship does not flatten at high incomes.

Life expectancy is different: above $40,000 it is unrelated to GDP (−0.05), and to energy, electricity and industrial value added as well.

The picture for changes is noisier still. Among rich countries, the raw correlation between energy or electricity growth and life-expectancy gains is about 0.6. Much of that is catch-up: Eastern Europe and South Korea had both rising energy use and large gains in life expectancy. Holding GDP growth and starting levels fixed, most of these correlations are indistinguishable from zero. The exceptions are fragile. The electricity–life expectancy correlation falls from 0.3–0.5, depending on the income cutoff, to about 0.1 if South Korea alone is dropped. The energy–life expectancy correlation falls from 0.51 to 0.28 without the former communist countries.

So the physical measures track wellbeing about as well as GDP across the whole range of countries, but less well among rich countries, where most of the transformation in an AI-driven industrial explosion would presumably begin.

## Could the physical measures surge while GDP does not?

The case for tracking physical measures is that they could register large changes that GDP misses. How tightly have they moved with GDP historically?

[![GDP per capita vs energy, electricity and industrial output, 2019](/assets/images/nongdp_fig1_levels_2019.png)](/assets/images/nongdp_fig1_levels_2019.png)

*Each point is a country in 2019. Both axes are log scales. Red line: least-squares fit. Venezuela is excluded because the Penn World Table flags its 2019 price level as unreliable. Sources: Penn World Table 11.0, Our World in Data, World Bank.*

In levels, all three measures are tightly linked to GDP across countries. The correlations are 0.95 for energy, 0.94 for electricity and 0.96 for industrial value added. Each rises somewhat faster than GDP, with an elasticity of about 1.2.

Growth is much less tightly linked. Year to year, the correlation between growth in GDP per person and growth in energy use per person is 0.10, and 0.28 for electricity. Some of that is likely measurement noise. Annual energy growth shows no persistence from one year to the next (autocorrelation −0.01), while GDP growth does (0.28). Over 10-year windows the correlations rise to 0.54 for energy, 0.42 for electricity and 0.80 for industrial value added.

The relationship also changes with income.

[![How tightly each measure tracks GDP, by income level](/assets/images/nongdp_fig7_nonlinearity.png)](/assets/images/nongdp_fig7_nonlinearity.png)

*Top row: slope of each measure on GDP per person within bands of GDP per person (2021 PPP), with 95% intervals from resampling countries. "Levels, across countries" pools 1990–2019 and removes year averages. "Levels, within country over time" removes each country's average. 10-year growth uses windows starting every five years; annual growth is limited to ±30%. Bottom row: the corresponding correlations, which are mechanically lower within narrow bands. Sources: as above.*

Energy and electricity separate from GDP at high incomes, but only over the long run:

- **Long run:** among countries below $2,500 per person, a 1% faster decade of GDP growth comes with about 0.9% faster growth in energy use. Above $40,000 the slope is zero, and the same holds for electricity. Within rich countries over time, energy use no longer rises with GDP.
- **Short run:** annual movements still go together. The slope of annual energy growth on GDP growth is about 0.4 even among the richest countries, so recessions and booms still move energy use.
- **Industrial value added** shows none of this: its slope is between 0.8 and 1.3 at every income level and horizon.

There is a caveat. Most of the rich-country observations are from the 2000s and 2010s, a period of efficiency gains, heavy industry moving offshore and growth in renewable electricity. Some of what looks like an effect of income may be an effect of the period.

The decoupling has gone in one direction. Among rich countries (above $30,000, again excluding the Gulf, Ireland, Singapore and Hong Kong, and also Equatorial Guinea), median energy use per person fell by 0.6% a year per decade, while GDP per person grew by about 1.1%. No rich-country decade saw energy use or industrial value added grow more than 2 percentage points a year faster than GDP. For electricity, 2.3% of decades did, and none grew 5 points faster. The historical record has rich countries growing without more energy. It has almost no cases of energy surging while GDP stood still.

So it is possible for these measures to move independently of GDP in rich countries, because they already do. But there is no historical case of a rich country in which they surged while GDP did not.

## Fast growth on physical measures

In [How fast can a rich country grow?](https://mattsclancy.substack.com/p/how-fast-can-a-rich-country-grow), I argued that even if AI and robots could do everything humans do more cheaply, they would be rolled out slowly. Adoption is held back by coordination problems, trust, regulation and bottlenecks in the tasks that remain unautomated, so a rich country's per capita growth would rise to something like 4–8% a year for a few decades, not to explosive rates. One line of evidence I leaned on was the growth of countries far behind the technological frontier, which have the most room for fast growth. In [an earlier post on this blog](https://mattsclancy.github.io/2026/11/29/catch-up-growth-rates.html), I defined these as countries at least 100 years behind the US: GDP per person below one-seventh of the US level, using the US growth rate of 2.0% a year over 1950–2023. The 95th percentile of their decades grew at 7.4% a year in GDP per person, and of their 20-year spans at 6.5%. Only Equatorial Guinea, after it found oil, grew at the 21.9% a year needed to fit a century of frontier growth into a decade. That evidence is all in GDP. If the physical measures grew much faster in the same countries, the GDP record might understate how fast an economy can physically transform.

Do the physical measures show faster growth? The chart below shows how often per-person growth exceeds a given rate, for all four measures, for all countries and for countries at least 100 years behind the US.

[![How often does per capita growth exceed a given rate?](/assets/images/nongdp_fig6_exceedance.png)](/assets/images/nongdp_fig6_exceedance.png)

*Share of country-years (left) or overlapping 10-year windows (right) in which per-person growth was at least the rate on the horizontal axis. Log vertical scale. Solid lines: all countries. Dashed lines: country-years or windows that began at least 100 years behind the US (GDP per person below 13.8% of the US level, Penn World Table). The dotted lines mark 30% (left) and 21.9% (right), the 10-year rate that a century of growth at 2% a year in a decade requires. Electricity consumption begins in 2000 for most countries. Sources: Penn World Table 11.0, Our World in Data, World Bank.*

Fast years are much more common on the physical measures. Among countries 100 years behind the frontier:

| Annual growth, ≥100 years behind | 90th percentile | 99th percentile | Share of years ≥30% |
|---|---|---|---|
| GDP | 8.0% | 19.3% | 0.4% |
| Primary energy | 13.9% | 53.4% | 2.6% |
| Electricity consumption | 13.2% | 43.0% | 2.1% |
| Industrial value added | 12.3% | 39.0% | 1.5% |

Distance from the frontier matters more for the physical measures than for GDP. Restricting to countries 100 years behind raises GDP's 90th percentile from 7.6% to 8.0%. Electricity's rises from 9.1% to 13.2%.

Part of the annual tail is measurement. The largest annual jumps come from countries starting from almost nothing, such as Oman's energy use before oil, and from rebounds after war and collapse. Counting only years in which a country was at a new high, the share of years above 30% growth falls to about 1.2–1.3% for each physical measure. For GDP it stays at 0.4%.

Over a decade, the gap narrows:

| 10-year growth, starting ≥100 years behind | Median | 90th percentile | 95th percentile | 99th percentile | Windows at ≥21.9%/yr |
|---|---|---|---|---|---|
| GDP | 1.9% | 6.0% | 7.4% | 10.5% | 4 (all Equatorial Guinea) |
| Primary energy | 2.1% | 7.2% | 9.2% | 14.7% | 8 (all Equatorial Guinea) |
| Electricity consumption | 3.2% | 8.9% | 10.7% | 16.9% | 0 |
| Industrial value added | 2.4% | 8.5% | 10.9% | 15.8% | 8 (Botswana, windows starting 1961–68; Myanmar, 2000) |

At the 95th percentile, the benchmark I used for a country that absorbs technology unusually well, a decade of physical growth runs at 9–11% a year against 7.4% for GDP. Decades of growth above 10% a year are several times more common on the physical measures. Among countries far behind the frontier, 6–7% of 10-year windows reach that rate for electricity and industrial value added, against about 1% for GDP. But a century in a decade still requires the same 21.9% a year, and the record is nearly identical to GDP's. On energy it is again only Equatorial Guinea. On industrial value added it is Botswana's diamond mines in the 1960s and Myanmar's official statistics, which are widely thought to be overstated. The fastest decade of electricity growth among countries far behind the frontier is Cambodia's from 2005 to 2015, at 19.0% a year. Laos and Guinea follow at about 17–18%, during grid build-out from very low starting points.

## Conclusion

GDP is still the measure I would track. The physical measures are about as good as GDP at tracking wellbeing across the full range of countries. Among rich countries they are worse, and they add no information about wellbeing once GDP is known. Rich countries have long since stopped increasing energy use as GDP grows, and history offers no case of a rich country whose energy or electricity use surged while GDP stood still. Measured over decades, even countries with the most room for catch-up have never grown energy, electricity or industrial output at a century-in-a-decade pace outside of resource booms.

None of this rules out a world in which AI-driven production is badly underpriced in GDP. But if energy use or industrial output grew explosively while GDP did not, there is little historical evidence to tell us what that would mean for people's lives.

## Appendix: rich countries excluding only the Gulf states

[![Rich countries excluding only Gulf oil exporters](/assets/images/nongdp_figA1_rich_summary_excl_gulf_only.png)](/assets/images/nongdp_figA1_rich_summary_excl_gulf_only.png)

*As the rich-country chart above, but excluding only the Gulf oil exporters (39 countries). Ireland, Singapore and Hong Kong are included. Sources: as above.*

With Ireland, Singapore and Hong Kong included, GDP's correlation with life satisfaction falls from 0.81 to 0.64 and its correlation with hours worked becomes small (−0.18). Energy and electricity still add no significant information beyond GDP about either life satisfaction or life expectancy (all partial correlations below 0.3, with intervals spanning zero). Industrial value added's apparent advantage for life satisfaction (partial correlation 0.56) is the exchange-rate effect described above.

*Related: [How fast do economies 100 years behind the frontier grow?](https://mattsclancy.github.io/2026/11/29/catch-up-growth-rates.html) sets out the far-from-frontier definition used here and the distribution of GDP growth rates it is compared against.*

*Related: [Is the Industrial Revolution a good precedent for explosive economic growth today?](https://mattsclancy.github.io/2026/07/27/industrial-revolution-growth.html) compares the Industrial Revolution's growth acceleration with the modern distribution of annual growth rates.*

*Related: [Income and Happiness Across 156 Countries](https://mattsclancy.github.io/2026/04/22/easterlin-paradox.html) examines the cross-country and within-country relationship between GDP and life satisfaction that the wellbeing comparisons here rely on.*

## Reproducing this analysis

The full code and data are in the [non-gdp-growth-measures](https://github.com/mattsclancy/non-gdp-growth-measures) repository.

### Data

| File | Source |
|------|--------|
| `data/pwt/pwt110_subset.csv` | Penn World Table 11.0 (`rgdpna`, `cgdpo`, `pop`, `i_outlier`) |
| `data/owid/owid-energy-data.csv` | Our World in Data energy dataset (primary energy, electricity demand) |
| `data/wdi/*.json` | World Bank WDI API: industry and manufacturing value added (constant 2015 US$), population |
| `data/wellbeing/*.csv` | Our World in Data grapher exports: Cantril ladder, literacy, working hours, life expectancy |

### Dependencies

```
pip install pandas numpy matplotlib openpyxl
```

Python 3.9+.

### Generating the charts

```
python3 scatter_vs_gdp.py
python3 growth_distributions.py
python3 nonlinearity.py
python3 wellbeing.py
python3 rich_wellbeing.py
python3 robustness_checks.py
```

Charts and tables are saved to `output/`. `robustness_checks.py` prints the supplementary numbers quoted in the text: the exchange-rate comparison, life satisfaction slopes by sample, rich-country decade growth relative to GDP, and the leave-one-out sensitivity checks.
