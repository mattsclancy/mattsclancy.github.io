---
layout: post
title: "How fast do economies 100 years behind the frontier grow?"
subtitle: "Growth rates of countries with less than 1/7 of US GDP per capita, 1951–2023, from the Penn World Table"
date: 2026-11-29
categories: [data, economics, growth]
---

*Drafted by Claude Code from an analysis I directed and reviewed.*

Since 1950, only one country starting 100 or more years behind the US has packed a century of growth into a decade: Equatorial Guinea, after it struck oil. The fastest other cases, China and Botswana, took 22 and 23 years to achieve a century of growth. The fastest decade of growth to new highs was Botswana's from 1965 to 1975, at 10.9% per year, about 52 years of frontier growth. This excludes Myanmar, whose official figures are thought to be overstated. Across all countries 100 years behind, the top 10% of decades grew faster than 6.0% per year, or about 29 years of frontier growth per decade. The top 10% of individual years grew faster than 8.0%.

AI forecasts are often framed as "a century of progress in a decade." One way to judge whether that is possible is to look at economies that already had a century of progress available to them: countries so far behind the frontier that a hundred years of the frontier's technology was there to adopt. If AI opens a gap like that between what the US economy does and what it could do, these countries' growth rates show how fast such a gap has closed in the past.

## Data

GDP and population come from the [Penn World Table, version 11.0](https://www.rug.nl/ggdc/productivity/pwt/) (Feenstra, Inklaar and Timmer 2015), covering 185 countries from 1950 to 2023. Countries with fewer than 1 million people in 2023 are dropped, which removes island microstates like Aruba and the British Virgin Islands.

## What "100 years behind" means

US GDP per capita grew at 2.0% per year over 1950–2023 in these data, and I use that as the frontier growth rate. At 2.0%, a century of growth multiplies GDP per capita by 1.02<sup>100</sup> ≈ 7.2. A country is therefore 100 years behind the US when its GDP per capita is below about one-seventh (13.8%) of the US level in the same year. In general, a country's distance from the frontier in years is ln(US / country) / ln(1.02). A country at 25% of US GDP per capita is 70 years behind, and one at 5% is 151 years behind.

A "century of progress in a decade" therefore means growing 7.2-fold in ten years, which requires 21.9% growth per year for ten consecutive years. US growth has been slower since 1973, at 1.7% per year, and the last section shows how the results change at that rate.

Growth rates use real GDP at constant national prices (`rgdpna`) divided by population. The Penn World Table recommends this series for comparing a country with itself over time. Distance from the frontier uses output-side real GDP at current PPPs (`cgdpo`) per person, divided by the US value in the same year. This is the series it recommends for comparing countries with each other in a given year.

## Where sustained catch-up growth started

To check the cutoff, I found every country with a 20-year window in which real GDP per capita grew at a compound rate of at least 7% per year. Sixteen countries qualify. For each, the chart shows the qualifying window that started furthest behind the US, converted to years behind.

[![Years behind the US at the start of each 20-year run of 7%+ growth](/assets/images/catchup_fig1_episode_starts.png)](/assets/images/catchup_fig1_episode_starts.png)

*Each dot marks how many years behind the US (at 2.0% annual frontier growth) a country was at the start of its 20-year window of at least 7% annual per capita growth. Where a country has several qualifying windows, the one starting furthest behind is shown. Orange marks recoveries of output lost to war or the collapse of the Soviet Union; red marks oil. Source: Penn World Table 11.0.*

Fifteen of the sixteen started a qualifying run at least 100 years behind. The exception is Japan, 88 years behind in 1950, whose early-1950s growth includes recovery from the war. Singapore started 104 years behind, Taiwan 108, South Korea 134 and China 187. Counting every qualifying 20-year window rather than every country, 82% started at least 100 years behind.

Not every case is technology catch-up. Six (Armenia, Azerbaijan, Bosnia and Herzegovina, Georgia, Liberia and Rwanda) are recoveries from war or the post-Soviet collapse, in which output was regaining a level it had already reached. Equatorial Guinea's growth came from offshore oil discovered in the mid-1990s, and Botswana's rested heavily on diamond mining, which began in 1971. The Mali and Myanmar series should be read with caution. Mali's per capita GDP rises 34% in 1995 alone, and Myanmar's official national accounts from this period are widely thought to be overstated.

## Annual growth among countries 100 years behind

The 100-years-behind group is every country-year where GDP per capita in the previous year was below one-seventh of the US. That gives 4,329 country-years from 99 countries between 1951 and 2023. A country can leave the group: South Korea's last year in it is 1974, and China's is 2007.

[![Histogram of annual GDP per capita growth for countries at least 100 years behind the US](/assets/images/catchup_fig2_annual_hist.png)](/assets/images/catchup_fig2_annual_hist.png)

*Distribution of annual real GDP per capita growth for country-years at least 100 years behind the US (below 1/7.2 of US GDP per capita) in the prior year, 1951–2023. Years with growth below −20% or above 30% are counted in the end bins. Dashed lines mark percentiles. The orange line is the US compound average for 1950–2023. Source: Penn World Table 11.0.*

The median year saw 2.1% growth, about the same as the US average, and the standard deviation is 6.8 percentage points. A quarter of country-years grew faster than 4.8%, a tenth faster than 8.0%, a twentieth faster than 10.7%, and one in a hundred faster than 19.3%. Growth of at least 21.9%, the rate a century in a decade requires, occurred in 34 of the 4,329 country-years (0.8%).

The famous catch-up cases grew at around the 90th percentile in a typical year, not at the extreme. South Korea's median growth from 1964 to 1983 was 7.5%, at the 89th percentile of this distribution, and 45% of its years were above the 90th percentile. Taiwan from 1958 to 1977 had a median of 7.1%, at the 87th percentile. China from 1991 to 2010 had a median of 9.2%, at the 93rd percentile, with 75% of years above the 90th.

Much of the far right tail is the same kind of rebound shown in orange in the first chart, plus oil windfalls. Restricting the sample to years where the country began at its highest GDP per capita to date leaves 1,656 country-years. This excludes recoveries, but it also excludes the years of decline that precede them. The 90th and 95th percentiles rise slightly, to 8.4% and 11.3%. The 99th percentile falls to 18.0%.

## Sustained growth

A year at the 90th percentile and a decade at the 90th percentile are different things. Annual growth includes harvests, commodity prices and recoveries that reverse within a year or two. So a country's average over a decade is pulled toward the middle even if it had many exceptional years. South Korea's 1965–1985 run averaged 7.7% per year. As a single year's growth, 7.7% would rank at the 89th percentile of the annual distribution above. As a 20-year average it ranks at the 97th percentile of 20-year windows. Roughly one year in nine exceeds that rate, but only about one 20-year window in thirty-six.

The chart below repeats the exercise for 10-year and 20-year compound growth rates. A window is included if the country was at least 100 years behind in the window's first year. Windows overlap, so a country with 40 years of data contributes 31 overlapping 10-year windows.

[![Histograms of 10-year and 20-year compound growth for countries starting at least 100 years behind the US](/assets/images/catchup_fig3_sustained_hist.png)](/assets/images/catchup_fig3_sustained_hist.png)

*Distribution of 10-year (left, 3,811 windows from 98 countries) and 20-year (right, 3,164 windows from 97 countries) compound annual growth in real GDP per capita, for windows starting at least 100 years behind the US. Values below −6% or above 12% are counted in the end bins. Source: Penn World Table 11.0.*

The table collects the growth rate at each percentile for each horizon. The fifth column converts the 10-year rate into years of frontier growth. A decade at 6.0% per year multiplies GDP per capita by 1.79, which would take 29 years at 2.0%.

| Percentile | Annual | Annual, new highs only | 10-year CAGR | Frontier-years per decade | 20-year CAGR |
|---|---|---|---|---|---|
| Median | 2.1% | 3.4% | 1.9% | 9 | 1.8% |
| Top 25% | 4.8% | 5.6% | 3.8% | 19 | 3.4% |
| Top 10% | 8.0% | 8.4% | 6.0% | 29 | 5.3% |
| Top 5% | 10.7% | 11.3% | 7.4% | 36 | 6.5% |
| Top 1% | 19.3% | 18.0% | 10.5% | 50 | 8.8% |

*All columns use real GDP per capita growth, Penn World Table 11.0. "New highs only" drops years that started below the country's prior peak GDP per capita. "Frontier-years per decade" is 10 × ln(1 + g) / ln(1.02), where g is the 10-year CAGR.*

Each row gives the growth rate the US would have if it performed at that percentile of this group. At the 90th percentile, that is 8.0% in a single year, 6.0% per year over a decade, or 5.3% per year over twenty years. A decade at the 90th percentile delivers about 29 years of frontier progress, and a decade at the 99th percentile about 50.

## How long a century of growth took

The most direct test is to ask how long countries that started at least 100 years behind took to grow 7.2-fold. Of the 99 countries in the group, 17 did so between 1950 and 2023. For each, the chart shows the shortest span over which it happened, starting from a year when the country was at least 100 years behind.

[![Fastest century of growth in GDP per capita by countries starting at least 100 years behind the US](/assets/images/catchup_fig4_century_of_growth.png)](/assets/images/catchup_fig4_century_of_growth.png)

*Shortest number of years in which each country's real GDP per capita grew 7.2-fold (one century of growth at 2.0% per year), starting from a year in which it was at least 100 years behind the US. Only the 17 countries that achieved this within 1950–2023 are shown. Source: Penn World Table 11.0.*

Equatorial Guinea did it in 9 years, from 1995 to 2004, as offshore oil production began. The next fastest were China at 22 years (1990–2012) and Botswana at 23 (1966–1989), followed by South Korea at 26 (1965–1991) and Taiwan at 27 (1962–1989). Only four 10-year windows in the whole sample reached the 21.9% annual rate that a century of growth in a decade requires, and all four are Equatorial Guinea's.

Excluding Equatorial Guinea, the fastest decades in the sample were Bosnia and Herzegovina's from 1992 (14.5% per year) and Azerbaijan's from 1999 (14.3%). The first is a post-war recovery; the second is a post-Soviet recovery combined with an oil boom. Each amounts to about 68 years of frontier growth. Among countries growing to new highs, Myanmar's decade from 1999 was fastest on paper, at 11.5% per year. Next came Botswana's from 1965, at 10.9% per year or about 52 years of frontier growth, and China's from 2001, at 10.0% per year or about 48 years.

## Robustness to the cutoff

The chart below recomputes the annual percentiles for cutoffs from 25 to 150 years behind. These correspond to GDP per capita between 61% and 5% of the US level.

[![Percentiles of annual growth across years-behind cutoffs](/assets/images/catchup_fig5_cutoff_sensitivity.png)](/assets/images/catchup_fig5_cutoff_sensitivity.png)

*75th, 90th, 95th and 99th percentiles of annual real GDP per capita growth among country-years at least the given number of years behind the US. The dashed line marks the 100-year cutoff used above. Source: Penn World Table 11.0.*

The 90th percentile stays between 8.0% and 8.2% across the whole range, the 95th between 10.2% and 11.1%, and the 75th between 4.6% and 5.1%. The 99th percentile is the most sensitive, ranging from 16.8% to 19.3%, with its lowest value at the 25-year cutoff. Dropping the observations the Penn World Table flags as price-level outliers changes no percentile by more than 0.5 percentage points.

The frontier growth rate matters more than the cutoff, because it sets the size of a "century." US per capita growth since 1973 has been 1.7% per year rather than 2.0%. At 1.7%, a century of growth is a 5.4-fold increase, 100 years behind means below 18.5% of US GDP per capita, and a century in a decade requires 18.4% growth per year. The annual percentiles are essentially unchanged: the 90th is 8.1% and the 99th 19.2%. Because a century is now smaller, the same decade of growth counts for more of one. The top 10% of decades deliver about 34 years of frontier growth instead of 29, and the top 1% about 56 instead of 50. Only Equatorial Guinea's 10-year windows reach 18.4% per year. Excluding oil, the fastest century of growth took 16 years in Bosnia and Herzegovina (1992–2008, a post-war recovery) and 19 years in Botswana (1970–1989) and China (1990–2009).

*Related: [Is the Industrial Revolution a good precedent for explosive economic growth today?](https://mattsclancy.github.io/2026/07/27/industrial-revolution-growth.html) compares the Industrial Revolution's growth acceleration with the modern distribution of annual growth rates.*

## Reproducing this analysis

The full code and data are in the [catch-up-growth-rates](https://github.com/mattsclancy/catch-up-growth-rates) repository.

### Data

| File | Source |
|------|--------|
| `pwt110.xlsx` | Penn World Table 11.0, sheet "Data" |

### Dependencies

```
pip install pandas numpy matplotlib openpyxl
```

Python 3.9+.

### Generating the charts

```
python3 analysis.py
```

The script saves the charts and five tables (`catchup_episodes.csv`, `century_of_growth.csv`, `percentile_table.csv`, `sensitivity_cutoff.csv`, `alt_frontier_rate.csv`) to `output/`. Its parameters are set at the top: the 2.0% frontier growth rate (and the 1.7% alternative), the 100-year cutoff, the 7% / 20-year episode definition and the 1 million population floor.

### Citation

Clancy, Matt. 2026. "How fast do economies 100 years behind the frontier grow?" November 29, 2026. https://mattsclancy.github.io/2026/11/29/catch-up-growth-rates.html

Data: Feenstra, Robert C., Robert Inklaar and Marcel P. Timmer (2015), "The Next Generation of the Penn World Table," *American Economic Review*, 105(10), 3150–3182.

*Related: [Does living through fast growth make people more optimistic about technology?](https://mattsclancy.github.io/2026/12/13/growth-experience-technology-optimism.html) asks whether people who lived through catch-up growth like South Korea's and China's are more positive about technology than generations that did not, and rules out large effects while leaving small ones possible.*

*Related: [Should we track AI's impact with energy and industrial output instead of GDP?](https://mattsclancy.github.io/2026/12/29/non-gdp-growth-measures.html) repeats the far-from-frontier growth comparison for energy, electricity and industrial output, finding fast years several times more common than for GDP but no century-in-a-decade growth outside resource booms.*
