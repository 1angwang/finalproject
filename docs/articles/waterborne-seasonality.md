# Seasonality of waterborne outbreaks

## Question and data

Do reported waterborne outbreaks have different seasonal patterns across
water exposure types? I used outbreak records for 2009 through 2023 and
compared the percentage of each exposure group by the month of earliest
reported illness onset for each outbreak.

The data are a saved copy of CDC National Outbreak Reporting System
records in this package. The original source is
<https://data.cdc.gov/api/v3/views/5xkq-dg7x/query.json>. Each row below
represents a reported outbreak, not an individual case. The original
list includes foodborne and other events as well as waterborne events.
CDC’s dataset documentation defines month and year as those of the
earliest date of reported illness onset, not the date the outbreak was
reported. The analysis uses the saved course copy rather than
downloading a new dataset. Field definitions:
<https://data.cdc.gov/d/5xkq-dg7x>.

## Selection and description

I kept records with water as the primary mode and a year from 2009 to
2023. For a clear comparison, I kept only a single known exposure
category and a valid month. Records with undetermined or multiple water
exposure categories are excluded rather than assigned to one group.

``` r

library(dplyr)
library(ggplot2)
data("waterborne", package = "finalproject")
events <- bind_rows(waterborne)
water <- subset(events, primary_mode == "Water")
water <- subset(water, as.numeric(year) >= 2009)
water <- subset(water, as.numeric(year) <= 2023)
water$month_num <- as.numeric(water$month)
nrow(water)
```

    ## [1] 1458

``` r

table(water$water_exposure, useNA = "ifany")
```

    ## 
    ##                                                Drinking water 
    ##                                                           438 
    ##                      Drinking water;Other/Environmental water 
    ##                                                            11 
    ##                  Drinking water;Recreational water -- treated 
    ##                                                            14 
    ##                             Drinking water;Undetermined water 
    ##                                                             5 
    ##                                     Other/Environmental water 
    ##                                                            96 
    ##       Other/Environmental water;Recreational water -- treated 
    ##                                                             1 
    ##                                 Recreational water -- treated 
    ##                                                           560 
    ## Recreational water -- treated;Recreational water -- untreated 
    ##                                                             1 
    ##                               Recreational water -- untreated 
    ##                                                           176 
    ##                                            Undetermined water 
    ##                                                           156

``` r

sum(!water$month_num %in% 1:12)
```

    ## [1] 0

``` r

groups <- c("Drinking water", "Other/Environmental water", "Recreational water -- treated", "Recreational water -- untreated")
selected <- subset(water, water_exposure %in% groups)
selected <- subset(selected, month_num %in% 1:12)
nrow(selected)
```

    ## [1] 1270

``` r

nrow(water) - nrow(selected)
```

    ## [1] 188

``` r

table(selected$water_exposure)
```

    ## 
    ##                  Drinking water       Other/Environmental water 
    ##                             438                              96 
    ##   Recreational water -- treated Recreational water -- untreated 
    ##                             560                             176

``` r

table(selected$year)
```

    ## 
    ## 2009 2010 2011 2012 2013 2014 2015 2016 2017 2018 2019 2020 2021 2022 2023 
    ##   49   77   67   73   68   89   77  134  103  140   99   43   68   81  102

``` r

state_counts <- table(selected$state)
state_counts <- sort(state_counts, decreasing = TRUE)
head(state_counts, 10)
```

    ## 
    ##      Florida         Ohio    Minnesota     Illinois    Wisconsin     New York 
    ##          176          119           89           75           67           62 
    ##         Utah     Michigan Pennsylvania      Georgia 
    ##           59           53           44           41

There were 1,458 water-mode outbreaks in the selected years. All had a
valid month. I excluded 188 records because their water exposure was
undetermined or listed more than one category. The remaining 1,270
included 438 drinking-water, 96 other environmental-water, 560 treated
recreational-water, and 176 untreated recreational-water outbreaks.

## Monthly patterns

I divided the monthly count by the total for each exposure group. This
makes the shapes comparable even though the group sizes are different.
The table counts outbreaks by exposure and month, and each row is
converted to percentages that sum to 100% across the year. A monthly
percentage is the share of reported outbreaks in that exposure group,
not a population risk or the share of all outbreaks in that month. Equal
percentages can therefore represent different numbers of outbreaks in
groups of different sizes. These percentages pool the selected years
rather than showing a separate curve for each year.

``` r

month_table <- table(selected$water_exposure, factor(selected$month_num, levels = 1:12))
month_fraction <- prop.table(month_table, 1)
round(month_fraction * 100, 1)
```

    ##                                  
    ##                                      1    2    3    4    5    6    7    8    9
    ##   Drinking water                   7.1  5.7  8.2  8.2  8.7 10.5 12.6  9.1 10.0
    ##   Other/Environmental water        2.1  2.1  2.1  3.1 12.5 15.6 17.7 16.7 10.4
    ##   Recreational water -- treated    4.6  4.5 10.0  7.5  6.6 13.9 19.3 16.2  6.1
    ##   Recreational water -- untreated  0.0  1.1  2.3  2.8  5.7 20.5 43.2 17.0  4.5
    ##                                  
    ##                                     10   11   12
    ##   Drinking water                   5.7  7.8  6.4
    ##   Other/Environmental water        9.4  6.2  2.1
    ##   Recreational water -- treated    3.9  2.5  4.8
    ##   Recreational water -- untreated  2.8  0.0  0.0

``` r

month_prop <- as.data.frame(month_fraction)
names(month_prop) <- c("exposure", "month", "proportion")
month_prop$month <- as.numeric(as.character(month_prop$month))
ggplot(month_prop, aes(x = month, y = proportion * 100)) +
geom_line(color = "steelblue") +
geom_point(color = "steelblue") +
facet_wrap(~ exposure, ncol = 2, labeller = label_wrap_gen(25)) +
scale_x_continuous(breaks = 1:12, labels = month.abb) +
labs(x = "Month", y = "Percent of outbreaks in group", title = "Waterborne outbreaks by month of earliest illness onset") +
theme_minimal()
```

![](waterborne-seasonality_files/figure-html/unnamed-chunk-2-1.png)

The untreated recreational-water group had the clearest summer peak:
43.2% of its outbreaks had their earliest reported illness onset in
July. July accounted for 19.3% of treated recreational-water outbreaks,
17.7% of other environmental-water outbreaks, and 12.6% of
drinking-water outbreaks. Drinking-water outbreaks were spread more
evenly over the year in this sample.

## Checking across years

The overall plot pools 15 years. I also compared the percentage in June
through August within two periods to see whether the summer pattern
appeared in both. The tables above show how records are distributed by
year and state, but they do not adjust for differences in reporting
between places.

``` r

selected$period <- ifelse(as.numeric(selected$year) <= 2015, "2009-2015", "2016-2023")
selected$summer <- ifelse(selected$month_num %in% 6:8, "June-August", "Other months")
period_table <- table(selected$water_exposure, selected$period, selected$summer)
period_table
```

    ## , ,  = June-August
    ## 
    ##                                  
    ##                                   2009-2015 2016-2023
    ##   Drinking water                         53        88
    ##   Other/Environmental water              22        26
    ##   Recreational water -- treated         143       134
    ##   Recreational water -- untreated        59        83
    ## 
    ## , ,  = Other months
    ## 
    ##                                  
    ##                                   2009-2015 2016-2023
    ##   Drinking water                         88       209
    ##   Other/Environmental water              19        29
    ##   Recreational water -- treated         103       180
    ##   Recreational water -- untreated        13        21

``` r

round(prop.table(period_table, c(1, 2)) * 100, 1)
```

    ## , ,  = June-August
    ## 
    ##                                  
    ##                                   2009-2015 2016-2023
    ##   Drinking water                       37.6      29.6
    ##   Other/Environmental water            53.7      47.3
    ##   Recreational water -- treated        58.1      42.7
    ##   Recreational water -- untreated      81.9      79.8
    ## 
    ## , ,  = Other months
    ## 
    ##                                  
    ##                                   2009-2015 2016-2023
    ##   Drinking water                       62.4      70.4
    ##   Other/Environmental water            46.3      52.7
    ##   Recreational water -- treated        41.9      57.3
    ##   Recreational water -- untreated      18.1      20.2

In 2009-2015, 59 of 72 untreated recreational-water outbreaks (81.9%)
had their earliest reported illness onset in June through August; in
2016-2023, 83 of 104 (79.8%) did. The summer concentration therefore
appears in both periods. For treated recreational water, the summer
share was 58.1% in the first period and 42.7% in the second. These are
descriptive comparisons, not tests of a change over time.

## Checking by region

I also compared the June through August percentage within each exposure
group and region. I used R’s state regions and counted the District of
Columbia in the South. The four Puerto Rico records are not assigned to
those regions, so I left them out of this comparison.

``` r

region_data <- selected
region_data$region <- as.character(state.region[match(region_data$state, state.name)])
region_data$region[region_data$state == "District of Columbia"] <- "South"
table(region_data$region, useNA = "ifany")
```

    ## 
    ## North Central     Northeast         South          West          <NA> 
    ##           460           156           442           208             4

``` r

region_data <- subset(region_data, !is.na(region))
regional_groups <- group_by(region_data, region, water_exposure)
regional_summary <- summarise(regional_groups,
                              outbreaks = n(),
                              summer_percent = round(100 * mean(month_num %in% 6:8), 1),
                              .groups = "drop")
print(regional_summary, n = 20)
```

    ## # A tibble: 16 × 4
    ##    region        water_exposure                  outbreaks summer_percent
    ##    <chr>         <chr>                               <int>          <dbl>
    ##  1 North Central Drinking water                        128           28.9
    ##  2 North Central Other/Environmental water              40           52.5
    ##  3 North Central Recreational water -- treated         238           52.9
    ##  4 North Central Recreational water -- untreated        54           88.9
    ##  5 Northeast     Drinking water                         90           33.3
    ##  6 Northeast     Other/Environmental water              12           58.3
    ##  7 Northeast     Recreational water -- treated          30           30  
    ##  8 Northeast     Recreational water -- untreated        24           83.3
    ##  9 South         Drinking water                        180           30.6
    ## 10 South         Other/Environmental water              23           34.8
    ## 11 South         Recreational water -- treated         209           49.8
    ## 12 South         Recreational water -- untreated        30           73.3
    ## 13 West          Drinking water                         40           47.5
    ## 14 West          Other/Environmental water              21           57.1
    ## 15 West          Recreational water -- treated          81           45.7
    ## 16 West          Recreational water -- untreated        66           77.3

Untreated recreational-water outbreaks had a high summer percentage in
every region, ranging from 73.3% in the South to 88.9% in North Central.
Some groups have small counts, so I would be careful about comparing
them. The year and region tables are separate descriptions, not a model
that adjusts for both at once.

## Limitations

These percentages describe the timing of reported outbreaks, not an
incidence rate or the risk of getting sick from a particular activity.
The data do not give the amount of water use or exposure in each month.
Detection and reporting may differ by state, year, and exposure type.
Excluding undetermined and multiple categories could also change the
pattern. The comparisons are descriptive and do not establish a cause.

## AI Use Disclosure

### 1. Tool used

I used OpenAI Codex. I first discussed the difficult parts of the
analysis with it, listed below. I then wrote the code and the text on my
own. After I finished a draft, I asked it to check my code for errors
and my writing for grammar and wording problems, and to help polish the
language.

### 2. Difficult parts I discussed

1.  **Understanding what the data represent.** The CDC National Outbreak
    Reporting System data include foodborne and other outbreaks, not
    only waterborne ones. Each row is an outbreak, not a person, and the
    month is the month of earliest reported illness onset, not the month
    the outbreak was reported. Getting these definitions right changed
    how I described every result.

2.  **Choosing which records to keep.** I kept outbreaks with water as
    the primary mode from 2009 to 2023, converted the year and month
    fields to numbers, and checked for invalid months. The hardest
    decision was what to do with outbreaks whose water exposure was
    undetermined or listed more than one category. I chose to exclude
    these 188 records rather than force them into one group, and I
    reported how many were removed.

3.  **Comparing groups of very different sizes.** The four exposure
    groups range from 96 to 560 outbreaks, so raw monthly counts are
    hard to compare. I discussed using
    [`prop.table()`](https://rdrr.io/r/base/proportions.html) with
    margin 1 so that each group’s months add up to 100%. I also
    discussed how to describe these percentages correctly: they show
    when outbreaks in a group happened, not the risk of illness, and the
    same percentage can mean very different numbers of outbreaks.

4.  **Checking whether the pattern holds over time.** Because the main
    plot pools 15 years, I split the data into 2009–2015 and 2016–2023
    and compared the share of outbreaks in June through August. This
    needed a three-way table, and I discussed how
    `prop.table(period_table, c(1, 2))` gives percentages within each
    exposure group and period.

5.  **Checking the pattern by region.** I discussed how to assign states
    to regions with `state.region` and
    [`match()`](https://rdrr.io/r/base/match.html). The District of
    Columbia is not in R’s `state.name`, so I assigned it to the South
    by hand, and Puerto Rico has no region, so I left its four records
    out. I then used
    [`group_by()`](https://dplyr.tidyverse.org/reference/group_by.html)
    and
    [`summarise()`](https://dplyr.tidyverse.org/reference/summarise.html)
    to get the summer percentage for each region and exposure group, and
    discussed being careful with groups that have small counts.

6.  **Writing the limitations.** I discussed why reported outbreaks
    cannot be read as incidence: the data have no information on how
    much people used water in each month, and reporting may differ by
    state, year and exposure type.

### 3. What I learned

I learned to check what each row and each date field mean before
analyzing the data. I learned that excluding unclear categories is a
decision that should be stated openly, with the number of records
removed. I learned that
[`prop.table()`](https://rdrr.io/r/base/proportions.html) margins
control which totals the percentages are based on, and that within-group
percentages let me compare the shapes of seasonal patterns across groups
of different sizes. I also learned to check a pooled result in different
time periods and regions before relying on it. Finally, I learned that
outbreak reports describe reported events, not risk, so the results are
descriptive and do not show a cause.
