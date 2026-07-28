# KRD - Binomial Regression

This tutorial outlines the process of running a binomial regression
model against a cohort of patients from the Komodo Research Dataset
stored within the OHDSI Lab. For the following code to function, you
must be logged into an OHDSI Lab workspace. This tutorial assumes you
have:

1.  already successfully connected to the OHDSI Lab’s Amazon Redshift
    database according to the instructions in the previous article
    “General - Connecting to the database”

2.  already generated a cohort according the the instructions in the
    previous article “KRD - Generating a Cohort”

3.  already generated covariates for your cohort according to the
    instructions in the previous article “KRD - Generating Covariates”.

First, load the MASS package (install it if you haven’t already)

``` r
library(MASS)
```

Design and run the binomial regression model against your cohort. In
this overly simplified, I’m using the model to determine if hypertension
is a predictor for chronic kidney disease amongst members of my cohort.
More complicated (and realistic) models could include additional
variables by adding them after hypertension (e.g., chronic kidney
disease ~ hypertension + patient_gender + elixhauser_score +
mx_insurance_group)

``` r
model <- glm(
    family = binomial,
  ckd ~ hypertension,
  data = t2d_covariates
)
summary(model)
```

Finally, let’s reformat the results of the model into an easy-to-read
table.

``` r
tidy_model <- summary(model)$coefficients
  data.frame(
    term       = rownames(tidy_model),
    odds_ratio = exp(tidy_model[, "Estimate"]),
    ci_lower   = exp(tidy_model[, "Estimate"] - 1.96 * tidy_model[, "Std. Error"]),
    ci_upper   = exp(tidy_model[, "Estimate"] + 1.96 * tidy_model[, "Std. Error"]),
    p_value    = tidy_model[, "Pr(>|z|)"])
```

And that’s it! According to these results, patients in our cohort with
hypertension have about 5 times the odds of having chronic renal disease
as patients in our cohort without hypertension. Keep in mind, this is an
unadjusted model. A more rigorous study would adjust for many
comorbidities.
