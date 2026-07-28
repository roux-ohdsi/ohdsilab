# KRD - Generating a cohort

This tutorial outlines the process of generating a cohort from the
Komodo Research Dataset stored within the OHDSI Lab. For the following
code to function, you must be logged into an OHDSI Lab workspace. This
tutorial assumes you have already successfully connected to the OHDSI
Lab’s Amazon Redshift database according to the instructions in the
previous article “General - Connecting to the database”.

Install and load the additional necessary packages.

``` r
install.packages(c("dplyr", "lubridate", "pak"))
pak::pak("roux-ohdsi/ohdsilab")

library(dplyr)
library(ohdsilab)
```

Set Komodo Research Dataset schema and your personal write schema. Keep
in mind that the `komodo_schema` string should be updated to match the
current version of the Komodo Research Dataset

``` r
komodo_schema <- "komodo_202606"
write_schema <- paste0(
  "work_",
  keyring::key_get("db_username"))
```

The next steps will illustrate the process of creating a cohort of
patients who have been diagnosed with type 2 diabetes, and undergone
metabolic surgery within 6 months after their type 2 diabetes diagnosis.

Because querying the dataset can be a lengthy process (due to it’s large
patient count), it’s recommended that you identify the exact syntax of
each clinical concept (drug, condition, procedure, etc) before
generating your cohort in R. A quick way to determine syntax is to run a
simple limited SQL query using the DBeaver application within every
OHDSI Lab Workspace (e.g., SELECT generic_name FROM
komodo_ext.pharmacy_events WHERE generic_name LIKE “%METFORMIN%” LIMIT
5), which will tell you quickly whether the codes/concepts you are
looking for exist in the dataset.

Get patient ids and diagnosis dates for all type 2 diabetes episodes
(using the ICD-10 code E11 and all its descendants). Diagnosis data have
been normalized from multiple inpatient_events and non_patient_events
fields into the normalized_dx_events table. Save the result as a temp
table in your write schema for easy access later.

``` r
t2d_events <- dplyr::tbl(
  con, 
  inDatabaseSchema(
    komodo_schema, 
    "normalized_dx_events")) |>
  dplyr::filter(
    dx_code %like% "E11%") |>
  dplyr::select(
    patient_id, 
    dx_code, 
    event_date)

DatabaseConnector::executeSql(
  con,
  paste0(
    "DROP TABLE IF EXISTS ", 
    write_schema, 
    ".t2d_events_tmp; CREATE TABLE ", 
    write_schema, 
    ".t2d_events_tmp AS ",
    dbplyr::sql_render(t2d_events)))
```

Get patient ids and procedure dates for all metabolic surgery episodes
(using the CPT codes 43644 and 43775). Procedure data have been
normalized from multiple inpatient_events and non_patient_events fields
into the normalized_procedure_events table. Save the result as a temp
table in your write schema for easy access later.

``` r
metabolic_surgery_events <- dplyr::tbl(
  con, 
  inDatabaseSchema(
    komodo_schema, 
    "normalized_procedure_events")) |>
  dplyr::filter(
    procedure_code %in% c("43644", "43775")) |>
  dplyr::select(
    patient_id, 
    procedure_code, 
    procedure_date = event_date)

DatabaseConnector::executeSql(
  con,
  paste0(
    "DROP TABLE IF EXISTS ", 
    write_schema, 
    ".metabolic_surgery_events_tmp; CREATE TABLE ", 
    write_schema, 
    ".metabolic_surgery_events_tmp AS ",
    dbplyr::sql_render(metabolic_surgery_events)))
```

Create a cohort using combining data from the above lazy tables

``` r
t2d_cohort <- t2d_events |>
  dplyr::group_by(patient_id) |>
  dplyr::summarize(index_date = min(event_date)) |>
  dplyr::inner_join(metabolic_surgery_events, by = "patient_id") |>
  dplyr::filter(procedure_date >= index_date,
         procedure_date <= index_date + 180L) |>
    dplyr::select(patient_id, index_date)
```

Save the cohort to a table in your write_schema for future access. This
step may take a while to run (e.g., this cohort took 58 minutes)
depending on cohort complexity and size of data scanned, but once saved,
your cohort can be accessed quickly without needing to run the above
code again. Make sure to give your cohorts different names (e.g. this
one’s called “.t2d_cohort”) so that you don’t accidentally overwrite one
when running this step for additional cohorts.

``` r
DatabaseConnector::executeSql(
  con,
  paste0(
    "DROP TABLE IF EXISTS ", write_schema, ".t2d_cohort;
   CREATE TABLE ", write_schema, ".t2d_cohort AS ",
    dbplyr::sql_render(t2d_cohort)
  ))
```

Access the cohort for further analysis

``` r
td2_cohort <- tbl(con, inDatabaseSchema(write_schema, "t2d_cohort"))
```

You now have a cohort of distinct patient_ids and the date when they
first entered your cohort (index date). Your cohort can be joined to
other Komodo Research Dataset tables for information about those
patients’ medical history, providers, insurance, etc.
