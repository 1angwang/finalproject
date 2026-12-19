# BMI and systolic blood pressure in NHANES

## Question and data

Among adults aged 40 to 79 in the NHANES teaching data, is BMI
associated with systolic blood pressure? BMI is in kg/m^2 and average
systolic pressure is in mmHg.

The NHANES package provides a resampled teaching dataset from the
2009-2010 and 2011-2012 survey cycles collected by the National Center
for Health Statistics. The unit is a record. See
<https://cran.r-project.org/package=NHANES> and
<https://www.cdc.gov/nchs/nhanes/> for the data and survey
documentation.

## Selection and description

I kept records for ages 40 through 79. I counted missing values and kept
records with both BMI and systolic pressure. The adjusted model also
requires the adjustment variables to be present. The missing-value
counts are shown for each variable separately, so one record may
contribute to more than one count. The first complete-case subset is
used for describing BMI and blood pressure; the model subset
additionally excludes records missing a model variable. The row counts
show how many records remain after these steps.

``` r

library(NHANES)
data("NHANES")

adult <- subset(NHANES, Age >= 40 & Age <= 79)
nrow(adult)
```

    ## [1] 4208

``` r

check_names <- c("BMI", "BPSysAve", "Sex", "Race1", "Smoke100", "SurveyYr")
variables_to_check <- adult[, check_names]
missing_values <- is.na(variables_to_check)
colSums(missing_values)
```

    ##      BMI BPSysAve      Sex    Race1 Smoke100 SurveyYr 
    ##       39      135        0        0        0        0

``` r

analysis <- subset(adult, !is.na(BMI) & !is.na(BPSysAve))
nrow(analysis)
```

    ## [1] 4042

``` r

model_data <- subset(analysis, !is.na(Age))
model_data <- subset(model_data, !is.na(Sex))
model_data <- subset(model_data, !is.na(Race1))
model_data <- subset(model_data, !is.na(Smoke100))
model_data <- subset(model_data, !is.na(SurveyYr))
nrow(model_data)
```

    ## [1] 4042

``` r

description <- analysis[, c("Age", "BMI", "BPSysAve")]
summary(description)
```

    ##       Age             BMI           BPSysAve    
    ##  Min.   :40.00   Min.   :15.02   Min.   : 78.0  
    ##  1st Qu.:47.00   1st Qu.:24.73   1st Qu.:112.0  
    ##  Median :55.00   Median :28.21   Median :122.0  
    ##  Mean   :55.85   Mean   :29.21   Mean   :123.9  
    ##  3rd Qu.:64.00   3rd Qu.:32.60   3rd Qu.:133.0  
    ##  Max.   :79.00   Max.   :81.25   Max.   :226.0

``` r

table(analysis$Sex)
```

    ## 
    ## female   male 
    ##   2034   2008

``` r

table(analysis$Race1)
```

    ## 
    ##    Black Hispanic  Mexican    White    Other 
    ##      427      195      260     2909      251

The age-restricted data contain 4,208 records. BMI was missing in 39
records and systolic blood pressure was missing in 135 records; these
counts can overlap. There were 4,042 records with both measurements, and
all of them also had the adjustment variables used below. The mean BMI
was about 29.21 kg/m² and the mean systolic blood pressure was about
123.9 mmHg.

## Plot and model

I first plotted BMI against systolic blood pressure. Then I fit a linear
regression with age, sex, race, smoking history, and survey cycle as
adjustment variables. Smoke100 indicates whether a person reported
smoking at least 100 cigarettes in their life. Each point is a record;
the shaded band around the fitted line represents uncertainty in the
unadjusted mean trend, not a range for individual values. The model
summary gives coefficient estimates, and the confidence interval is
extracted for BMI.

``` r

library(ggplot2)
ggplot(analysis, aes(x = BMI, y = BPSysAve)) +
geom_point(alpha = 0.2) +
geom_smooth(method = "lm", se = TRUE) +
labs(x = "BMI (kg/m2)", y = "Systolic blood pressure (mmHg)", title = "BMI and systolic blood pressure, ages 40 to 79") +
theme_minimal()
```

    ## `geom_smooth()` using formula = 'y ~ x'

![](nhanes_files/figure-html/unnamed-chunk-2-1.png)

``` r

model <- lm(BPSysAve ~ BMI + Age + Sex + Race1 + Smoke100 + SurveyYr, data = model_data)
summary(model)
```

    ## 
    ## Call:
    ## lm(formula = BPSysAve ~ BMI + Age + Sex + Race1 + Smoke100 + 
    ##     SurveyYr, data = model_data)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -54.896 -10.298  -1.117   8.762 102.667 
    ## 
    ## Coefficients:
    ##                 Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)     92.29129    2.04793  45.066  < 2e-16 ***
    ## BMI              0.22969    0.04008   5.731 1.07e-08 ***
    ## Age              0.48025    0.02478  19.381  < 2e-16 ***
    ## Sexmale          2.39980    0.52172   4.600 4.36e-06 ***
    ## Race1Hispanic   -2.71774    1.41773  -1.917 0.055313 .  
    ## Race1Mexican    -3.59801    1.29227  -2.784 0.005390 ** 
    ## Race1White      -5.49153    0.85172  -6.448 1.27e-10 ***
    ## Race1Other      -5.02840    1.31404  -3.827 0.000132 ***
    ## Smoke100Yes      1.81283    0.52555   3.449 0.000568 ***
    ## SurveyYr2011_12  1.23930    0.51581   2.403 0.016322 *  
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 16.35 on 4032 degrees of freedom
    ## Multiple R-squared:  0.1116, Adjusted R-squared:  0.1096 
    ## F-statistic: 56.28 on 9 and 4032 DF,  p-value: < 2.2e-16

``` r

confint(model)["BMI", ]
```

    ##     2.5 %    97.5 % 
    ## 0.1511172 0.3082585

The scatterplot shows a lot of variation in blood pressure at similar
BMI values. In the adjusted model, the BMI coefficient was about 0.23
mmHg for each 1 kg/m2 higher BMI (95% confidence interval about 0.15 to
0.31, p \< 0.001), holding the other variables constant. This is a
positive association, but the small estimated slope and wide scatter
show that BMI alone does not explain the variation in blood pressure.
For example, a 5-unit higher BMI corresponds to about 1.15 mmHg higher
predicted systolic pressure for records with the same adjustment
variables. The plotted line is an unadjusted trend, while the
coefficient comes from the model that includes age, sex, race, smoking,
and survey cycle. The model R-squared is about 0.11, so much of the
variation in systolic pressure remains unexplained.

## Limitations

These are resampled teaching data, so some participant IDs can appear
more than once. I did not account for the complex survey design or
weights, and the estimates should not be interpreted as nationally
representative. Missing measurements may also affect the results. This
is an observational comparison, so it does not show that changing BMI
causes a change in blood pressure. Repeated IDs can violate the model’s
independence assumption, so the usual confidence interval and p-value
may be too optimistic. Excluding incomplete records can also change the
result if missingness is related to BMI or blood pressure. Other factors
not included in the model may still explain part of the association.

## AI Use Disclosure

### 1. Tool used

I used OpenAI Codex. I first discussed the difficult parts of the
analysis with it, listed below. I then wrote the code and the text on my
own. After I finished a draft, I asked it to check my code for errors
and my writing for grammar and wording problems, and to help polish the
language.

### 2. Difficult parts I discussed

1.  **Defining the analysis sample and handling missing data.** After
    restricting to ages 40 to 79, I had to decide which records to keep.
    The missing-value counts for BMI and systolic blood pressure are
    counted separately, so one record can be missing both and appear in
    both counts. I also had to separate the complete-case sample used
    for description from the model sample, which also needs the
    adjustment variables, and report how many records remained after
    each step.

2.  **Setting up the adjusted regression.** I discussed which adjustment
    variables made sense (age, sex, race, smoking history and survey
    cycle), what `Smoke100` measures, and how R turns categorical
    variables such as `Race1` and `SurveyYr` into indicator variables
    compared with a reference level.

3.  **Interpreting the regression results.** I discussed how to explain
    the BMI coefficient as the difference in predicted systolic pressure
    for each 1 kg/m² higher BMI with the other variables held constant,
    how to report its 95% confidence interval, and how to rescale it to
    a 5-unit difference to make it easier to understand. I also
    discussed why a coefficient can be clearly different from zero but
    still small, and what an R-squared of about 0.11 means.

4.  **Connecting the plot to the model.** The line from
    [`geom_smooth()`](https://ggplot2.tidyverse.org/reference/geom_smooth.html)
    is an unadjusted trend, while the coefficient comes from the
    adjusted model, so the two answer different questions. I also
    discussed that the shaded band shows uncertainty in the mean line,
    not the range of individual blood pressure values.

5.  **Writing the limitations.** I discussed problems specific to these
    data: the NHANES package is a resampled teaching dataset, so some
    IDs appear more than once and break the independence assumption; the
    analysis ignores survey weights and design, so it is not nationally
    representative; dropping incomplete records may bias the results;
    and the study is observational, so it cannot show causation.

### 3. What I learned

I learned to report missing values for each variable and to show how
many records remain after each step, so it is clear which sample each
result uses. I learned how to interpret an adjusted regression
coefficient and why statistical significance is not the same as a large
effect. I learned that a smoothed line in a plot and an adjusted
coefficient can tell different stories, and that a confidence band
around a mean line is not a prediction range. Finally, I learned that
limitations should be tied to how the data were collected, such as
repeated IDs and the lack of survey weights, rather than written in
general terms.
