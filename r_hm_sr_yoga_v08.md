# Yoga study \| Statistical revision v08
Alp Temiz

## STEP 0. Scope and setup

Statistical revision only (CTIM-D-26-01605): Reviewer 2 comments 1, 2,
8–13, 17, 19, 22 and Reviewer 4 statistical/figure comments. This is a
diagnostic working report, not a finalized analysis plan. No
retrospective power calculation, causal interpretation, new endpoint
selection, or clinical manuscript revision is undertaken. The outcome
list is based on the submitted Table 3. All analyses are exploratory
pending confirmation of the registered primary endpoint and time point.

## STEP 1. Data audit and analytic population

### 1.1 Input files and coding

The three original workbooks are read without changing them. All report
tables omit participant identifiers. IDs are normalized to lower case
and trimmed. No outcomes are imputed. An explicitly recorded group is
used; group membership is not inferred from the ID prefix. Missing group
values may be recovered from another visit only if the participant has
exactly one valid recorded group.

| source | file                              | rows | columns |
|:-------|:----------------------------------|-----:|--------:|
| main   | yoga 20240315 1721.xlsx           |  213 |      51 |
| fu3    | Follow_up_3_Tabelle_20250114.xlsx |   19 |      51 |
| basmi  | BASMI_02092024_1517.xlsx          |   73 |      50 |

No rows.

| source | field                               | raw_value    | n_rows |
|:-------|:------------------------------------|:-------------|-------:|
| fu3    | disease                             | NA           |     19 |
| fu3    | intervention_control                | intervention |     19 |
| fu3    | medication                          | NA           |     19 |
| fu3    | physical_activity_low_moderate_high | high         |      7 |
| fu3    | physical_activity_low_moderate_high | low          |      3 |
| fu3    | physical_activity_low_moderate_high | moderate     |      8 |
| fu3    | physical_activity_low_moderate_high | NA           |      1 |
| fu3    | physical_activity_yes_no            | no           |      1 |
| fu3    | physical_activity_yes_no            | yes          |     18 |
| fu3    | sex                                 | female       |     14 |
| fu3    | sex                                 | male         |      5 |
| fu3    | visit                               | 4            |     19 |
| main   | disease                             | PsA          |     45 |
| main   | disease                             | SpA          |    168 |
| main   | intervention_control                | control      |     87 |
| main   | intervention_control                | intervention |    126 |
| main   | medication                          | 0            |     24 |
| main   | medication                          | 1            |     42 |
| main   | medication                          | 3            |    138 |
| main   | medication                          | NA           |      9 |
| main   | physical_activity_low_moderate_high | high         |     45 |
| main   | physical_activity_low_moderate_high | low          |     51 |
| main   | physical_activity_low_moderate_high | moderate     |     56 |
| main   | physical_activity_low_moderate_high | NA           |     61 |
| main   | physical_activity_yes_no            | no           |     19 |
| main   | physical_activity_yes_no            | yes          |    153 |
| main   | physical_activity_yes_no            | NA           |     41 |
| main   | sex                                 | female       |    159 |
| main   | sex                                 | male         |     54 |
| main   | visit                               | 1            |     71 |
| main   | visit                               | 2            |     71 |
| main   | visit                               | 3            |     71 |

| variable                            | nonmissing_raw | nonnumeric |
|:------------------------------------|---------------:|-----------:|
| vrs_generally                       |            201 |          0 |
| vrs_back_pain                       |            201 |          0 |
| pain_detect                         |            201 |          0 |
| basmi                               |            181 |          0 |
| basfi                               |            196 |          0 |
| bsa_sport                           |            138 |          0 |
| patient_assessment_well_bein        |            201 |          0 |
| sf_36_physical                      |            205 |          0 |
| sf_36_psychological                 |            205 |          0 |
| psqi                                |            200 |          0 |
| patient_assessment_disease_activity |            201 |          0 |
| basdai                              |            196 |          0 |
| age_years                           |            210 |          0 |
| bmi                                 |            220 |          0 |
| duration_of_illness                 |            213 |          0 |
| crp_mg_l                            |            164 |          0 |

| missing_id | invalid_visit | unrecognized_group | control_fu3_rows |
|-----------:|--------------:|-------------------:|-----------------:|
|          0 |             0 |                  0 |                0 |

| n_groups | n_participants |
|---------:|---------------:|
|        1 |             71 |

| group        | visit     | n_rows | n_participants |
|:-------------|:----------|-------:|---------------:|
| control      | baseline  |      1 |             29 |
| control      | followup1 |      1 |             29 |
| control      | followup2 |      1 |             29 |
| intervention | baseline  |      1 |             42 |
| intervention | followup1 |      1 |             42 |
| intervention | followup2 |      1 |             42 |
| intervention | followup3 |      1 |             19 |

No rows.

### 1.2 BASMI workbook reconciliation

The two BASMI-workbook exclusions in the original code (vivira_as_036
and vivira_as_062) are retained for this workbook only. Their clinical
rationale must be confirmed by the study team. No main-workbook
participants are excluded on this basis. BASMI component columns are not
substituted for the BASMI total. A total in the separate file is
reconciled only if an exact `basmi_baseline`, `basmi_followup1`,
`basmi_followup2` or `basmi_followup3` column exists. Conflicting totals
are not overwritten.

| basmi_workbook_ids | duplicated_id_rows | ids_not_in_main_or_fu3 | excluded_workbook_rows |
|---:|---:|---:|---:|
| 71 | 0 | 0 | 2 |

| basmi_workbook_columns                     |
|:-------------------------------------------|
| record_id                                  |
| coya_id                                    |
| ws_seitneigung_re_baseline                 |
| ws_seitneigung_li_baseline                 |
| mittelwert_ws_seitneigung_baseline         |
| ws_seitneigung_punkte_baseline             |
| tragus_wand_abstand_re_baseline            |
| tragus_wand_abstand_li_baseline            |
| mittelwert_tragus_wand_abstand_baseline    |
| tragus_wand_abstand_punkte_baseline        |
| mod_schober_baseline                       |
| mod_schober_punkte_baseline                |
| max_intermalleolarabstand_baseline         |
| max_intermalleolarabstand_punkte_baseline  |
| hws_drehung_re_baseline                    |
| hws_drehung_li_baseline                    |
| mittelwert_hws_drehung_baseline            |
| hws_drehung_punkte_baseline                |
| ws_seitneigung_re_followup1                |
| ws_seitneigung_li_followup1                |
| mittelwert_ws_seitneigung_followup1        |
| ws_seitneigung_punkte_followup1            |
| tragus_wand_abstand_re_followup1           |
| tragus_wand_abstand_li_followup1           |
| mittelwert_tragus_wand_abstand_followup1   |
| tragus_wand_abstand_punkte_followup1       |
| mod_schober_followup1                      |
| mod_schober_punkte_followup1               |
| max_intermalleolarabstand_followup1        |
| max_intermalleolarabstand_punkte_followup1 |
| hws_drehung_re_followup1                   |
| hws_drehung_li_followup1                   |
| mittelwert_hws_drehung_followup1           |
| hws_drehung_punkte_followup1               |
| ws_seitneigung_re_followup2                |
| ws_seitneigung_li_followup2                |
| mittelwert_ws_seitneigung_followup2        |
| ws_seitneigung_punkte_followup2            |
| tragus_wand_abstand_re_followup2           |
| tragus_wand_abstand_li_followup2           |
| mittelwert_tragus_wand_abstand_followup2   |
| tragus_wand_abstand_punkte_followup2       |
| mod_schober_followup2                      |
| mod_schober_punkte_followup2               |
| max_intermalleolarabstand_followup2        |
| max_intermalleolarabstand_punkte_followup2 |
| hws_drehung_re_followup2                   |
| hws_drehung_li_followup2                   |
| mittelwert_hws_drehung_followup2           |
| hws_drehung_punkte_followup2               |

| note                                                                     |
|:-------------------------------------------------------------------------|
| No separately named BASMI total columns; main/FU3 BASMI totals retained. |

### 1.3 Cohort and visit counts (R2.1, R2.17)

Provisional analytic cohort: participants with a recorded baseline row
and an unambiguous recorded group. Participants with missing baseline
outcomes or covariates are not removed globally. Outcome-specific and
adjusted-model denominators are reported separately. A visit row is not
proof of actual attendance. Recruitment, consent, withdrawals and
reasons for missingness cannot be reconstructed reliably from outcome
files alone.

| assigned_group | unique_ids_all_sources |
|:---------------|-----------------------:|
| control        |                     29 |
| intervention   |                     42 |

No rows.

| group        | visit     | n_unique_visit_rows_all |
|:-------------|:----------|------------------------:|
| control      | baseline  |                      29 |
| control      | followup1 |                      29 |
| control      | followup2 |                      29 |
| intervention | baseline  |                      42 |
| intervention | followup1 |                      42 |
| intervention | followup2 |                      42 |
| intervention | followup3 |                      19 |

| group        | visit     | n_visit_rows | baseline_n | expected | absent |
|:-------------|:----------|-------------:|-----------:|:---------|-------:|
| intervention | baseline  |           42 |         42 | TRUE     |      0 |
| intervention | followup1 |           42 |         42 | TRUE     |      0 |
| intervention | followup2 |           42 |         42 | TRUE     |      0 |
| intervention | followup3 |           19 |         42 | TRUE     |     23 |
| control      | baseline  |           29 |         29 | TRUE     |      0 |
| control      | followup1 |           29 |         29 | TRUE     |      0 |
| control      | followup2 |           29 |         29 | TRUE     |      0 |
| control      | followup3 |            0 |         29 | FALSE    |     NA |

| group        | visit     | pa_yes | pa_level | pa_inconsistent |   n |
|:-------------|:----------|:-------|:---------|:----------------|----:|
| intervention | baseline  | no     | NA       | FALSE           |   9 |
| intervention | baseline  | yes    | high     | FALSE           |  11 |
| intervention | baseline  | yes    | low      | FALSE           |   7 |
| intervention | baseline  | yes    | moderate | FALSE           |  11 |
| intervention | baseline  | NA     | NA       | FALSE           |   4 |
| intervention | followup1 | no     | NA       | FALSE           |   3 |
| intervention | followup1 | yes    | high     | FALSE           |   8 |
| intervention | followup1 | yes    | low      | FALSE           |  10 |
| intervention | followup1 | yes    | moderate | FALSE           |  11 |
| intervention | followup1 | NA     | NA       | FALSE           |  10 |
| intervention | followup2 | yes    | high     | FALSE           |   8 |
| intervention | followup2 | yes    | low      | FALSE           |   9 |
| intervention | followup2 | yes    | moderate | FALSE           |   9 |
| intervention | followup2 | NA     | NA       | FALSE           |  16 |
| intervention | followup3 | no     | NA       | FALSE           |   1 |
| intervention | followup3 | yes    | high     | FALSE           |   7 |
| intervention | followup3 | yes    | low      | FALSE           |   3 |
| intervention | followup3 | yes    | moderate | FALSE           |   8 |
| control      | baseline  | no     | NA       | FALSE           |   4 |
| control      | baseline  | yes    | high     | FALSE           |   6 |
| control      | baseline  | yes    | low      | FALSE           |   7 |
| control      | baseline  | yes    | moderate | FALSE           |  12 |
| control      | followup1 | no     | NA       | FALSE           |   3 |
| control      | followup1 | yes    | high     | FALSE           |   6 |
| control      | followup1 | yes    | low      | FALSE           |  11 |
| control      | followup1 | yes    | moderate | FALSE           |   8 |
| control      | followup1 | yes    | NA       | FALSE           |   1 |
| control      | followup2 | yes    | high     | FALSE           |   6 |
| control      | followup2 | yes    | low      | FALSE           |   7 |
| control      | followup2 | yes    | moderate | FALSE           |   5 |
| control      | followup2 | NA     | NA       | FALSE           |  11 |

| outcome | group | baseline | followup1 | followup2 | followup3 |
|:---|:---|---:|---:|---:|---:|
| basdai | intervention | 39 | 30 | 30 | 17 |
| basdai | control | 29 | 29 | 22 | 0 |
| basfi | intervention | 39 | 30 | 30 | 17 |
| basfi | control | 29 | 29 | 22 | 0 |
| basmi | intervention | 40 | 32 | 30 | 0 |
| basmi | control | 29 | 29 | 21 | 0 |
| bsa_sport | intervention | 28 | 28 | 25 | 10 |
| bsa_sport | control | 17 | 20 | 10 | 0 |
| pain_detect | intervention | 39 | 32 | 32 | 18 |
| pain_detect | control | 29 | 29 | 22 | 0 |
| patient_assessment_disease_activity | intervention | 39 | 32 | 32 | 18 |
| patient_assessment_disease_activity | control | 29 | 29 | 22 | 0 |
| patient_assessment_well_bein | intervention | 39 | 32 | 32 | 18 |
| patient_assessment_well_bein | control | 29 | 29 | 22 | 0 |
| psqi | intervention | 39 | 32 | 31 | 18 |
| psqi | control | 29 | 29 | 22 | 0 |
| sf_36_physical | intervention | 39 | 30 | 39 | 17 |
| sf_36_physical | control | 29 | 29 | 22 | 0 |
| sf_36_psychological | intervention | 39 | 30 | 39 | 17 |
| sf_36_psychological | control | 29 | 29 | 22 | 0 |
| vrs_back_pain | intervention | 39 | 32 | 32 | 18 |
| vrs_back_pain | control | 29 | 29 | 22 | 0 |
| vrs_generally | intervention | 39 | 32 | 32 | 18 |
| vrs_generally | control | 29 | 29 | 22 | 0 |

No rows.

### 1.4 V02 targeted data verification

No exclusions or imputations are introduced in v02. The following tables
investigate the discrepancies observed in v01. The disease code is not
an eligibility criterion unless the clinical team confirms this. A visit
with at least one clinical observation is an observable-data proxy, not
documented attendance.

| group | visit | n_rows | n_core_observed | n_any_observed | n_no_outcome | n_sf36_without_core |
|:---|:---|---:|---:|---:|---:|---:|
| intervention | baseline | 42 | 42 | 42 | 0 | 0 |
| intervention | followup1 | 42 | 34 | 35 | 7 | 1 |
| intervention | followup2 | 42 | 33 | 40 | 2 | 7 |
| intervention | followup3 | 19 | 18 | 18 | 1 | 0 |
| control | baseline | 29 | 29 | 29 | 0 | 0 |
| control | followup1 | 29 | 29 | 29 | 0 | 0 |
| control | followup2 | 29 | 22 | 22 | 7 | 0 |

| group        | visit     | disease_bl | n_rows | n_core_observed | n_any_observed |
|:-------------|:----------|:-----------|-------:|----------------:|---------------:|
| intervention | baseline  | psa        |     10 |              10 |             10 |
| intervention | baseline  | spa        |     32 |              32 |             32 |
| intervention | followup1 | psa        |     10 |               8 |              9 |
| intervention | followup1 | spa        |     32 |              26 |             26 |
| intervention | followup2 | psa        |     10 |               8 |             10 |
| intervention | followup2 | spa        |     32 |              25 |             30 |
| intervention | followup3 | psa        |      7 |               6 |              6 |
| intervention | followup3 | spa        |     12 |              12 |             12 |
| control      | baseline  | psa        |      5 |               5 |              5 |
| control      | baseline  | spa        |     24 |              24 |             24 |
| control      | followup1 | psa        |      5 |               5 |              5 |
| control      | followup1 | spa        |     24 |              24 |             24 |
| control      | followup2 | psa        |      5 |               4 |              4 |
| control      | followup2 | spa        |     24 |              18 |             18 |

| group | n_registered | n_any_outcome | n_core_outcome | n_basmi | n_basdai | n_bmi | n_pa |
|:---|---:|---:|---:|---:|---:|---:|---:|
| intervention | 42 | 42 | 42 | 40 | 39 | 38 | 38 |
| control | 29 | 29 | 29 | 29 | 29 | 29 | 29 |

| group        |   n | n_age | mean_age | sd_age | n_female | n_sex |
|:-------------|----:|------:|---------:|-------:|---------:|------:|
| intervention |  38 |    37 |   43.081 | 10.576 |       29 |    38 |
| control      |  29 |    29 |   48.241 | 11.118 |       21 |    29 |

| previous_visit | group        | has_core | n_fu2_rows | n_paired | n_exact_pair_match |
|:---------------|:-------------|:---------|-----------:|---------:|-------------------:|
| baseline       | intervention | FALSE    |          9 |        5 |                  0 |
| baseline       | intervention | TRUE     |         33 |       31 |                  0 |
| baseline       | control      | FALSE    |          7 |        0 |                  0 |
| baseline       | control      | TRUE     |         22 |       22 |                  0 |
| followup1      | intervention | FALSE    |          9 |        1 |                  0 |
| followup1      | intervention | TRUE     |         33 |       29 |                  0 |
| followup1      | control      | FALSE    |          7 |        0 |                  0 |
| followup1      | control      | TRUE     |         22 |       22 |                  0 |

| group | visit | pa_category | n | n_bsa_observed | n_bsa_missing | n_bsa_zero | median_bsa |
|:---|:---|:---|---:|---:|---:|---:|---:|
| intervention | baseline | High | 11 | 10 | 1 | 0 | 209.375 |
| intervention | baseline | Low | 7 | 4 | 3 | 0 | 165.000 |
| intervention | baseline | Missing | 4 | 1 | 3 | 0 | 111.250 |
| intervention | baseline | Moderate | 11 | 8 | 3 | 0 | 166.875 |
| intervention | baseline | No | 9 | 5 | 4 | 0 | 75.000 |
| intervention | followup1 | High | 8 | 8 | 0 | 0 | 363.750 |
| intervention | followup1 | Low | 10 | 9 | 1 | 0 | 100.000 |
| intervention | followup1 | Missing | 10 | 0 | 10 | 0 | NA |
| intervention | followup1 | Moderate | 11 | 10 | 1 | 0 | 175.000 |
| intervention | followup1 | No | 3 | 1 | 2 | 0 | 90.000 |
| intervention | followup2 | High | 8 | 8 | 0 | 0 | 375.000 |
| intervention | followup2 | Low | 9 | 6 | 3 | 0 | 116.250 |
| intervention | followup2 | Missing | 16 | 2 | 14 | 0 | 48.750 |
| intervention | followup2 | Moderate | 9 | 9 | 0 | 0 | 210.000 |
| intervention | followup3 | High | 7 | 5 | 2 | 0 | 543.750 |
| intervention | followup3 | Low | 3 | 0 | 3 | 0 | NA |
| intervention | followup3 | Moderate | 8 | 5 | 3 | 0 | 160.000 |
| intervention | followup3 | No | 1 | 0 | 1 | 0 | NA |
| control | baseline | High | 6 | 6 | 0 | 0 | 255.000 |
| control | baseline | Low | 7 | 2 | 5 | 0 | 77.500 |
| control | baseline | Moderate | 12 | 9 | 3 | 0 | 180.000 |
| control | baseline | No | 4 | 0 | 4 | 0 | NA |
| control | followup1 | High | 6 | 5 | 1 | 0 | 510.000 |
| control | followup1 | Low | 11 | 8 | 3 | 0 | 85.000 |
| control | followup1 | Missing | 1 | 1 | 0 | 0 | 210.000 |
| control | followup1 | Moderate | 8 | 6 | 2 | 0 | 112.500 |
| control | followup1 | No | 3 | 0 | 3 | 0 | NA |
| control | followup2 | High | 6 | 2 | 4 | 0 | 437.500 |
| control | followup2 | Low | 7 | 4 | 3 | 0 | 107.500 |
| control | followup2 | Missing | 11 | 0 | 11 | 0 | NA |
| control | followup2 | Moderate | 5 | 4 | 1 | 0 | 75.000 |

| visit | group | n_main_total | n_complete_components | n_both | n_disagree_gt_0_05 | n_components_only | n_total_only |
|:---|:---|---:|---:|---:|---:|---:|---:|
| baseline | intervention | 40 | 39 | 39 | 4 | 0 | 1 |
| baseline | control | 29 | 0 | 0 | 0 | 0 | 29 |
| followup1 | intervention | 32 | 32 | 32 | 2 | 0 | 0 |
| followup1 | control | 29 | 4 | 4 | 0 | 0 | 25 |
| followup2 | intervention | 30 | 30 | 30 | 3 | 0 | 0 |
| followup2 | control | 21 | 21 | 21 | 1 | 0 | 0 |

### 1.5 BASMI source verification (local review only)

The recorded BASMI totals remain unchanged. The arithmetic mean of the
five available component point scores is a candidate reconciliation
value, not a validated correction. Disagreement is defined as an
absolute difference greater than 0.05. The scoring version, source dates
and the two workbook-specific exclusions require clinical confirmation.
Only aggregated results are included in this report and in the main
Excel export. The optional local CSV contains coded participant IDs and
must not be uploaded with the GFM report.

| group | visit | n_disagree | n_patients | min_difference | max_difference | median_abs_difference | max_abs_difference |
|:---|:---|---:|---:|---:|---:|---:|---:|
| intervention | baseline | 4 | 4 | -0.2 | 0.2 | 0.2 | 0.2 |
| intervention | followup1 | 2 | 2 | 0.2 | 0.8 | 0.5 | 0.8 |
| intervention | followup2 | 3 | 3 | -0.4 | -0.2 | 0.2 | 0.4 |
| control | followup2 | 1 | 1 | -0.2 | -0.2 | 0.2 | 0.2 |

## STEP 2. Baseline characteristics (R2.2, R2.19, R4)

Baseline records only, one observation per participant. Continuous
variables: mean, SD, median, IQR, and available N. Signed SMD =
intervention minus control divided by pooled (unweighted average) SD.
For binary sex, SMD uses the difference in female proportions divided by
the square root of the average Bernoulli variance. SMD is descriptive,
not a test for selecting confounders. Exploratory Welch t-tests and
Fisher exact tests are provided for transparency, not used for model
selection. No unrecorded clinical variables are manufactured.

| variable | n_ig | mean_ig | sd_ig | median_ig | q1_ig | q3_ig | n_cg | mean_cg | sd_cg | median_cg | q1_cg | q3_cg | smd | p_welch |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| age_years | 41 | 42.049 | 10.761 | 42.00 | 36.000 | 51.000 | 29 | 48.241 | 11.118 | 48.00 | 39.00 | 58.00 | -0.566 | 0.023 |
| bmi | 38 | 24.524 | 4.662 | 24.00 | 21.250 | 26.750 | 29 | 27.252 | 5.042 | 26.00 | 25.00 | 29.00 | -0.562 | 0.027 |
| duration_of_illness | 42 | 7.286 | 9.369 | 4.00 | 2.000 | 7.000 | 29 | 6.414 | 6.533 | 4.00 | 2.00 | 8.00 | 0.108 | 0.646 |
| crp_mg_l | 39 | 5.172 | 1.338 | 5.20 | 5.000 | 5.200 | 27 | 5.600 | 1.705 | 5.20 | 5.00 | 5.20 | -0.280 | 0.280 |
| vrs_generally | 39 | 3.667 | 2.263 | 3.00 | 2.000 | 6.000 | 29 | 4.966 | 1.880 | 5.00 | 4.00 | 6.00 | -0.624 | 0.012 |
| vrs_back_pain | 39 | 4.128 | 2.577 | 4.00 | 2.000 | 6.000 | 29 | 5.172 | 2.421 | 6.00 | 3.00 | 7.00 | -0.418 | 0.092 |
| pain_detect | 39 | 11.077 | 5.997 | 10.00 | 6.500 | 15.000 | 29 | 13.138 | 6.664 | 12.00 | 9.00 | 18.00 | -0.325 | 0.194 |
| basmi | 40 | 1.958 | 0.809 | 1.80 | 1.400 | 2.450 | 29 | 1.510 | 1.323 | 1.60 | 0.20 | 2.20 | 0.408 | 0.114 |
| basfi | 39 | 2.317 | 1.928 | 1.71 | 1.045 | 2.965 | 29 | 3.682 | 2.390 | 3.71 | 1.52 | 5.10 | -0.629 | 0.015 |
| bsa_sport | 28 | 189.634 | 164.584 | 150.00 | 77.812 | 228.750 | 17 | 207.206 | 146.868 | 180.00 | 95.00 | 240.00 | -0.113 | 0.712 |
| patient_assessment_well_bein | 39 | 4.308 | 2.284 | 5.00 | 2.500 | 6.000 | 29 | 5.241 | 2.278 | 6.00 | 3.00 | 7.00 | -0.409 | 0.100 |
| sf_36_physical | 39 | 40.576 | 10.107 | 42.24 | 31.970 | 49.590 | 29 | 38.004 | 9.303 | 35.38 | 30.60 | 47.72 | 0.265 | 0.281 |
| sf_36_psychological | 39 | 42.088 | 12.304 | 43.15 | 32.645 | 51.010 | 29 | 44.429 | 10.790 | 46.60 | 35.18 | 51.62 | -0.202 | 0.408 |
| psqi | 39 | 7.615 | 3.566 | 7.00 | 5.000 | 9.000 | 29 | 10.034 | 3.822 | 10.00 | 7.00 | 13.00 | -0.654 | 0.010 |
| patient_assessment_disease_activity | 39 | 4.667 | 2.388 | 5.00 | 2.000 | 7.000 | 29 | 5.103 | 2.273 | 5.00 | 3.00 | 7.00 | -0.187 | 0.446 |
| basdai | 39 | 3.759 | 2.128 | 3.20 | 1.900 | 5.550 | 29 | 4.566 | 2.154 | 3.80 | 3.30 | 6.50 | -0.377 | 0.130 |

| variable | group | category | n | n_available | baseline_n | percent_available | percent_all | n_missing | p_fisher |
|:---|:---|:---|---:|---:|---:|---:|---:|---:|:---|
| sex | intervention | female | 32 | 42 | 42 | 76.190 | 76.190 | 0 | 0.785 |
| sex | intervention | male | 10 | 42 | 42 | 23.810 | 23.810 | 0 | 0.785 |
| sex | control | female | 21 | 29 | 29 | 72.414 | 72.414 | 0 | 0.785 |
| sex | control | male | 8 | 29 | 29 | 27.586 | 27.586 | 0 | 0.785 |
| disease | intervention | psa | 10 | 42 | 42 | 23.810 | 23.810 | 0 | 0.567 |
| disease | intervention | spa | 32 | 42 | 42 | 76.190 | 76.190 | 0 | 0.567 |
| disease | control | psa | 5 | 29 | 29 | 17.241 | 17.241 | 0 | 0.567 |
| disease | control | spa | 24 | 29 | 29 | 82.759 | 82.759 | 0 | 0.567 |
| medication | intervention | 0 | 7 | 39 | 42 | 17.949 | 16.667 | 3 | 0.204 |
| medication | intervention | 1 | 8 | 39 | 42 | 20.513 | 19.048 | 3 | 0.204 |
| medication | intervention | 3 | 24 | 39 | 42 | 61.538 | 57.143 | 3 | 0.204 |
| medication | control | 0 | 1 | 29 | 29 | 3.448 | 3.448 | 0 | 0.204 |
| medication | control | 1 | 6 | 29 | 29 | 20.690 | 20.690 | 0 | 0.204 |
| medication | control | 3 | 22 | 29 | 29 | 75.862 | 75.862 | 0 | 0.204 |
| pa_category | intervention | High | 11 | 38 | 42 | 28.947 | 26.190 | 4 | 0.535 |
| pa_category | intervention | Low | 7 | 38 | 42 | 18.421 | 16.667 | 4 | 0.535 |
| pa_category | intervention | Moderate | 11 | 38 | 42 | 28.947 | 26.190 | 4 | 0.535 |
| pa_category | intervention | No | 9 | 38 | 42 | 23.684 | 21.429 | 4 | 0.535 |
| pa_category | control | High | 6 | 29 | 29 | 20.690 | 20.690 | 0 | 0.535 |
| pa_category | control | Low | 7 | 29 | 29 | 24.138 | 24.138 | 0 | 0.535 |
| pa_category | control | Moderate | 12 | 29 | 29 | 41.379 | 41.379 | 0 | 0.535 |
| pa_category | control | No | 4 | 29 | 29 | 13.793 | 13.793 | 0 | 0.535 |

| variable |   smd |
|:---------|------:|
| female   | 0.087 |

## STEP 3. Observed outcomes and data quality (R2.11)

The observed data are summarized without modeling. Range flags are
diagnostic only. No outlier or bounded-scale observation is removed or
truncated automatically. BSA-Sport is examined for skewness and zeros.
Scale definitions and permissible values must be confirmed against the
original scoring instructions.

| outcome | group | visit | n | mean | sd | median | q1 | q3 | min | max | zeros | skewness |
|:---|:---|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| basdai | intervention | baseline | 39 | 3.759 | 2.128 | 3.200 | 1.900 | 5.550 | 0.70 | 7.80 | 0 | 0.151 |
| basdai | intervention | followup1 | 30 | 3.153 | 2.237 | 2.250 | 1.625 | 4.500 | 0.60 | 9.90 | 0 | 1.152 |
| basdai | intervention | followup2 | 30 | 3.123 | 2.217 | 2.650 | 1.350 | 4.475 | 0.20 | 9.80 | 0 | 0.980 |
| basdai | intervention | followup3 | 17 | 3.059 | 2.037 | 2.500 | 1.700 | 4.500 | 0.40 | 7.70 | 0 | 0.662 |
| basdai | control | baseline | 29 | 4.566 | 2.154 | 3.800 | 3.300 | 6.500 | 1.20 | 8.10 | 0 | 0.103 |
| basdai | control | followup1 | 29 | 4.245 | 1.967 | 3.900 | 2.900 | 5.500 | 0.60 | 8.90 | 0 | 0.518 |
| basdai | control | followup2 | 22 | 4.486 | 2.348 | 3.650 | 2.700 | 6.550 | 1.30 | 8.50 | 0 | 0.471 |
| basfi | intervention | baseline | 39 | 2.317 | 1.928 | 1.710 | 1.045 | 2.965 | 0.14 | 7.40 | 0 | 1.393 |
| basfi | intervention | followup1 | 30 | 1.883 | 1.790 | 1.415 | 0.547 | 2.440 | 0.03 | 7.19 | 0 | 1.163 |
| basfi | intervention | followup2 | 30 | 1.820 | 1.867 | 1.330 | 0.320 | 1.982 | 0.00 | 6.80 | 2 | 1.276 |
| basfi | intervention | followup3 | 17 | 2.159 | 1.993 | 1.600 | 0.500 | 3.100 | 0.00 | 6.82 | 1 | 0.839 |
| basfi | control | baseline | 29 | 3.682 | 2.390 | 3.710 | 1.520 | 5.100 | 0.00 | 8.97 | 1 | 0.279 |
| basfi | control | followup1 | 29 | 3.303 | 2.572 | 2.790 | 1.030 | 4.940 | 0.00 | 9.07 | 1 | 0.495 |
| basfi | control | followup2 | 22 | 3.552 | 2.818 | 2.585 | 1.143 | 5.278 | 0.49 | 8.97 | 0 | 0.635 |
| basmi | intervention | baseline | 40 | 1.958 | 0.809 | 1.800 | 1.400 | 2.450 | 0.60 | 4.60 | 0 | 0.721 |
| basmi | intervention | followup1 | 32 | 1.788 | 0.841 | 1.600 | 1.150 | 2.250 | 0.60 | 4.40 | 0 | 1.050 |
| basmi | intervention | followup2 | 30 | 2.260 | 1.121 | 2.000 | 1.400 | 3.000 | 0.40 | 4.80 | 0 | 0.280 |
| basmi | control | baseline | 29 | 1.510 | 1.323 | 1.600 | 0.200 | 2.200 | 0.00 | 4.80 | 4 | 0.804 |
| basmi | control | followup1 | 29 | 1.779 | 1.188 | 1.800 | 0.800 | 2.400 | 0.20 | 5.00 | 0 | 0.692 |
| basmi | control | followup2 | 21 | 2.286 | 1.454 | 2.200 | 1.400 | 2.600 | 0.20 | 6.20 | 0 | 1.243 |
| bsa_sport | intervention | baseline | 28 | 189.634 | 164.584 | 150.000 | 77.812 | 228.750 | 37.50 | 765.00 | 0 | 1.963 |
| bsa_sport | intervention | followup1 | 28 | 257.098 | 313.179 | 168.125 | 97.500 | 277.500 | 15.00 | 1440.00 | 0 | 2.598 |
| bsa_sport | intervention | followup2 | 25 | 294.750 | 365.511 | 210.000 | 90.000 | 330.000 | 22.50 | 1820.00 | 0 | 3.071 |
| bsa_sport | intervention | followup3 | 10 | 401.125 | 302.982 | 350.000 | 195.000 | 500.312 | 60.00 | 1112.50 | 0 | 1.271 |
| bsa_sport | control | baseline | 17 | 207.206 | 146.868 | 180.000 | 95.000 | 240.000 | 60.00 | 650.00 | 0 | 1.741 |
| bsa_sport | control | followup1 | 20 | 195.300 | 210.605 | 112.500 | 75.000 | 202.500 | 30.00 | 810.00 | 0 | 1.889 |
| bsa_sport | control | followup2 | 10 | 162.250 | 158.642 | 115.000 | 63.750 | 170.625 | 20.00 | 525.00 | 0 | 1.394 |
| pain_detect | intervention | baseline | 39 | 11.077 | 5.997 | 10.000 | 6.500 | 15.000 | 0.00 | 25.00 | 1 | 0.441 |
| pain_detect | intervention | followup1 | 32 | 8.875 | 6.354 | 8.000 | 4.000 | 12.000 | 0.00 | 27.00 | 1 | 0.863 |
| pain_detect | intervention | followup2 | 32 | 7.438 | 5.524 | 7.000 | 4.000 | 10.250 | 0.00 | 23.00 | 3 | 0.956 |
| pain_detect | intervention | followup3 | 18 | 7.944 | 4.646 | 8.000 | 4.250 | 10.000 | 1.00 | 18.00 | 0 | 0.427 |
| pain_detect | control | baseline | 29 | 13.138 | 6.664 | 12.000 | 9.000 | 18.000 | 0.00 | 28.00 | 1 | 0.309 |
| pain_detect | control | followup1 | 29 | 11.483 | 6.561 | 12.000 | 6.000 | 14.000 | 1.00 | 28.00 | 0 | 0.849 |
| pain_detect | control | followup2 | 22 | 11.864 | 6.930 | 10.500 | 8.000 | 15.500 | 2.00 | 29.00 | 0 | 0.980 |
| patient_assessment_disease_activity | intervention | baseline | 39 | 4.667 | 2.388 | 5.000 | 2.000 | 7.000 | 1.00 | 9.00 | 0 | 0.002 |
| patient_assessment_disease_activity | intervention | followup1 | 32 | 3.500 | 2.125 | 3.000 | 2.000 | 5.000 | 1.00 | 8.00 | 0 | 0.574 |
| patient_assessment_disease_activity | intervention | followup2 | 32 | 3.594 | 2.326 | 3.000 | 1.750 | 6.000 | 1.00 | 9.00 | 0 | 0.567 |
| patient_assessment_disease_activity | intervention | followup3 | 18 | 3.556 | 2.175 | 3.000 | 2.000 | 5.000 | 0.00 | 7.00 | 1 | 0.099 |
| patient_assessment_disease_activity | control | baseline | 29 | 5.103 | 2.273 | 5.000 | 3.000 | 7.000 | 1.00 | 10.00 | 0 | 0.112 |
| patient_assessment_disease_activity | control | followup1 | 29 | 4.276 | 1.688 | 5.000 | 3.000 | 5.000 | 1.00 | 8.00 | 0 | -0.171 |
| patient_assessment_disease_activity | control | followup2 | 22 | 4.318 | 2.079 | 4.000 | 3.000 | 5.750 | 1.00 | 9.00 | 0 | 0.540 |
| patient_assessment_well_bein | intervention | baseline | 39 | 4.308 | 2.284 | 5.000 | 2.500 | 6.000 | 0.00 | 9.00 | 2 | -0.076 |
| patient_assessment_well_bein | intervention | followup1 | 32 | 3.969 | 2.221 | 4.000 | 2.000 | 5.250 | 0.00 | 8.00 | 1 | 0.237 |
| patient_assessment_well_bein | intervention | followup2 | 32 | 3.688 | 2.442 | 3.000 | 1.750 | 6.000 | 0.00 | 9.00 | 1 | 0.383 |
| patient_assessment_well_bein | intervention | followup3 | 18 | 4.056 | 2.508 | 5.000 | 2.000 | 6.000 | 0.00 | 8.00 | 2 | -0.226 |
| patient_assessment_well_bein | control | baseline | 29 | 5.241 | 2.278 | 6.000 | 3.000 | 7.000 | 0.00 | 9.00 | 1 | -0.598 |
| patient_assessment_well_bein | control | followup1 | 29 | 4.483 | 1.957 | 5.000 | 3.000 | 6.000 | 0.00 | 9.00 | 1 | -0.323 |
| patient_assessment_well_bein | control | followup2 | 22 | 4.773 | 1.716 | 5.000 | 4.000 | 6.000 | 1.00 | 7.00 | 0 | -0.391 |
| psqi | intervention | baseline | 39 | 7.615 | 3.566 | 7.000 | 5.000 | 9.000 | 0.00 | 16.00 | 1 | 0.437 |
| psqi | intervention | followup1 | 32 | 6.688 | 3.711 | 6.000 | 4.000 | 10.000 | 1.00 | 15.00 | 0 | 0.636 |
| psqi | intervention | followup2 | 31 | 6.419 | 3.500 | 6.000 | 4.500 | 8.000 | 2.00 | 17.00 | 0 | 1.042 |
| psqi | intervention | followup3 | 18 | 7.500 | 3.761 | 7.000 | 4.250 | 9.500 | 3.00 | 16.00 | 0 | 0.969 |
| psqi | control | baseline | 29 | 10.034 | 3.822 | 10.000 | 7.000 | 13.000 | 4.00 | 19.00 | 0 | 0.313 |
| psqi | control | followup1 | 29 | 8.966 | 4.777 | 7.000 | 5.000 | 12.000 | 3.00 | 21.00 | 0 | 0.806 |
| psqi | control | followup2 | 22 | 9.909 | 4.208 | 9.000 | 7.000 | 12.750 | 2.00 | 18.00 | 0 | 0.426 |
| sf_36_physical | intervention | baseline | 39 | 40.576 | 10.107 | 42.240 | 31.970 | 49.590 | 17.85 | 57.54 | 0 | -0.209 |
| sf_36_physical | intervention | followup1 | 30 | 44.020 | 8.111 | 46.060 | 38.095 | 49.513 | 25.28 | 57.62 | 0 | -0.466 |
| sf_36_physical | intervention | followup2 | 39 | 43.575 | 8.578 | 44.460 | 37.890 | 50.310 | 24.88 | 56.20 | 0 | -0.361 |
| sf_36_physical | intervention | followup3 | 17 | 44.334 | 10.319 | 45.730 | 34.910 | 53.160 | 27.59 | 58.03 | 0 | -0.217 |
| sf_36_physical | control | baseline | 29 | 38.004 | 9.303 | 35.380 | 30.600 | 47.720 | 23.71 | 51.20 | 0 | 0.090 |
| sf_36_physical | control | followup1 | 29 | 40.288 | 8.798 | 40.340 | 33.240 | 47.730 | 23.64 | 56.38 | 0 | -0.083 |
| sf_36_physical | control | followup2 | 22 | 38.452 | 10.753 | 37.890 | 31.657 | 47.475 | 18.62 | 57.86 | 0 | 0.021 |
| sf_36_psychological | intervention | baseline | 39 | 42.088 | 12.304 | 43.150 | 32.645 | 51.010 | 15.68 | 64.08 | 0 | -0.034 |
| sf_36_psychological | intervention | followup1 | 30 | 42.800 | 12.495 | 46.705 | 34.580 | 50.930 | 16.34 | 57.62 | 0 | -0.837 |
| sf_36_psychological | intervention | followup2 | 39 | 45.038 | 10.625 | 47.750 | 40.260 | 53.535 | 16.27 | 57.68 | 0 | -1.094 |
| sf_36_psychological | intervention | followup3 | 17 | 42.966 | 9.184 | 42.190 | 36.580 | 46.740 | 30.71 | 64.59 | 0 | 0.732 |
| sf_36_psychological | control | baseline | 29 | 44.429 | 10.790 | 46.600 | 35.180 | 51.620 | 26.81 | 66.61 | 0 | -0.035 |
| sf_36_psychological | control | followup1 | 29 | 45.773 | 12.465 | 46.470 | 35.350 | 55.620 | 19.41 | 62.52 | 0 | -0.452 |
| sf_36_psychological | control | followup2 | 22 | 43.346 | 9.422 | 43.535 | 37.158 | 51.615 | 25.39 | 57.50 | 0 | -0.266 |
| vrs_back_pain | intervention | baseline | 39 | 4.128 | 2.577 | 4.000 | 2.000 | 6.000 | 0.00 | 9.00 | 1 | 0.277 |
| vrs_back_pain | intervention | followup1 | 32 | 3.625 | 2.324 | 3.000 | 1.750 | 6.000 | 0.00 | 8.00 | 2 | 0.183 |
| vrs_back_pain | intervention | followup2 | 32 | 3.594 | 2.638 | 3.000 | 1.000 | 6.000 | 0.00 | 8.00 | 3 | 0.214 |
| vrs_back_pain | intervention | followup3 | 18 | 3.722 | 2.845 | 4.000 | 1.000 | 6.000 | 0.00 | 8.00 | 2 | 0.179 |
| vrs_back_pain | control | baseline | 29 | 5.172 | 2.421 | 6.000 | 3.000 | 7.000 | 1.00 | 9.00 | 0 | -0.251 |
| vrs_back_pain | control | followup1 | 29 | 5.103 | 2.242 | 5.000 | 3.000 | 7.000 | 1.00 | 9.00 | 0 | -0.383 |
| vrs_back_pain | control | followup2 | 22 | 4.682 | 2.533 | 4.000 | 2.250 | 6.750 | 1.00 | 10.00 | 0 | 0.457 |
| vrs_generally | intervention | baseline | 39 | 3.667 | 2.263 | 3.000 | 2.000 | 6.000 | 0.00 | 9.00 | 1 | 0.255 |
| vrs_generally | intervention | followup1 | 32 | 3.625 | 2.338 | 3.000 | 1.750 | 6.000 | 0.00 | 8.00 | 1 | 0.232 |
| vrs_generally | intervention | followup2 | 32 | 3.312 | 2.250 | 3.000 | 1.000 | 5.000 | 0.00 | 8.00 | 2 | 0.363 |
| vrs_generally | intervention | followup3 | 18 | 3.333 | 2.635 | 3.000 | 1.000 | 5.000 | 0.00 | 8.00 | 2 | 0.302 |
| vrs_generally | control | baseline | 29 | 4.966 | 1.880 | 5.000 | 4.000 | 6.000 | 1.00 | 8.00 | 0 | -0.639 |
| vrs_generally | control | followup1 | 29 | 4.379 | 1.840 | 5.000 | 3.000 | 6.000 | 1.00 | 8.00 | 0 | -0.259 |
| vrs_generally | control | followup2 | 22 | 4.455 | 1.969 | 4.000 | 3.000 | 6.000 | 1.00 | 7.00 | 0 | -0.084 |

No rows.

## STEP 4. Longitudinal models

### 4.1 Analysis strategy

- Legacy model: unadjusted random-intercept LMM using all available
  visits, including intervention-only FU3. Used solely to compare
  against the original submitted results. The absent control FU3 cell is
  non-estimable and is never interpreted. The original within-group
  Tukey families are reproduced explicitly. Degrees of freedom use the
  Satterthwaite approximation throughout this revision; the legacy
  output may differ if the original emmeans installation used
  Kenward-Roger.
- Comparative unadjusted model: BL, FU1, FU2 only.
- Comparative adjusted model: same visits, fixed group, visit and
  group-by-visit interaction, random participant intercept, and baseline
  age, sex, BMI. Covariates are fixed at baseline, not time-varying.
  Adjustment is provisional and not based on baseline p-values.
- Trajectory-adjusted sensitivity (v03): adds visit-by-age, visit-by-sex
  and visit-by-BMI terms to the core model. Covariates remain baseline
  measurements. This allows differences in longitudinal change
  associated with baseline covariates rather than only common additive
  level shifts. The original adjusted core is retained for comparison.
- Expanded sensitivity: adds baseline BASFI, PSQI and general pain,
  except when the covariate is the outcome itself. This checks
  sensitivity to the imbalances explicitly raised by Reviewer 2.
  Complete baseline covariates are required for adjusted models; no
  automatic stepwise selection.
- Primary comparative contrast for this revision: (IG follow-up minus IG
  baseline) minus (CG follow-up minus CG baseline) at FU1 and FU2. A
  joint 2-df test of the two differences-in-change is also reported.
  This is not a prospectively specified primary endpoint.
- Additional sensitivity: post-baseline ANCOVA-type LMM with baseline
  outcome, age, sex and BMI, and complete-visit sensitivity using the
  core adjusted model. FU3 is analyzed separately within IG and is
  noncomparative.

All models report pointwise 95% CIs and raw p-values. For presentation,
p-values below 0.001 are displayed as \<0.001, p-values above 0.999 as
\>0.999, and other p-values to three decimal places. Calculations use
unrounded numeric p-values. Holm adjustment is applied across the 12
Table 3 outcomes and both follow-up contrasts (24 intended tests),
separately for each model specification; global interaction tests form a
separate 12-test family. Within-group and cross-sectional contrasts are
secondary, with separate Holm families. Non-estimable or failed tests
remain missing, and planned family sizes are retained. Results are
exploratory; adjustment cannot eliminate unmeasured confounding.
Gaussian LMMs assume conditional residual behavior and an appropriate
covariance structure, not normally distributed raw scores. Model
diagnostics and a log1p BSA-Sport sensitivity are included below.

### 4.2 Fit models and inspect model-specific denominators

| outcome | model | n_ids | n_rows | n_ig | n_cg | covariates | singular | dropped_fixed | warnings | error |
|:---|:---|---:|---:|---:|---:|:---|:---|---:|:---|:---|
| vrs_generally | legacy_all_visits | 69 | 201 | 40 | 29 |  | FALSE | 1 | fixed-effect model matrix is rank deficient so dropping 1 column / coefficient | NA |
| vrs_generally | unadjusted_comparative | 69 | 183 | 40 | 29 |  | FALSE | 0 |  | NA |
| vrs_generally | adjusted_core | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| vrs_generally | adjusted_expanded | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl, basfi_bl, psqi_bl | FALSE | 0 |  | NA |
| vrs_generally | complete_visits | 50 | 150 | 28 | 22 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| vrs_generally | baseline_ancova | 60 | 110 | 31 | 29 | age_bl, sex_bl, bmi_bl, baseline_value | FALSE | 0 |  | NA |
| vrs_generally | ig_fu3_only | 40 | 121 | 40 | 0 |  | FALSE | 0 |  | NA |
| vrs_generally | adjusted_trajectory | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| vrs_back_pain | legacy_all_visits | 69 | 201 | 40 | 29 |  | FALSE | 1 | fixed-effect model matrix is rank deficient so dropping 1 column / coefficient | NA |
| vrs_back_pain | unadjusted_comparative | 69 | 183 | 40 | 29 |  | FALSE | 0 |  | NA |
| vrs_back_pain | adjusted_core | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| vrs_back_pain | adjusted_expanded | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl, basfi_bl, psqi_bl, pain_bl | FALSE | 0 |  | NA |
| vrs_back_pain | complete_visits | 50 | 150 | 28 | 22 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| vrs_back_pain | baseline_ancova | 60 | 110 | 31 | 29 | age_bl, sex_bl, bmi_bl, baseline_value | FALSE | 0 |  | NA |
| vrs_back_pain | ig_fu3_only | 40 | 121 | 40 | 0 |  | FALSE | 0 |  | NA |
| vrs_back_pain | adjusted_trajectory | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| pain_detect | legacy_all_visits | 69 | 201 | 40 | 29 |  | FALSE | 1 | fixed-effect model matrix is rank deficient so dropping 1 column / coefficient | NA |
| pain_detect | unadjusted_comparative | 69 | 183 | 40 | 29 |  | FALSE | 0 |  | NA |
| pain_detect | adjusted_core | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| pain_detect | adjusted_expanded | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl, basfi_bl, psqi_bl, pain_bl | FALSE | 0 |  | NA |
| pain_detect | complete_visits | 50 | 150 | 28 | 22 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| pain_detect | baseline_ancova | 60 | 110 | 31 | 29 | age_bl, sex_bl, bmi_bl, baseline_value | FALSE | 0 |  | NA |
| pain_detect | ig_fu3_only | 40 | 121 | 40 | 0 |  | FALSE | 0 |  | NA |
| pain_detect | adjusted_trajectory | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| basmi | legacy_all_visits | 69 | 181 | 40 | 29 |  | FALSE | 0 |  | NA |
| basmi | unadjusted_comparative | 69 | 181 | 40 | 29 |  | FALSE | 0 |  | NA |
| basmi | adjusted_core | 64 | 170 | 35 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| basmi | adjusted_expanded | 64 | 170 | 35 | 29 | age_bl, sex_bl, bmi_bl, basfi_bl, psqi_bl, pain_bl | FALSE | 0 |  | NA |
| basmi | complete_visits | 48 | 144 | 27 | 21 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| basmi | baseline_ancova | 58 | 106 | 29 | 29 | age_bl, sex_bl, bmi_bl, baseline_value | FALSE | 0 |  | NA |
| basmi | ig_fu3_only | 40 | 102 | 40 | 0 |  | FALSE | 0 |  | NA |
| basmi | adjusted_trajectory | 64 | 170 | 35 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| basfi | legacy_all_visits | 68 | 196 | 39 | 29 |  | FALSE | 1 | fixed-effect model matrix is rank deficient so dropping 1 column / coefficient | NA |
| basfi | unadjusted_comparative | 68 | 179 | 39 | 29 |  | FALSE | 0 |  | NA |
| basfi | adjusted_core | 66 | 173 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| basfi | adjusted_expanded | 66 | 173 | 37 | 29 | age_bl, sex_bl, bmi_bl, psqi_bl, pain_bl | FALSE | 0 |  | NA |
| basfi | complete_visits | 49 | 147 | 27 | 22 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| basfi | baseline_ancova | 58 | 107 | 29 | 29 | age_bl, sex_bl, bmi_bl, baseline_value | FALSE | 0 |  | NA |
| basfi | ig_fu3_only | 39 | 116 | 39 | 0 |  | FALSE | 0 |  | NA |
| basfi | adjusted_trajectory | 66 | 173 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| bsa_sport | legacy_all_visits | 55 | 138 | 32 | 23 |  | FALSE | 1 | fixed-effect model matrix is rank deficient so dropping 1 column / coefficient | NA |
| bsa_sport | unadjusted_comparative | 55 | 128 | 32 | 23 |  | FALSE | 0 |  | NA |
| bsa_sport | adjusted_core | 53 | 122 | 30 | 23 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| bsa_sport | adjusted_expanded | 53 | 122 | 30 | 23 | age_bl, sex_bl, bmi_bl, basfi_bl, psqi_bl, pain_bl | FALSE | 0 |  | NA |
| bsa_sport | complete_visits | 25 | 75 | 20 | 5 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| bsa_sport | baseline_ancova | 39 | 64 | 23 | 16 | age_bl, sex_bl, bmi_bl, baseline_value | TRUE | 0 | boundary (singular) fit: see help(‘isSingular’) | NA |
| bsa_sport | ig_fu3_only | 32 | 91 | 32 | 0 |  | FALSE | 0 |  | NA |
| bsa_sport | adjusted_trajectory | 53 | 122 | 30 | 23 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| patient_assessment_well_bein | legacy_all_visits | 69 | 201 | 40 | 29 |  | FALSE | 1 | fixed-effect model matrix is rank deficient so dropping 1 column / coefficient | NA |
| patient_assessment_well_bein | unadjusted_comparative | 69 | 183 | 40 | 29 |  | FALSE | 0 |  | NA |
| patient_assessment_well_bein | adjusted_core | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| patient_assessment_well_bein | adjusted_expanded | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl, basfi_bl, psqi_bl, pain_bl | FALSE | 0 |  | NA |
| patient_assessment_well_bein | complete_visits | 50 | 150 | 28 | 22 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| patient_assessment_well_bein | baseline_ancova | 60 | 110 | 31 | 29 | age_bl, sex_bl, bmi_bl, baseline_value | FALSE | 0 |  | NA |
| patient_assessment_well_bein | ig_fu3_only | 40 | 121 | 40 | 0 |  | FALSE | 0 |  | NA |
| patient_assessment_well_bein | adjusted_trajectory | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| sf_36_physical | legacy_all_visits | 71 | 205 | 42 | 29 |  | FALSE | 1 | fixed-effect model matrix is rank deficient so dropping 1 column / coefficient | NA |
| sf_36_physical | unadjusted_comparative | 71 | 188 | 42 | 29 |  | FALSE | 0 |  | NA |
| sf_36_physical | adjusted_core | 66 | 179 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| sf_36_physical | adjusted_expanded | 66 | 179 | 37 | 29 | age_bl, sex_bl, bmi_bl, basfi_bl, psqi_bl, pain_bl | FALSE | 0 |  | NA |
| sf_36_physical | complete_visits | 50 | 150 | 28 | 22 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| sf_36_physical | baseline_ancova | 63 | 113 | 34 | 29 | age_bl, sex_bl, bmi_bl, baseline_value | FALSE | 0 |  | NA |
| sf_36_physical | ig_fu3_only | 42 | 125 | 42 | 0 |  | FALSE | 0 |  | NA |
| sf_36_physical | adjusted_trajectory | 66 | 179 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| sf_36_psychological | legacy_all_visits | 71 | 205 | 42 | 29 |  | FALSE | 1 | fixed-effect model matrix is rank deficient so dropping 1 column / coefficient | NA |
| sf_36_psychological | unadjusted_comparative | 71 | 188 | 42 | 29 |  | FALSE | 0 |  | NA |
| sf_36_psychological | adjusted_core | 66 | 179 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| sf_36_psychological | adjusted_expanded | 66 | 179 | 37 | 29 | age_bl, sex_bl, bmi_bl, basfi_bl, psqi_bl, pain_bl | FALSE | 0 |  | NA |
| sf_36_psychological | complete_visits | 50 | 150 | 28 | 22 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| sf_36_psychological | baseline_ancova | 63 | 113 | 34 | 29 | age_bl, sex_bl, bmi_bl, baseline_value | FALSE | 0 |  | NA |
| sf_36_psychological | ig_fu3_only | 42 | 125 | 42 | 0 |  | FALSE | 0 |  | NA |
| sf_36_psychological | adjusted_trajectory | 66 | 179 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| psqi | legacy_all_visits | 68 | 200 | 39 | 29 |  | FALSE | 1 | fixed-effect model matrix is rank deficient so dropping 1 column / coefficient | NA |
| psqi | unadjusted_comparative | 68 | 182 | 39 | 29 |  | FALSE | 0 |  | NA |
| psqi | adjusted_core | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| psqi | adjusted_expanded | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl, basfi_bl, pain_bl | FALSE | 0 |  | NA |
| psqi | complete_visits | 50 | 150 | 28 | 22 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| psqi | baseline_ancova | 60 | 110 | 31 | 29 | age_bl, sex_bl, bmi_bl, baseline_value | FALSE | 0 |  | NA |
| psqi | ig_fu3_only | 39 | 120 | 39 | 0 |  | FALSE | 0 |  | NA |
| psqi | adjusted_trajectory | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| patient_assessment_disease_activity | legacy_all_visits | 69 | 201 | 40 | 29 |  | FALSE | 1 | fixed-effect model matrix is rank deficient so dropping 1 column / coefficient | NA |
| patient_assessment_disease_activity | unadjusted_comparative | 69 | 183 | 40 | 29 |  | FALSE | 0 |  | NA |
| patient_assessment_disease_activity | adjusted_core | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| patient_assessment_disease_activity | adjusted_expanded | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl, basfi_bl, psqi_bl, pain_bl | FALSE | 0 |  | NA |
| patient_assessment_disease_activity | complete_visits | 50 | 150 | 28 | 22 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| patient_assessment_disease_activity | baseline_ancova | 60 | 110 | 31 | 29 | age_bl, sex_bl, bmi_bl, baseline_value | FALSE | 0 |  | NA |
| patient_assessment_disease_activity | ig_fu3_only | 40 | 121 | 40 | 0 |  | FALSE | 0 |  | NA |
| patient_assessment_disease_activity | adjusted_trajectory | 66 | 176 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| basdai | legacy_all_visits | 68 | 196 | 39 | 29 |  | FALSE | 1 | fixed-effect model matrix is rank deficient so dropping 1 column / coefficient | NA |
| basdai | unadjusted_comparative | 68 | 179 | 39 | 29 |  | FALSE | 0 |  | NA |
| basdai | adjusted_core | 66 | 173 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| basdai | adjusted_expanded | 66 | 173 | 37 | 29 | age_bl, sex_bl, bmi_bl, basfi_bl, psqi_bl, pain_bl | FALSE | 0 |  | NA |
| basdai | complete_visits | 49 | 147 | 27 | 22 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| basdai | baseline_ancova | 58 | 107 | 29 | 29 | age_bl, sex_bl, bmi_bl, baseline_value | FALSE | 0 |  | NA |
| basdai | ig_fu3_only | 39 | 116 | 39 | 0 |  | FALSE | 0 |  | NA |
| basdai | adjusted_trajectory | 66 | 173 | 37 | 29 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |
| bsa_sport | bsa_log1p | 53 | 122 | 30 | 23 | age_bl, sex_bl, bmi_bl | FALSE | 0 |  | NA |

| outcome | model | group | baseline | followup1 | followup2 |
|:---|:---|:---|---:|---:|---:|
| vrs_generally | adjusted_core | intervention | 37 | 30 | 29 |
| vrs_generally | adjusted_core | control | 29 | 29 | 22 |
| vrs_generally | adjusted_expanded | intervention | 37 | 30 | 29 |
| vrs_generally | adjusted_expanded | control | 29 | 29 | 22 |
| vrs_generally | adjusted_trajectory | intervention | 37 | 30 | 29 |
| vrs_generally | adjusted_trajectory | control | 29 | 29 | 22 |
| vrs_back_pain | adjusted_core | intervention | 37 | 30 | 29 |
| vrs_back_pain | adjusted_core | control | 29 | 29 | 22 |
| vrs_back_pain | adjusted_expanded | intervention | 37 | 30 | 29 |
| vrs_back_pain | adjusted_expanded | control | 29 | 29 | 22 |
| vrs_back_pain | adjusted_trajectory | intervention | 37 | 30 | 29 |
| vrs_back_pain | adjusted_trajectory | control | 29 | 29 | 22 |
| pain_detect | adjusted_core | intervention | 37 | 30 | 29 |
| pain_detect | adjusted_core | control | 29 | 29 | 22 |
| pain_detect | adjusted_expanded | intervention | 37 | 30 | 29 |
| pain_detect | adjusted_expanded | control | 29 | 29 | 22 |
| pain_detect | adjusted_trajectory | intervention | 37 | 30 | 29 |
| pain_detect | adjusted_trajectory | control | 29 | 29 | 22 |
| basmi | adjusted_core | intervention | 35 | 29 | 27 |
| basmi | adjusted_core | control | 29 | 29 | 21 |
| basmi | adjusted_expanded | intervention | 35 | 29 | 27 |
| basmi | adjusted_expanded | control | 29 | 29 | 21 |
| basmi | adjusted_trajectory | intervention | 35 | 29 | 27 |
| basmi | adjusted_trajectory | control | 29 | 29 | 21 |
| basfi | adjusted_core | intervention | 37 | 28 | 28 |
| basfi | adjusted_core | control | 29 | 29 | 22 |
| basfi | adjusted_expanded | intervention | 37 | 28 | 28 |
| basfi | adjusted_expanded | control | 29 | 29 | 22 |
| basfi | adjusted_trajectory | intervention | 37 | 28 | 28 |
| basfi | adjusted_trajectory | control | 29 | 29 | 22 |
| bsa_sport | adjusted_core | intervention | 26 | 26 | 23 |
| bsa_sport | adjusted_core | control | 17 | 20 | 10 |
| bsa_sport | adjusted_expanded | intervention | 26 | 26 | 23 |
| bsa_sport | adjusted_expanded | control | 17 | 20 | 10 |
| bsa_sport | adjusted_trajectory | intervention | 26 | 26 | 23 |
| bsa_sport | adjusted_trajectory | control | 17 | 20 | 10 |
| patient_assessment_well_bein | adjusted_core | intervention | 37 | 30 | 29 |
| patient_assessment_well_bein | adjusted_core | control | 29 | 29 | 22 |
| patient_assessment_well_bein | adjusted_expanded | intervention | 37 | 30 | 29 |
| patient_assessment_well_bein | adjusted_expanded | control | 29 | 29 | 22 |
| patient_assessment_well_bein | adjusted_trajectory | intervention | 37 | 30 | 29 |
| patient_assessment_well_bein | adjusted_trajectory | control | 29 | 29 | 22 |
| sf_36_physical | adjusted_core | intervention | 37 | 28 | 34 |
| sf_36_physical | adjusted_core | control | 29 | 29 | 22 |
| sf_36_physical | adjusted_expanded | intervention | 37 | 28 | 34 |
| sf_36_physical | adjusted_expanded | control | 29 | 29 | 22 |
| sf_36_physical | adjusted_trajectory | intervention | 37 | 28 | 34 |
| sf_36_physical | adjusted_trajectory | control | 29 | 29 | 22 |
| sf_36_psychological | adjusted_core | intervention | 37 | 28 | 34 |
| sf_36_psychological | adjusted_core | control | 29 | 29 | 22 |
| sf_36_psychological | adjusted_expanded | intervention | 37 | 28 | 34 |
| sf_36_psychological | adjusted_expanded | control | 29 | 29 | 22 |
| sf_36_psychological | adjusted_trajectory | intervention | 37 | 28 | 34 |
| sf_36_psychological | adjusted_trajectory | control | 29 | 29 | 22 |
| psqi | adjusted_core | intervention | 37 | 30 | 29 |
| psqi | adjusted_core | control | 29 | 29 | 22 |
| psqi | adjusted_expanded | intervention | 37 | 30 | 29 |
| psqi | adjusted_expanded | control | 29 | 29 | 22 |
| psqi | adjusted_trajectory | intervention | 37 | 30 | 29 |
| psqi | adjusted_trajectory | control | 29 | 29 | 22 |
| patient_assessment_disease_activity | adjusted_core | intervention | 37 | 30 | 29 |
| patient_assessment_disease_activity | adjusted_core | control | 29 | 29 | 22 |
| patient_assessment_disease_activity | adjusted_expanded | intervention | 37 | 30 | 29 |
| patient_assessment_disease_activity | adjusted_expanded | control | 29 | 29 | 22 |
| patient_assessment_disease_activity | adjusted_trajectory | intervention | 37 | 30 | 29 |
| patient_assessment_disease_activity | adjusted_trajectory | control | 29 | 29 | 22 |
| basdai | adjusted_core | intervention | 37 | 28 | 28 |
| basdai | adjusted_core | control | 29 | 29 | 22 |
| basdai | adjusted_expanded | intervention | 37 | 28 | 28 |
| basdai | adjusted_expanded | control | 29 | 29 | 22 |
| basdai | adjusted_trajectory | intervention | 37 | 28 | 28 |
| basdai | adjusted_trajectory | control | 29 | 29 | 22 |

### 4.3 Multiple comparisons

Holm adjustment is applied to raw p-values; legacy Tukey values are
reported separately and are not adjusted again. Planned family sizes:
difference-in-change 24, cross-sectional 36 (comparative and legacy),
baseline-adjusted follow-up differences 24, within-group comparative 36
per group, legacy IG 72, legacy CG 36, IG-only 72. BSA log sensitivity
is a one-outcome analysis with two comparative change contrasts; it is
not pooled with the primary models. Pointwise confidence intervals are
not simultaneous intervals.

| model | family | planned_n | n_rows | n_estimable |
|:---|:---|---:|---:|---:|
| adjusted_core | cross_sectional | 36 | 36 | 36 |
| adjusted_core | difference_in_change | 24 | 24 | 24 |
| adjusted_core | within_control | 36 | 36 | 36 |
| adjusted_core | within_intervention | 36 | 36 | 36 |
| adjusted_expanded | cross_sectional | 36 | 36 | 36 |
| adjusted_expanded | difference_in_change | 24 | 24 | 24 |
| adjusted_expanded | within_control | 36 | 36 | 36 |
| adjusted_expanded | within_intervention | 36 | 36 | 36 |
| adjusted_trajectory | cross_sectional | 36 | 36 | 36 |
| adjusted_trajectory | difference_in_change | 24 | 24 | 24 |
| adjusted_trajectory | within_control | 36 | 36 | 36 |
| adjusted_trajectory | within_intervention | 36 | 36 | 36 |
| baseline_ancova | baseline_adjusted_followup_difference | 24 | 24 | 24 |
| bsa_log1p | cross_sectional | 3 | 3 | 3 |
| bsa_log1p | difference_in_change | 2 | 2 | 2 |
| bsa_log1p | within_control | 3 | 3 | 3 |
| bsa_log1p | within_intervention | 3 | 3 | 3 |
| complete_visits | cross_sectional | 36 | 36 | 36 |
| complete_visits | difference_in_change | 24 | 24 | 24 |
| complete_visits | within_control | 36 | 36 | 36 |
| complete_visits | within_intervention | 36 | 36 | 36 |
| ig_fu3_only | within_intervention | 72 | 69 | 69 |
| legacy_all_visits | cross_sectional | 36 | 36 | 36 |
| legacy_all_visits | difference_in_change | 24 | 24 | 24 |
| legacy_all_visits | within_control | 36 | 36 | 36 |
| legacy_all_visits | within_intervention | 72 | 69 | 69 |
| unadjusted_comparative | cross_sectional | 36 | 36 | 36 |
| unadjusted_comparative | difference_in_change | 24 | 24 | 24 |
| unadjusted_comparative | within_control | 36 | 36 | 36 |
| unadjusted_comparative | within_intervention | 36 | 36 | 36 |

### 4.4 Main comparative results (R2.2, R2.9, R2.10, R2.22)

| outcome | model | df1 | df2 | F.ratio | p.value | p_holm |
|:---|:---|---:|---:|---:|:---|:---|
| vrs_generally | unadjusted_comparative | 2 | 112.11 | 0.690 | 0.504 | \>0.999 |
| vrs_generally | adjusted_core | 2 | 107.74 | 0.538 | 0.586 | \>0.999 |
| vrs_generally | adjusted_expanded | 2 | 111.38 | 0.824 | 0.441 | \>0.999 |
| vrs_generally | adjusted_trajectory | 2 | 102.30 | 0.325 | 0.723 | \>0.999 |
| vrs_back_pain | unadjusted_comparative | 2 | 113.55 | 0.456 | 0.635 | \>0.999 |
| vrs_back_pain | adjusted_core | 2 | 108.61 | 0.417 | 0.660 | \>0.999 |
| vrs_back_pain | adjusted_expanded | 2 | 113.57 | 0.461 | 0.632 | \>0.999 |
| vrs_back_pain | adjusted_trajectory | 2 | 103.13 | 0.652 | 0.523 | \>0.999 |
| pain_detect | unadjusted_comparative | 2 | 111.85 | 0.783 | 0.460 | \>0.999 |
| pain_detect | adjusted_core | 2 | 106.56 | 0.446 | 0.641 | \>0.999 |
| pain_detect | adjusted_expanded | 2 | 107.97 | 0.451 | 0.638 | \>0.999 |
| pain_detect | adjusted_trajectory | 2 | 100.89 | 0.457 | 0.635 | \>0.999 |
| basmi | unadjusted_comparative | 2 | 111.68 | 2.489 | 0.088 | 0.963 |
| basmi | adjusted_core | 2 | 106.72 | 3.401 | 0.037 | 0.444 |
| basmi | adjusted_expanded | 2 | 107.00 | 3.318 | 0.040 | 0.480 |
| basmi | adjusted_trajectory | 2 | 103.07 | 2.507 | 0.086 | \>0.999 |
| basfi | unadjusted_comparative | 2 | 108.63 | 0.285 | 0.752 | \>0.999 |
| basfi | adjusted_core | 2 | 104.30 | 0.207 | 0.813 | \>0.999 |
| basfi | adjusted_expanded | 2 | 105.53 | 0.160 | 0.852 | \>0.999 |
| basfi | adjusted_trajectory | 2 | 98.69 | 0.105 | 0.901 | \>0.999 |
| bsa_sport | unadjusted_comparative | 2 | 85.53 | 0.724 | 0.488 | \>0.999 |
| bsa_sport | adjusted_core | 2 | 80.71 | 0.541 | 0.584 | \>0.999 |
| bsa_sport | adjusted_expanded | 2 | 79.61 | 0.616 | 0.543 | \>0.999 |
| bsa_sport | adjusted_trajectory | 2 | 76.90 | 0.557 | 0.575 | \>0.999 |
| patient_assessment_well_bein | unadjusted_comparative | 2 | 112.37 | 0.791 | 0.456 | \>0.999 |
| patient_assessment_well_bein | adjusted_core | 2 | 108.58 | 1.081 | 0.343 | \>0.999 |
| patient_assessment_well_bein | adjusted_expanded | 2 | 111.95 | 0.982 | 0.378 | \>0.999 |
| patient_assessment_well_bein | adjusted_trajectory | 2 | 103.33 | 1.113 | 0.333 | \>0.999 |
| sf_36_physical | unadjusted_comparative | 2 | 113.64 | 0.196 | 0.822 | \>0.999 |
| sf_36_physical | adjusted_core | 2 | 109.05 | 0.199 | 0.820 | \>0.999 |
| sf_36_physical | adjusted_expanded | 2 | 111.85 | 0.235 | 0.791 | \>0.999 |
| sf_36_physical | adjusted_trajectory | 2 | 103.27 | 0.491 | 0.614 | \>0.999 |
| sf_36_psychological | unadjusted_comparative | 2 | 115.66 | 2.613 | 0.078 | 0.932 |
| sf_36_psychological | adjusted_core | 2 | 111.20 | 2.612 | 0.078 | 0.857 |
| sf_36_psychological | adjusted_expanded | 2 | 111.10 | 2.576 | 0.081 | 0.887 |
| sf_36_psychological | adjusted_trajectory | 2 | 105.58 | 2.498 | 0.087 | \>0.999 |
| psqi | unadjusted_comparative | 2 | 112.31 | 0.342 | 0.711 | \>0.999 |
| psqi | adjusted_core | 2 | 107.93 | 0.366 | 0.695 | \>0.999 |
| psqi | adjusted_expanded | 2 | 110.65 | 0.451 | 0.638 | \>0.999 |
| psqi | adjusted_trajectory | 2 | 102.57 | 0.382 | 0.683 | \>0.999 |
| patient_assessment_disease_activity | unadjusted_comparative | 2 | 112.85 | 0.431 | 0.651 | \>0.999 |
| patient_assessment_disease_activity | adjusted_core | 2 | 107.89 | 0.246 | 0.783 | \>0.999 |
| patient_assessment_disease_activity | adjusted_expanded | 2 | 112.74 | 0.147 | 0.863 | \>0.999 |
| patient_assessment_disease_activity | adjusted_trajectory | 2 | 102.09 | 0.271 | 0.763 | \>0.999 |
| basdai | unadjusted_comparative | 2 | 109.93 | 0.327 | 0.722 | \>0.999 |
| basdai | adjusted_core | 2 | 105.33 | 0.122 | 0.885 | \>0.999 |
| basdai | adjusted_expanded | 2 | 110.68 | 0.145 | 0.865 | \>0.999 |
| basdai | adjusted_trajectory | 2 | 99.72 | 0.303 | 0.740 | \>0.999 |

| outcome | model | family | contrast | estimate | lower.CL | upper.CL | df | p.value | p_holm | p_type |
|:---|:---|:---|:---|---:|---:|---:|---:|:---|:---|:---|
| vrs_generally | unadjusted_comparative | difference_in_change | IG change - CG change: followup1 vs baseline | 0.505 | -0.350 | 1.359 | 112.107 | 0.244 | \>0.999 | raw |
| vrs_generally | unadjusted_comparative | difference_in_change | IG change - CG change: followup2 vs baseline | 0.209 | -0.698 | 1.116 | 113.995 | 0.649 | \>0.999 | raw |
| vrs_generally | adjusted_core | difference_in_change | IG change - CG change: followup1 vs baseline | 0.459 | -0.419 | 1.337 | 107.738 | 0.302 | \>0.999 | raw |
| vrs_generally | adjusted_core | difference_in_change | IG change - CG change: followup2 vs baseline | 0.214 | -0.718 | 1.146 | 109.098 | 0.650 | \>0.999 | raw |
| vrs_generally | adjusted_expanded | difference_in_change | IG change - CG change: followup1 vs baseline | 0.562 | -0.306 | 1.430 | 111.384 | 0.202 | \>0.999 | raw |
| vrs_generally | adjusted_expanded | difference_in_change | IG change - CG change: followup2 vs baseline | 0.276 | -0.641 | 1.193 | 114.738 | 0.552 | \>0.999 | raw |
| vrs_generally | adjusted_trajectory | difference_in_change | IG change - CG change: followup1 vs baseline | 0.352 | -0.583 | 1.288 | 102.304 | 0.457 | \>0.999 | raw |
| vrs_generally | adjusted_trajectory | difference_in_change | IG change - CG change: followup2 vs baseline | 0.307 | -0.692 | 1.306 | 103.790 | 0.543 | \>0.999 | raw |
| vrs_back_pain | unadjusted_comparative | difference_in_change | IG change - CG change: followup1 vs baseline | -0.493 | -1.605 | 0.619 | 113.553 | 0.381 | \>0.999 | raw |
| vrs_back_pain | unadjusted_comparative | difference_in_change | IG change - CG change: followup2 vs baseline | -0.043 | -1.222 | 1.136 | 116.001 | 0.943 | \>0.999 | raw |
| vrs_back_pain | adjusted_core | difference_in_change | IG change - CG change: followup1 vs baseline | -0.324 | -1.391 | 0.744 | 108.606 | 0.549 | \>0.999 | raw |
| vrs_back_pain | adjusted_core | difference_in_change | IG change - CG change: followup2 vs baseline | 0.193 | -0.941 | 1.326 | 110.177 | 0.737 | \>0.999 | raw |
| vrs_back_pain | adjusted_expanded | difference_in_change | IG change - CG change: followup1 vs baseline | -0.304 | -1.355 | 0.747 | 113.574 | 0.568 | \>0.999 | raw |
| vrs_back_pain | adjusted_expanded | difference_in_change | IG change - CG change: followup2 vs baseline | 0.239 | -0.869 | 1.346 | 117.471 | 0.670 | \>0.999 | raw |
| vrs_back_pain | adjusted_trajectory | difference_in_change | IG change - CG change: followup1 vs baseline | -0.459 | -1.602 | 0.684 | 103.126 | 0.428 | \>0.999 | raw |
| vrs_back_pain | adjusted_trajectory | difference_in_change | IG change - CG change: followup2 vs baseline | 0.226 | -0.995 | 1.446 | 104.858 | 0.715 | \>0.999 | raw |
| pain_detect | unadjusted_comparative | difference_in_change | IG change - CG change: followup1 vs baseline | -0.212 | -2.197 | 1.774 | 111.848 | 0.833 | \>0.999 | raw |
| pain_detect | unadjusted_comparative | difference_in_change | IG change - CG change: followup2 vs baseline | -1.270 | -3.381 | 0.842 | 112.975 | 0.236 | \>0.999 | raw |
| pain_detect | adjusted_core | difference_in_change | IG change - CG change: followup1 vs baseline | 0.165 | -1.798 | 2.128 | 106.558 | 0.868 | \>0.999 | raw |
| pain_detect | adjusted_core | difference_in_change | IG change - CG change: followup2 vs baseline | -0.788 | -2.876 | 1.299 | 107.285 | 0.456 | \>0.999 | raw |
| pain_detect | adjusted_expanded | difference_in_change | IG change - CG change: followup1 vs baseline | 0.179 | -1.777 | 2.134 | 107.969 | 0.857 | \>0.999 | raw |
| pain_detect | adjusted_expanded | difference_in_change | IG change - CG change: followup2 vs baseline | -0.780 | -2.858 | 1.298 | 108.987 | 0.458 | \>0.999 | raw |
| pain_detect | adjusted_trajectory | difference_in_change | IG change - CG change: followup1 vs baseline | 0.469 | -1.656 | 2.594 | 100.890 | 0.662 | \>0.999 | raw |
| pain_detect | adjusted_trajectory | difference_in_change | IG change - CG change: followup2 vs baseline | -0.635 | -2.908 | 1.638 | 101.704 | 0.581 | \>0.999 | raw |
| basmi | unadjusted_comparative | difference_in_change | IG change - CG change: followup1 vs baseline | -0.429 | -0.866 | 0.007 | 111.684 | 0.054 | \>0.999 | raw |
| basmi | unadjusted_comparative | difference_in_change | IG change - CG change: followup2 vs baseline | -0.442 | -0.914 | 0.029 | 113.265 | 0.066 | \>0.999 | raw |
| basmi | adjusted_core | difference_in_change | IG change - CG change: followup1 vs baseline | -0.429 | -0.838 | -0.019 | 106.722 | 0.040 | 0.927 | raw |
| basmi | adjusted_core | difference_in_change | IG change - CG change: followup2 vs baseline | -0.523 | -0.964 | -0.082 | 108.754 | 0.020 | 0.491 | raw |
| basmi | adjusted_expanded | difference_in_change | IG change - CG change: followup1 vs baseline | -0.413 | -0.822 | -0.004 | 106.996 | 0.048 | \>0.999 | raw |
| basmi | adjusted_expanded | difference_in_change | IG change - CG change: followup2 vs baseline | -0.522 | -0.961 | -0.083 | 109.426 | 0.020 | 0.488 | raw |
| basmi | adjusted_trajectory | difference_in_change | IG change - CG change: followup1 vs baseline | -0.367 | -0.819 | 0.084 | 103.067 | 0.110 | \>0.999 | raw |
| basmi | adjusted_trajectory | difference_in_change | IG change - CG change: followup2 vs baseline | -0.514 | -0.997 | -0.032 | 104.566 | 0.037 | 0.883 | raw |
| basfi | unadjusted_comparative | difference_in_change | IG change - CG change: followup1 vs baseline | 0.102 | -0.529 | 0.733 | 108.625 | 0.749 | \>0.999 | raw |
| basfi | unadjusted_comparative | difference_in_change | IG change - CG change: followup2 vs baseline | -0.154 | -0.821 | 0.513 | 109.112 | 0.648 | \>0.999 | raw |
| basfi | adjusted_core | difference_in_change | IG change - CG change: followup1 vs baseline | 0.133 | -0.518 | 0.785 | 104.301 | 0.686 | \>0.999 | raw |
| basfi | adjusted_core | difference_in_change | IG change - CG change: followup2 vs baseline | -0.089 | -0.777 | 0.599 | 104.809 | 0.798 | \>0.999 | raw |
| basfi | adjusted_expanded | difference_in_change | IG change - CG change: followup1 vs baseline | 0.125 | -0.524 | 0.774 | 105.532 | 0.704 | \>0.999 | raw |
| basfi | adjusted_expanded | difference_in_change | IG change - CG change: followup2 vs baseline | -0.068 | -0.752 | 0.617 | 106.515 | 0.845 | \>0.999 | raw |
| basfi | adjusted_trajectory | difference_in_change | IG change - CG change: followup1 vs baseline | 0.101 | -0.592 | 0.794 | 98.687 | 0.773 | \>0.999 | raw |
| basfi | adjusted_trajectory | difference_in_change | IG change - CG change: followup2 vs baseline | 0.167 | -0.575 | 0.910 | 99.350 | 0.656 | \>0.999 | raw |
| bsa_sport | unadjusted_comparative | difference_in_change | IG change - CG change: followup1 vs baseline | 72.168 | -112.189 | 256.525 | 85.533 | 0.439 | \>0.999 | raw |
| bsa_sport | unadjusted_comparative | difference_in_change | IG change - CG change: followup2 vs baseline | 127.846 | -88.622 | 344.314 | 96.300 | 0.244 | \>0.999 | raw |
| bsa_sport | adjusted_core | difference_in_change | IG change - CG change: followup1 vs baseline | 83.541 | -105.375 | 272.457 | 80.713 | 0.382 | \>0.999 | raw |
| bsa_sport | adjusted_core | difference_in_change | IG change - CG change: followup2 vs baseline | 99.490 | -121.262 | 320.241 | 90.617 | 0.373 | \>0.999 | raw |
| bsa_sport | adjusted_expanded | difference_in_change | IG change - CG change: followup1 vs baseline | 87.159 | -102.901 | 277.220 | 79.609 | 0.364 | \>0.999 | raw |
| bsa_sport | adjusted_expanded | difference_in_change | IG change - CG change: followup2 vs baseline | 109.526 | -112.800 | 331.852 | 89.695 | 0.330 | \>0.999 | raw |
| bsa_sport | adjusted_trajectory | difference_in_change | IG change - CG change: followup1 vs baseline | 101.987 | -97.566 | 301.541 | 76.902 | 0.312 | \>0.999 | raw |
| bsa_sport | adjusted_trajectory | difference_in_change | IG change - CG change: followup2 vs baseline | 78.914 | -143.540 | 301.368 | 84.454 | 0.483 | \>0.999 | raw |
| patient_assessment_well_bein | unadjusted_comparative | difference_in_change | IG change - CG change: followup1 vs baseline | 0.426 | -0.513 | 1.364 | 112.367 | 0.371 | \>0.999 | raw |
| patient_assessment_well_bein | unadjusted_comparative | difference_in_change | IG change - CG change: followup2 vs baseline | -0.185 | -1.180 | 0.810 | 114.543 | 0.713 | \>0.999 | raw |
| patient_assessment_well_bein | adjusted_core | difference_in_change | IG change - CG change: followup1 vs baseline | 0.572 | -0.361 | 1.504 | 108.580 | 0.227 | \>0.999 | raw |
| patient_assessment_well_bein | adjusted_core | difference_in_change | IG change - CG change: followup2 vs baseline | -0.089 | -1.079 | 0.901 | 110.015 | 0.859 | \>0.999 | raw |
| patient_assessment_well_bein | adjusted_expanded | difference_in_change | IG change - CG change: followup1 vs baseline | 0.554 | -0.369 | 1.477 | 111.946 | 0.237 | \>0.999 | raw |
| patient_assessment_well_bein | adjusted_expanded | difference_in_change | IG change - CG change: followup2 vs baseline | -0.058 | -1.034 | 0.919 | 114.708 | 0.907 | \>0.999 | raw |
| patient_assessment_well_bein | adjusted_trajectory | difference_in_change | IG change - CG change: followup1 vs baseline | 0.551 | -0.445 | 1.547 | 103.328 | 0.275 | \>0.999 | raw |
| patient_assessment_well_bein | adjusted_trajectory | difference_in_change | IG change - CG change: followup2 vs baseline | -0.214 | -1.277 | 0.850 | 104.896 | 0.691 | \>0.999 | raw |
| sf_36_physical | unadjusted_comparative | difference_in_change | IG change - CG change: followup1 vs baseline | 0.387 | -2.979 | 3.753 | 113.642 | 0.820 | \>0.999 | raw |
| sf_36_physical | unadjusted_comparative | difference_in_change | IG change - CG change: followup2 vs baseline | 1.087 | -2.368 | 4.543 | 115.014 | 0.534 | \>0.999 | raw |
| sf_36_physical | adjusted_core | difference_in_change | IG change - CG change: followup1 vs baseline | 0.702 | -2.757 | 4.162 | 109.052 | 0.688 | \>0.999 | raw |
| sf_36_physical | adjusted_core | difference_in_change | IG change - CG change: followup2 vs baseline | 1.102 | -2.442 | 4.646 | 109.372 | 0.539 | \>0.999 | raw |
| sf_36_physical | adjusted_expanded | difference_in_change | IG change - CG change: followup1 vs baseline | 0.712 | -2.721 | 4.146 | 111.850 | 0.682 | \>0.999 | raw |
| sf_36_physical | adjusted_expanded | difference_in_change | IG change - CG change: followup2 vs baseline | 1.199 | -2.314 | 4.712 | 112.708 | 0.500 | \>0.999 | raw |
| sf_36_physical | adjusted_trajectory | difference_in_change | IG change - CG change: followup1 vs baseline | 1.710 | -1.849 | 5.269 | 103.265 | 0.343 | \>0.999 | raw |
| sf_36_physical | adjusted_trajectory | difference_in_change | IG change - CG change: followup2 vs baseline | 0.337 | -3.322 | 3.995 | 103.856 | 0.856 | \>0.999 | raw |
| sf_36_psychological | unadjusted_comparative | difference_in_change | IG change - CG change: followup1 vs baseline | -0.900 | -5.218 | 3.419 | 115.663 | 0.681 | \>0.999 | raw |
| sf_36_psychological | unadjusted_comparative | difference_in_change | IG change - CG change: followup2 vs baseline | 4.058 | -0.374 | 8.489 | 117.149 | 0.072 | \>0.999 | raw |
| sf_36_psychological | adjusted_core | difference_in_change | IG change - CG change: followup1 vs baseline | -1.667 | -5.982 | 2.648 | 111.198 | 0.446 | \>0.999 | raw |
| sf_36_psychological | adjusted_core | difference_in_change | IG change - CG change: followup2 vs baseline | 3.507 | -0.914 | 7.928 | 111.445 | 0.119 | \>0.999 | raw |
| sf_36_psychological | adjusted_expanded | difference_in_change | IG change - CG change: followup1 vs baseline | -1.740 | -6.056 | 2.576 | 111.096 | 0.426 | \>0.999 | raw |
| sf_36_psychological | adjusted_expanded | difference_in_change | IG change - CG change: followup2 vs baseline | 3.415 | -1.006 | 7.836 | 111.486 | 0.129 | \>0.999 | raw |
| sf_36_psychological | adjusted_trajectory | difference_in_change | IG change - CG change: followup1 vs baseline | -1.232 | -5.795 | 3.331 | 105.585 | 0.594 | \>0.999 | raw |
| sf_36_psychological | adjusted_trajectory | difference_in_change | IG change - CG change: followup2 vs baseline | 4.032 | -0.659 | 8.723 | 106.083 | 0.091 | \>0.999 | raw |
| psqi | unadjusted_comparative | difference_in_change | IG change - CG change: followup1 vs baseline | 0.256 | -1.099 | 1.611 | 112.309 | 0.709 | \>0.999 | raw |
| psqi | unadjusted_comparative | difference_in_change | IG change - CG change: followup2 vs baseline | -0.351 | -1.793 | 1.091 | 113.302 | 0.631 | \>0.999 | raw |
| psqi | adjusted_core | difference_in_change | IG change - CG change: followup1 vs baseline | 0.325 | -1.022 | 1.671 | 107.928 | 0.634 | \>0.999 | raw |
| psqi | adjusted_core | difference_in_change | IG change - CG change: followup2 vs baseline | -0.296 | -1.727 | 1.135 | 108.797 | 0.683 | \>0.999 | raw |
| psqi | adjusted_expanded | difference_in_change | IG change - CG change: followup1 vs baseline | 0.326 | -1.008 | 1.661 | 110.654 | 0.629 | \>0.999 | raw |
| psqi | adjusted_expanded | difference_in_change | IG change - CG change: followup2 vs baseline | -0.360 | -1.774 | 1.055 | 112.596 | 0.615 | \>0.999 | raw |
| psqi | adjusted_trajectory | difference_in_change | IG change - CG change: followup1 vs baseline | 0.326 | -1.120 | 1.771 | 102.573 | 0.656 | \>0.999 | raw |
| psqi | adjusted_trajectory | difference_in_change | IG change - CG change: followup2 vs baseline | -0.361 | -1.907 | 1.185 | 103.534 | 0.644 | \>0.999 | raw |
| patient_assessment_disease_activity | unadjusted_comparative | difference_in_change | IG change - CG change: followup1 vs baseline | -0.417 | -1.395 | 0.561 | 112.846 | 0.400 | \>0.999 | raw |
| patient_assessment_disease_activity | unadjusted_comparative | difference_in_change | IG change - CG change: followup2 vs baseline | -0.382 | -1.419 | 0.655 | 115.264 | 0.467 | \>0.999 | raw |
| patient_assessment_disease_activity | adjusted_core | difference_in_change | IG change - CG change: followup1 vs baseline | -0.319 | -1.297 | 0.660 | 107.893 | 0.520 | \>0.999 | raw |
| patient_assessment_disease_activity | adjusted_core | difference_in_change | IG change - CG change: followup2 vs baseline | -0.282 | -1.321 | 0.756 | 109.528 | 0.591 | \>0.999 | raw |
| patient_assessment_disease_activity | adjusted_expanded | difference_in_change | IG change - CG change: followup1 vs baseline | -0.255 | -1.220 | 0.709 | 112.740 | 0.601 | \>0.999 | raw |
| patient_assessment_disease_activity | adjusted_expanded | difference_in_change | IG change - CG change: followup2 vs baseline | -0.186 | -1.202 | 0.831 | 116.550 | 0.718 | \>0.999 | raw |
| patient_assessment_disease_activity | adjusted_trajectory | difference_in_change | IG change - CG change: followup1 vs baseline | -0.361 | -1.383 | 0.661 | 102.087 | 0.486 | \>0.999 | raw |
| patient_assessment_disease_activity | adjusted_trajectory | difference_in_change | IG change - CG change: followup2 vs baseline | -0.064 | -1.155 | 1.027 | 103.794 | 0.908 | \>0.999 | raw |
| basdai | unadjusted_comparative | difference_in_change | IG change - CG change: followup1 vs baseline | -0.212 | -0.939 | 0.516 | 109.931 | 0.566 | \>0.999 | raw |
| basdai | unadjusted_comparative | difference_in_change | IG change - CG change: followup2 vs baseline | -0.299 | -1.068 | 0.471 | 110.664 | 0.443 | \>0.999 | raw |
| basdai | adjusted_core | difference_in_change | IG change - CG change: followup1 vs baseline | -0.168 | -0.885 | 0.550 | 105.334 | 0.644 | \>0.999 | raw |
| basdai | adjusted_core | difference_in_change | IG change - CG change: followup2 vs baseline | -0.140 | -0.897 | 0.617 | 105.905 | 0.715 | \>0.999 | raw |
| basdai | adjusted_expanded | difference_in_change | IG change - CG change: followup1 vs baseline | -0.154 | -0.859 | 0.551 | 110.683 | 0.666 | \>0.999 | raw |
| basdai | adjusted_expanded | difference_in_change | IG change - CG change: followup2 vs baseline | -0.180 | -0.922 | 0.561 | 112.928 | 0.631 | \>0.999 | raw |
| basdai | adjusted_trajectory | difference_in_change | IG change - CG change: followup1 vs baseline | -0.268 | -1.035 | 0.500 | 99.718 | 0.490 | \>0.999 | raw |
| basdai | adjusted_trajectory | difference_in_change | IG change - CG change: followup2 vs baseline | 0.000 | -0.821 | 0.822 | 100.471 | \>0.999 | \>0.999 | raw |

### 4.4.1 V03 comparison of additive and trajectory adjustment

The additive covariate terms of the core model cancel algebraically from
difference-in-change contrasts at a common covariate profile. The fitted
estimates can still differ from the unadjusted model due to the
estimation procedure, missingness and the analysis sample. The
trajectory model permits the baseline covariates to have different
associations at different visits. This check is not a new endpoint or a
causal analysis. Both specifications use the same outcome-specific
records; no covariate is selected according to statistical significance.
The post-baseline ANCOVA sensitivity uses a different estimand and is
retained separately in STEP 5.

| outcome | contrast | estimate_adjusted_core | estimate_adjusted_trajectory | lower.CL_adjusted_core | lower.CL_adjusted_trajectory | upper.CL_adjusted_core | upper.CL_adjusted_trajectory | p.value_adjusted_core | p.value_adjusted_trajectory | p_holm_adjusted_core | p_holm_adjusted_trajectory |
|:---|:---|---:|---:|---:|---:|---:|---:|:---|:---|:---|:---|
| vrs_generally | IG change - CG change: followup1 vs baseline | 0.459 | 0.352 | -0.419 | -0.583 | 1.337 | 1.288 | 0.302 | 0.457 | \>0.999 | \>0.999 |
| vrs_generally | IG change - CG change: followup2 vs baseline | 0.214 | 0.307 | -0.718 | -0.692 | 1.146 | 1.306 | 0.650 | 0.543 | \>0.999 | \>0.999 |
| vrs_back_pain | IG change - CG change: followup1 vs baseline | -0.324 | -0.459 | -1.391 | -1.602 | 0.744 | 0.684 | 0.549 | 0.428 | \>0.999 | \>0.999 |
| vrs_back_pain | IG change - CG change: followup2 vs baseline | 0.193 | 0.226 | -0.941 | -0.995 | 1.326 | 1.446 | 0.737 | 0.715 | \>0.999 | \>0.999 |
| pain_detect | IG change - CG change: followup1 vs baseline | 0.165 | 0.469 | -1.798 | -1.656 | 2.128 | 2.594 | 0.868 | 0.662 | \>0.999 | \>0.999 |
| pain_detect | IG change - CG change: followup2 vs baseline | -0.788 | -0.635 | -2.876 | -2.908 | 1.299 | 1.638 | 0.456 | 0.581 | \>0.999 | \>0.999 |
| basmi | IG change - CG change: followup1 vs baseline | -0.429 | -0.367 | -0.838 | -0.819 | -0.019 | 0.084 | 0.040 | 0.110 | 0.927 | \>0.999 |
| basmi | IG change - CG change: followup2 vs baseline | -0.523 | -0.514 | -0.964 | -0.997 | -0.082 | -0.032 | 0.020 | 0.037 | 0.491 | 0.883 |
| basfi | IG change - CG change: followup1 vs baseline | 0.133 | 0.101 | -0.518 | -0.592 | 0.785 | 0.794 | 0.686 | 0.773 | \>0.999 | \>0.999 |
| basfi | IG change - CG change: followup2 vs baseline | -0.089 | 0.167 | -0.777 | -0.575 | 0.599 | 0.910 | 0.798 | 0.656 | \>0.999 | \>0.999 |
| bsa_sport | IG change - CG change: followup1 vs baseline | 83.541 | 101.987 | -105.375 | -97.566 | 272.457 | 301.541 | 0.382 | 0.312 | \>0.999 | \>0.999 |
| bsa_sport | IG change - CG change: followup2 vs baseline | 99.490 | 78.914 | -121.262 | -143.540 | 320.241 | 301.368 | 0.373 | 0.483 | \>0.999 | \>0.999 |
| patient_assessment_well_bein | IG change - CG change: followup1 vs baseline | 0.572 | 0.551 | -0.361 | -0.445 | 1.504 | 1.547 | 0.227 | 0.275 | \>0.999 | \>0.999 |
| patient_assessment_well_bein | IG change - CG change: followup2 vs baseline | -0.089 | -0.214 | -1.079 | -1.277 | 0.901 | 0.850 | 0.859 | 0.691 | \>0.999 | \>0.999 |
| sf_36_physical | IG change - CG change: followup1 vs baseline | 0.702 | 1.710 | -2.757 | -1.849 | 4.162 | 5.269 | 0.688 | 0.343 | \>0.999 | \>0.999 |
| sf_36_physical | IG change - CG change: followup2 vs baseline | 1.102 | 0.337 | -2.442 | -3.322 | 4.646 | 3.995 | 0.539 | 0.856 | \>0.999 | \>0.999 |
| sf_36_psychological | IG change - CG change: followup1 vs baseline | -1.667 | -1.232 | -5.982 | -5.795 | 2.648 | 3.331 | 0.446 | 0.594 | \>0.999 | \>0.999 |
| sf_36_psychological | IG change - CG change: followup2 vs baseline | 3.507 | 4.032 | -0.914 | -0.659 | 7.928 | 8.723 | 0.119 | 0.091 | \>0.999 | \>0.999 |
| psqi | IG change - CG change: followup1 vs baseline | 0.325 | 0.326 | -1.022 | -1.120 | 1.671 | 1.771 | 0.634 | 0.656 | \>0.999 | \>0.999 |
| psqi | IG change - CG change: followup2 vs baseline | -0.296 | -0.361 | -1.727 | -1.907 | 1.135 | 1.185 | 0.683 | 0.644 | \>0.999 | \>0.999 |
| patient_assessment_disease_activity | IG change - CG change: followup1 vs baseline | -0.319 | -0.361 | -1.297 | -1.383 | 0.660 | 0.661 | 0.520 | 0.486 | \>0.999 | \>0.999 |
| patient_assessment_disease_activity | IG change - CG change: followup2 vs baseline | -0.282 | -0.064 | -1.321 | -1.155 | 0.756 | 1.027 | 0.591 | 0.908 | \>0.999 | \>0.999 |
| basdai | IG change - CG change: followup1 vs baseline | -0.168 | -0.268 | -0.885 | -1.035 | 0.550 | 0.500 | 0.644 | 0.490 | \>0.999 | \>0.999 |
| basdai | IG change - CG change: followup2 vs baseline | -0.140 | 0.000 | -0.897 | -0.821 | 0.617 | 0.822 | 0.715 | \>0.999 | \>0.999 | \>0.999 |

| outcome | p.value_adjusted_core | p.value_adjusted_trajectory | p_holm_adjusted_core | p_holm_adjusted_trajectory |
|:---|:---|:---|:---|:---|
| vrs_generally | 0.586 | 0.723 | \>0.999 | \>0.999 |
| vrs_back_pain | 0.660 | 0.523 | \>0.999 | \>0.999 |
| pain_detect | 0.641 | 0.635 | \>0.999 | \>0.999 |
| basmi | 0.037 | 0.086 | 0.444 | \>0.999 |
| basfi | 0.813 | 0.901 | \>0.999 | \>0.999 |
| bsa_sport | 0.584 | 0.575 | \>0.999 | \>0.999 |
| patient_assessment_well_bein | 0.343 | 0.333 | \>0.999 | \>0.999 |
| sf_36_physical | 0.820 | 0.614 | \>0.999 | \>0.999 |
| sf_36_psychological | 0.078 | 0.087 | 0.857 | \>0.999 |
| psqi | 0.695 | 0.683 | \>0.999 | \>0.999 |
| patient_assessment_disease_activity | 0.783 | 0.763 | \>0.999 | \>0.999 |
| basdai | 0.885 | 0.740 | \>0.999 | \>0.999 |

| outcome | n_ids_adjusted_core | n_ids_adjusted_trajectory | n_rows_adjusted_core | n_rows_adjusted_trajectory | n_ig_adjusted_core | n_ig_adjusted_trajectory | n_cg_adjusted_core | n_cg_adjusted_trajectory | same_counts |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| vrs_generally | 66 | 66 | 176 | 176 | 37 | 37 | 29 | 29 | TRUE |
| vrs_back_pain | 66 | 66 | 176 | 176 | 37 | 37 | 29 | 29 | TRUE |
| pain_detect | 66 | 66 | 176 | 176 | 37 | 37 | 29 | 29 | TRUE |
| basmi | 64 | 64 | 170 | 170 | 35 | 35 | 29 | 29 | TRUE |
| basfi | 66 | 66 | 173 | 173 | 37 | 37 | 29 | 29 | TRUE |
| bsa_sport | 53 | 53 | 122 | 122 | 30 | 30 | 23 | 23 | TRUE |
| patient_assessment_well_bein | 66 | 66 | 176 | 176 | 37 | 37 | 29 | 29 | TRUE |
| sf_36_physical | 66 | 66 | 179 | 179 | 37 | 37 | 29 | 29 | TRUE |
| sf_36_psychological | 66 | 66 | 179 | 179 | 37 | 37 | 29 | 29 | TRUE |
| psqi | 66 | 66 | 176 | 176 | 37 | 37 | 29 | 29 | TRUE |
| patient_assessment_disease_activity | 66 | 66 | 176 | 176 | 37 | 37 | 29 | 29 | TRUE |
| basdai | 66 | 66 | 173 | 173 | 37 | 37 | 29 | 29 | TRUE |

### 4.5 Updated EMMs and secondary contrasts

EMMs are model-based estimates, not arithmetic means. They are evaluated
at the reference grid’s mean continuous covariates and default equal
weighting over sex levels. Raw observed summaries appear in STEP 3.
Positive change is later minus earlier, not necessarily improvement.
Higher BASMI indicates worse mobility. PainDETECT measures neuropathic
pain features.

| outcome | group | visit | emmean | lower.CL | upper.CL |
|:---|:---|:---|---:|---:|---:|
| vrs_generally | intervention | baseline | 3.917 | 3.177 | 4.657 |
| vrs_generally | intervention | followup1 | 3.790 | 3.011 | 4.569 |
| vrs_generally | intervention | followup2 | 3.638 | 2.856 | 4.420 |
| vrs_generally | control | baseline | 4.763 | 3.950 | 5.576 |
| vrs_generally | control | followup1 | 4.177 | 3.364 | 4.990 |
| vrs_generally | control | followup2 | 4.270 | 3.405 | 5.135 |
| vrs_back_pain | intervention | baseline | 3.919 | 3.071 | 4.767 |
| vrs_back_pain | intervention | followup1 | 3.527 | 2.630 | 4.424 |
| vrs_back_pain | intervention | followup2 | 3.703 | 2.803 | 4.604 |
| vrs_back_pain | control | baseline | 4.813 | 3.881 | 5.745 |
| vrs_back_pain | control | followup1 | 4.744 | 3.812 | 5.676 |
| vrs_back_pain | control | followup2 | 4.405 | 3.406 | 5.404 |
| pain_detect | intervention | baseline | 11.062 | 8.906 | 13.218 |
| pain_detect | intervention | followup1 | 9.572 | 7.344 | 11.799 |
| pain_detect | intervention | followup2 | 8.560 | 6.328 | 10.793 |
| pain_detect | control | baseline | 11.997 | 9.636 | 14.359 |
| pain_detect | control | followup1 | 10.342 | 7.981 | 12.703 |
| pain_detect | control | followup2 | 10.285 | 7.831 | 12.738 |
| basmi | intervention | baseline | 1.916 | 1.586 | 2.245 |
| basmi | intervention | followup1 | 1.756 | 1.410 | 2.102 |
| basmi | intervention | followup2 | 2.123 | 1.770 | 2.476 |
| basmi | control | baseline | 1.191 | 0.833 | 1.549 |
| basmi | control | followup1 | 1.460 | 1.102 | 1.818 |
| basmi | control | followup2 | 1.921 | 1.534 | 2.308 |
| basfi | intervention | baseline | 2.498 | 1.781 | 3.215 |
| basfi | intervention | followup1 | 2.251 | 1.502 | 3.001 |
| basfi | intervention | followup2 | 2.284 | 1.535 | 3.032 |
| basfi | control | baseline | 3.174 | 2.390 | 3.958 |
| basfi | control | followup1 | 2.794 | 2.011 | 3.578 |
| basfi | control | followup2 | 3.049 | 2.235 | 3.862 |
| bsa_sport | intervention | baseline | 227.456 | 122.555 | 332.358 |
| bsa_sport | intervention | followup1 | 303.911 | 198.491 | 409.332 |
| bsa_sport | intervention | followup2 | 303.815 | 193.063 | 414.567 |
| bsa_sport | control | baseline | 198.710 | 70.696 | 326.723 |
| bsa_sport | control | followup1 | 191.624 | 69.657 | 313.591 |
| bsa_sport | control | followup2 | 175.579 | 15.915 | 335.243 |
| patient_assessment_well_bein | intervention | baseline | 4.523 | 3.756 | 5.291 |
| patient_assessment_well_bein | intervention | followup1 | 4.337 | 3.527 | 5.146 |
| patient_assessment_well_bein | intervention | followup2 | 4.009 | 3.197 | 4.822 |
| patient_assessment_well_bein | control | baseline | 5.222 | 4.379 | 6.065 |
| patient_assessment_well_bein | control | followup1 | 4.463 | 3.620 | 5.306 |
| patient_assessment_well_bein | control | followup2 | 4.797 | 3.897 | 5.697 |
| sf_36_physical | intervention | baseline | 39.803 | 36.762 | 42.845 |
| sf_36_physical | intervention | followup1 | 42.789 | 39.550 | 46.028 |
| sf_36_physical | intervention | followup2 | 41.901 | 38.781 | 45.022 |
| sf_36_physical | control | baseline | 39.977 | 36.650 | 43.304 |
| sf_36_physical | control | followup1 | 42.261 | 38.934 | 45.587 |
| sf_36_physical | control | followup2 | 40.973 | 37.448 | 44.498 |
| sf_36_psychological | intervention | baseline | 42.160 | 38.011 | 46.310 |
| sf_36_psychological | intervention | followup1 | 41.838 | 37.459 | 46.217 |
| sf_36_psychological | intervention | followup2 | 44.671 | 40.430 | 48.913 |
| sf_36_psychological | control | baseline | 45.349 | 40.814 | 49.884 |
| sf_36_psychological | control | followup1 | 46.693 | 42.158 | 51.228 |
| sf_36_psychological | control | followup2 | 44.353 | 39.588 | 49.117 |
| psqi | intervention | baseline | 7.670 | 6.306 | 9.034 |
| psqi | intervention | followup1 | 6.926 | 5.510 | 8.342 |
| psqi | intervention | followup2 | 6.847 | 5.428 | 8.267 |
| psqi | control | baseline | 9.514 | 8.019 | 11.009 |
| psqi | control | followup1 | 8.445 | 6.950 | 9.940 |
| psqi | control | followup2 | 8.987 | 7.424 | 10.550 |
| patient_assessment_disease_activity | intervention | baseline | 4.740 | 3.973 | 5.507 |
| patient_assessment_disease_activity | intervention | followup1 | 3.594 | 2.782 | 4.406 |
| patient_assessment_disease_activity | intervention | followup2 | 3.814 | 2.999 | 4.630 |
| patient_assessment_disease_activity | control | baseline | 4.934 | 4.091 | 5.777 |
| patient_assessment_disease_activity | control | followup1 | 4.107 | 3.264 | 4.950 |
| patient_assessment_disease_activity | control | followup2 | 4.291 | 3.386 | 5.196 |
| basdai | intervention | baseline | 3.883 | 3.133 | 4.633 |
| basdai | intervention | followup1 | 3.395 | 2.607 | 4.182 |
| basdai | intervention | followup2 | 3.596 | 2.809 | 4.383 |
| basdai | control | baseline | 4.308 | 3.488 | 5.129 |
| basdai | control | followup1 | 3.988 | 3.167 | 4.808 |
| basdai | control | followup2 | 4.161 | 3.306 | 5.016 |

| outcome | model | family | contrast | estimate | lower.CL | upper.CL | df | p.value | p_holm | p_type |
|:---|:---|:---|:---|---:|---:|---:|---:|:---|:---|:---|
| vrs_generally | adjusted_core | cross_sectional | IG-CG: baseline | -0.846 | -1.904 | 0.212 | 89.030 | 0.116 | \>0.999 | raw |
| vrs_generally | adjusted_core | cross_sectional | IG-CG: followup1 | -0.387 | -1.475 | 0.701 | 96.106 | 0.482 | \>0.999 | raw |
| vrs_generally | adjusted_core | cross_sectional | IG-CG: followup2 | -0.632 | -1.763 | 0.498 | 107.293 | 0.270 | \>0.999 | raw |
| vrs_generally | adjusted_core | within_intervention | intervention: followup1 - baseline | -0.127 | -0.737 | 0.483 | 110.406 | 0.681 | \>0.999 | raw |
| vrs_generally | adjusted_core | within_intervention | intervention: followup2 - baseline | -0.279 | -0.896 | 0.338 | 110.637 | 0.372 | \>0.999 | raw |
| vrs_generally | adjusted_core | within_intervention | intervention: followup2 - followup1 | -0.152 | -0.785 | 0.481 | 106.355 | 0.635 | \>0.999 | raw |
| vrs_generally | adjusted_core | within_control | control: followup1 - baseline | -0.586 | -1.218 | 0.046 | 105.287 | 0.069 | \>0.999 | raw |
| vrs_generally | adjusted_core | within_control | control: followup2 - baseline | -0.493 | -1.192 | 0.206 | 107.833 | 0.165 | \>0.999 | raw |
| vrs_generally | adjusted_core | within_control | control: followup2 - followup1 | 0.093 | -0.606 | 0.792 | 107.833 | 0.792 | \>0.999 | raw |
| vrs_back_pain | adjusted_core | cross_sectional | IG-CG: baseline | -0.894 | -2.108 | 0.320 | 94.296 | 0.147 | \>0.999 | raw |
| vrs_back_pain | adjusted_core | cross_sectional | IG-CG: followup1 | -1.217 | -2.469 | 0.034 | 101.813 | 0.056 | \>0.999 | raw |
| vrs_back_pain | adjusted_core | cross_sectional | IG-CG: followup2 | -0.701 | -2.007 | 0.604 | 113.837 | 0.290 | \>0.999 | raw |
| vrs_back_pain | adjusted_core | within_intervention | intervention: followup1 - baseline | -0.392 | -1.133 | 0.348 | 111.522 | 0.296 | \>0.999 | raw |
| vrs_back_pain | adjusted_core | within_intervention | intervention: followup2 - baseline | -0.216 | -0.965 | 0.534 | 111.796 | 0.570 | \>0.999 | raw |
| vrs_back_pain | adjusted_core | within_intervention | intervention: followup2 - followup1 | 0.177 | -0.593 | 0.947 | 107.153 | 0.650 | \>0.999 | raw |
| vrs_back_pain | adjusted_core | within_control | control: followup1 - baseline | -0.069 | -0.838 | 0.700 | 105.938 | 0.859 | \>0.999 | raw |
| vrs_back_pain | adjusted_core | within_control | control: followup2 - baseline | -0.408 | -1.258 | 0.442 | 108.848 | 0.343 | \>0.999 | raw |
| vrs_back_pain | adjusted_core | within_control | control: followup2 - followup1 | -0.339 | -1.189 | 0.511 | 108.848 | 0.431 | \>0.999 | raw |
| pain_detect | adjusted_core | cross_sectional | IG-CG: baseline | -0.936 | -4.003 | 2.132 | 75.378 | 0.545 | \>0.999 | raw |
| pain_detect | adjusted_core | cross_sectional | IG-CG: followup1 | -0.771 | -3.893 | 2.351 | 80.124 | 0.625 | \>0.999 | raw |
| pain_detect | adjusted_core | cross_sectional | IG-CG: followup2 | -1.724 | -4.922 | 1.473 | 87.219 | 0.287 | \>0.999 | raw |
| pain_detect | adjusted_core | within_intervention | intervention: followup1 - baseline | -1.490 | -2.857 | -0.123 | 108.259 | 0.033 | \>0.999 | raw |
| pain_detect | adjusted_core | within_intervention | intervention: followup2 - baseline | -2.501 | -3.886 | -1.117 | 108.370 | \<0.001 | 0.019 | raw |
| pain_detect | adjusted_core | within_intervention | intervention: followup2 - followup1 | -1.011 | -2.424 | 0.402 | 105.572 | 0.159 | \>0.999 | raw |
| pain_detect | adjusted_core | within_control | control: followup1 - baseline | -1.655 | -3.064 | -0.246 | 104.970 | 0.022 | 0.739 | raw |
| pain_detect | adjusted_core | within_control | control: followup2 - baseline | -1.713 | -3.275 | -0.151 | 106.388 | 0.032 | 0.959 | raw |
| pain_detect | adjusted_core | within_control | control: followup2 - followup1 | -0.058 | -1.620 | 1.505 | 106.388 | 0.942 | \>0.999 | raw |
| basmi | adjusted_core | cross_sectional | IG-CG: baseline | 0.725 | 0.256 | 1.194 | 93.424 | 0.003 | 0.102 | raw |
| basmi | adjusted_core | cross_sectional | IG-CG: followup1 | 0.296 | -0.188 | 0.780 | 100.725 | 0.228 | \>0.999 | raw |
| basmi | adjusted_core | cross_sectional | IG-CG: followup2 | 0.202 | -0.308 | 0.711 | 114.344 | 0.435 | \>0.999 | raw |
| basmi | adjusted_core | within_intervention | intervention: followup1 - baseline | -0.160 | -0.447 | 0.127 | 109.282 | 0.273 | \>0.999 | raw |
| basmi | adjusted_core | within_intervention | intervention: followup2 - baseline | 0.207 | -0.087 | 0.502 | 109.816 | 0.166 | \>0.999 | raw |
| basmi | adjusted_core | within_intervention | intervention: followup2 - followup1 | 0.367 | 0.068 | 0.666 | 105.060 | 0.017 | 0.541 | raw |
| basmi | adjusted_core | within_control | control: followup1 - baseline | 0.269 | -0.023 | 0.561 | 104.270 | 0.070 | \>0.999 | raw |
| basmi | adjusted_core | within_control | control: followup2 - baseline | 0.730 | 0.402 | 1.058 | 107.518 | \<0.001 | \<0.001 | raw |
| basmi | adjusted_core | within_control | control: followup2 - followup1 | 0.461 | 0.133 | 0.789 | 107.518 | 0.006 | 0.220 | raw |
| basfi | adjusted_core | cross_sectional | IG-CG: baseline | -0.676 | -1.695 | 0.343 | 74.642 | 0.190 | \>0.999 | raw |
| basfi | adjusted_core | cross_sectional | IG-CG: followup1 | -0.543 | -1.586 | 0.500 | 80.747 | 0.303 | \>0.999 | raw |
| basfi | adjusted_core | cross_sectional | IG-CG: followup2 | -0.765 | -1.830 | 0.300 | 87.134 | 0.157 | \>0.999 | raw |
| basfi | adjusted_core | within_intervention | intervention: followup1 - baseline | -0.247 | -0.708 | 0.214 | 106.394 | 0.291 | \>0.999 | raw |
| basfi | adjusted_core | within_intervention | intervention: followup2 - baseline | -0.214 | -0.675 | 0.247 | 106.370 | 0.359 | \>0.999 | raw |
| basfi | adjusted_core | within_intervention | intervention: followup2 - followup1 | 0.032 | -0.440 | 0.504 | 102.613 | 0.892 | \>0.999 | raw |
| basfi | adjusted_core | within_control | control: followup1 - baseline | -0.380 | -0.840 | 0.081 | 102.224 | 0.105 | \>0.999 | raw |
| basfi | adjusted_core | within_control | control: followup2 - baseline | -0.125 | -0.636 | 0.385 | 103.554 | 0.627 | \>0.999 | raw |
| basfi | adjusted_core | within_control | control: followup2 - followup1 | 0.254 | -0.256 | 0.765 | 103.554 | 0.326 | \>0.999 | raw |
| bsa_sport | adjusted_core | cross_sectional | IG-CG: baseline | 28.747 | -132.909 | 190.403 | 104.825 | 0.725 | \>0.999 | raw |
| bsa_sport | adjusted_core | cross_sectional | IG-CG: followup1 | 112.288 | -46.128 | 270.703 | 103.421 | 0.163 | \>0.999 | raw |
| bsa_sport | adjusted_core | cross_sectional | IG-CG: followup2 | 128.236 | -61.718 | 318.191 | 111.121 | 0.184 | \>0.999 | raw |
| bsa_sport | adjusted_core | within_intervention | intervention: followup1 - baseline | 76.455 | -44.751 | 197.661 | 80.225 | 0.213 | \>0.999 | raw |
| bsa_sport | adjusted_core | within_intervention | intervention: followup2 - baseline | 76.359 | -48.456 | 201.174 | 78.821 | 0.227 | \>0.999 | raw |
| bsa_sport | adjusted_core | within_intervention | intervention: followup2 - followup1 | -0.096 | -124.277 | 124.085 | 76.867 | 0.999 | \>0.999 | raw |
| bsa_sport | adjusted_core | within_control | control: followup1 - baseline | -7.086 | -151.848 | 137.677 | 81.112 | 0.923 | \>0.999 | raw |
| bsa_sport | adjusted_core | within_control | control: followup2 - baseline | -23.131 | -205.401 | 159.140 | 95.893 | 0.802 | \>0.999 | raw |
| bsa_sport | adjusted_core | within_control | control: followup2 - followup1 | -16.045 | -191.893 | 159.803 | 92.242 | 0.857 | \>0.999 | raw |
| patient_assessment_well_bein | adjusted_core | cross_sectional | IG-CG: baseline | -0.698 | -1.796 | 0.399 | 91.606 | 0.210 | \>0.999 | raw |
| patient_assessment_well_bein | adjusted_core | cross_sectional | IG-CG: followup1 | -0.127 | -1.256 | 1.003 | 98.859 | 0.825 | \>0.999 | raw |
| patient_assessment_well_bein | adjusted_core | cross_sectional | IG-CG: followup2 | -0.787 | -1.963 | 0.388 | 110.365 | 0.187 | \>0.999 | raw |
| patient_assessment_well_bein | adjusted_core | within_intervention | intervention: followup1 - baseline | -0.187 | -0.834 | 0.460 | 111.336 | 0.569 | \>0.999 | raw |
| patient_assessment_well_bein | adjusted_core | within_intervention | intervention: followup2 - baseline | -0.514 | -1.169 | 0.141 | 111.582 | 0.123 | \>0.999 | raw |
| patient_assessment_well_bein | adjusted_core | within_intervention | intervention: followup2 - followup1 | -0.327 | -1.000 | 0.345 | 107.172 | 0.337 | \>0.999 | raw |
| patient_assessment_well_bein | adjusted_core | within_control | control: followup1 - baseline | -0.759 | -1.430 | -0.087 | 106.052 | 0.027 | 0.870 | raw |
| patient_assessment_well_bein | adjusted_core | within_control | control: followup2 - baseline | -0.425 | -1.167 | 0.317 | 108.728 | 0.259 | \>0.999 | raw |
| patient_assessment_well_bein | adjusted_core | within_control | control: followup2 - followup1 | 0.334 | -0.408 | 1.076 | 108.728 | 0.375 | \>0.999 | raw |
| sf_36_physical | adjusted_core | cross_sectional | IG-CG: baseline | -0.174 | -4.515 | 4.167 | 85.669 | 0.937 | \>0.999 | raw |
| sf_36_physical | adjusted_core | cross_sectional | IG-CG: followup1 | 0.528 | -3.946 | 5.003 | 94.304 | 0.815 | \>0.999 | raw |
| sf_36_physical | adjusted_core | cross_sectional | IG-CG: followup2 | 0.928 | -3.604 | 5.460 | 98.284 | 0.685 | \>0.999 | raw |
| sf_36_physical | adjusted_core | within_intervention | intervention: followup1 - baseline | 2.986 | 0.558 | 5.414 | 110.981 | 0.016 | 0.541 | raw |
| sf_36_physical | adjusted_core | within_intervention | intervention: followup2 - baseline | 2.098 | -0.164 | 4.360 | 109.349 | 0.069 | \>0.999 | raw |
| sf_36_physical | adjusted_core | within_intervention | intervention: followup2 - followup1 | -0.887 | -3.329 | 1.554 | 109.014 | 0.473 | \>0.999 | raw |
| sf_36_physical | adjusted_core | within_control | control: followup1 - baseline | 2.283 | -0.181 | 4.748 | 107.198 | 0.069 | \>0.999 | raw |
| sf_36_physical | adjusted_core | within_control | control: followup2 - baseline | 0.996 | -1.731 | 3.723 | 109.527 | 0.471 | \>0.999 | raw |
| sf_36_physical | adjusted_core | within_control | control: followup2 - followup1 | -1.287 | -4.014 | 1.440 | 109.527 | 0.352 | \>0.999 | raw |
| sf_36_psychological | adjusted_core | cross_sectional | IG-CG: baseline | -3.188 | -9.101 | 2.725 | 83.234 | 0.287 | \>0.999 | raw |
| sf_36_psychological | adjusted_core | cross_sectional | IG-CG: followup1 | -4.855 | -10.923 | 1.213 | 90.612 | 0.115 | \>0.999 | raw |
| sf_36_psychological | adjusted_core | cross_sectional | IG-CG: followup2 | 0.319 | -5.816 | 6.453 | 93.959 | 0.918 | \>0.999 | raw |
| sf_36_psychological | adjusted_core | within_intervention | intervention: followup1 - baseline | -0.322 | -3.353 | 2.709 | 112.787 | 0.834 | \>0.999 | raw |
| sf_36_psychological | adjusted_core | within_intervention | intervention: followup2 - baseline | 2.511 | -0.311 | 5.333 | 111.488 | 0.081 | \>0.999 | raw |
| sf_36_psychological | adjusted_core | within_intervention | intervention: followup2 - followup1 | 2.833 | -0.212 | 5.878 | 111.125 | 0.068 | \>0.999 | raw |
| sf_36_psychological | adjusted_core | within_control | control: followup1 - baseline | 1.345 | -1.726 | 4.416 | 109.661 | 0.387 | \>0.999 | raw |
| sf_36_psychological | adjusted_core | within_control | control: followup2 - baseline | -0.996 | -4.398 | 2.406 | 111.535 | 0.563 | \>0.999 | raw |
| sf_36_psychological | adjusted_core | within_control | control: followup2 - followup1 | -2.341 | -5.743 | 1.061 | 111.535 | 0.176 | \>0.999 | raw |
| psqi | adjusted_core | cross_sectional | IG-CG: baseline | -1.844 | -3.787 | 0.099 | 79.741 | 0.063 | \>0.999 | raw |
| psqi | adjusted_core | cross_sectional | IG-CG: followup1 | -1.519 | -3.502 | 0.464 | 85.179 | 0.131 | \>0.999 | raw |
| psqi | adjusted_core | cross_sectional | IG-CG: followup2 | -2.140 | -4.178 | -0.101 | 93.422 | 0.040 | \>0.999 | raw |
| psqi | adjusted_core | within_intervention | intervention: followup1 - baseline | -0.744 | -1.681 | 0.193 | 109.873 | 0.118 | \>0.999 | raw |
| psqi | adjusted_core | within_intervention | intervention: followup2 - baseline | -0.823 | -1.771 | 0.126 | 110.010 | 0.089 | \>0.999 | raw |
| psqi | adjusted_core | within_intervention | intervention: followup2 - followup1 | -0.078 | -1.048 | 0.891 | 106.828 | 0.873 | \>0.999 | raw |
| psqi | adjusted_core | within_control | control: followup1 - baseline | -1.069 | -2.036 | -0.102 | 106.119 | 0.031 | 0.948 | raw |
| psqi | adjusted_core | within_control | control: followup2 - baseline | -0.527 | -1.598 | 0.545 | 107.795 | 0.332 | \>0.999 | raw |
| psqi | adjusted_core | within_control | control: followup2 - followup1 | 0.542 | -0.529 | 1.614 | 107.795 | 0.318 | \>0.999 | raw |
| patient_assessment_disease_activity | adjusted_core | cross_sectional | IG-CG: baseline | -0.194 | -1.292 | 0.904 | 94.615 | 0.726 | \>0.999 | raw |
| patient_assessment_disease_activity | adjusted_core | cross_sectional | IG-CG: followup1 | -0.513 | -1.646 | 0.620 | 102.249 | 0.371 | \>0.999 | raw |
| patient_assessment_disease_activity | adjusted_core | cross_sectional | IG-CG: followup2 | -0.477 | -1.659 | 0.706 | 114.527 | 0.426 | \>0.999 | raw |
| patient_assessment_disease_activity | adjusted_core | within_intervention | intervention: followup1 - baseline | -1.146 | -1.825 | -0.467 | 110.889 | 0.001 | 0.039 | raw |
| patient_assessment_disease_activity | adjusted_core | within_intervention | intervention: followup2 - baseline | -0.926 | -1.613 | -0.239 | 111.177 | 0.009 | 0.297 | raw |
| patient_assessment_disease_activity | adjusted_core | within_intervention | intervention: followup2 - followup1 | 0.221 | -0.485 | 0.927 | 106.416 | 0.537 | \>0.999 | raw |
| patient_assessment_disease_activity | adjusted_core | within_control | control: followup1 - baseline | -0.828 | -1.533 | -0.122 | 105.156 | 0.022 | 0.739 | raw |
| patient_assessment_disease_activity | adjusted_core | within_control | control: followup2 - baseline | -0.643 | -1.422 | 0.135 | 108.177 | 0.104 | \>0.999 | raw |
| patient_assessment_disease_activity | adjusted_core | within_control | control: followup2 - followup1 | 0.184 | -0.595 | 0.963 | 108.177 | 0.640 | \>0.999 | raw |
| basdai | adjusted_core | cross_sectional | IG-CG: baseline | -0.426 | -1.493 | 0.642 | 77.313 | 0.430 | \>0.999 | raw |
| basdai | adjusted_core | cross_sectional | IG-CG: followup1 | -0.593 | -1.688 | 0.501 | 83.966 | 0.284 | \>0.999 | raw |
| basdai | adjusted_core | cross_sectional | IG-CG: followup2 | -0.566 | -1.686 | 0.555 | 90.985 | 0.319 | \>0.999 | raw |
| basdai | adjusted_core | within_intervention | intervention: followup1 - baseline | -0.488 | -0.996 | 0.019 | 107.614 | 0.059 | \>0.999 | raw |
| basdai | adjusted_core | within_intervention | intervention: followup2 - baseline | -0.287 | -0.795 | 0.220 | 107.588 | 0.264 | \>0.999 | raw |
| basdai | adjusted_core | within_intervention | intervention: followup2 - followup1 | 0.201 | -0.319 | 0.721 | 103.510 | 0.445 | \>0.999 | raw |
| basdai | adjusted_core | within_control | control: followup1 - baseline | -0.321 | -0.828 | 0.186 | 103.079 | 0.213 | \>0.999 | raw |
| basdai | adjusted_core | within_control | control: followup2 - baseline | -0.147 | -0.710 | 0.415 | 104.555 | 0.605 | \>0.999 | raw |
| basdai | adjusted_core | within_control | control: followup2 - followup1 | 0.173 | -0.389 | 0.736 | 104.555 | 0.542 | \>0.999 | raw |

### 4.6 Reproduction of original results (R2.12 and R2.13)

Submitted reference values: intervention PainDETECT BL vs FU2 p \<
0.001, FU1 vs FU2 p = 0.340; intervention BASMI FU1 vs FU2 p = 0.013
(increase, deterioration). Original estimates used the original
wide-to-long workflow, which may have duplicated visits. Any difference
here must be investigated rather than forcing numerical agreement. The
legacy fit uses the cleaned cohort and may therefore not exactly
reproduce original estimates.

| outcome | group | visit | emmean | lower.CL | upper.CL |
|:---|:---|:---|---:|---:|---:|
| vrs_generally | intervention | baseline | 3.711 | 3.028 | 4.394 |
| vrs_generally | intervention | followup1 | 3.619 | 2.899 | 4.338 |
| vrs_generally | intervention | followup2 | 3.420 | 2.700 | 4.140 |
| vrs_generally | intervention | followup3 | 3.354 | 2.515 | 4.193 |
| vrs_generally | control | baseline | 4.966 | 4.169 | 5.762 |
| vrs_generally | control | followup1 | 4.379 | 3.583 | 5.176 |
| vrs_generally | control | followup2 | 4.465 | 3.614 | 5.316 |
| vrs_back_pain | intervention | baseline | 4.179 | 3.389 | 4.969 |
| vrs_back_pain | intervention | followup1 | 3.602 | 2.761 | 4.442 |
| vrs_back_pain | intervention | followup2 | 3.715 | 2.874 | 4.556 |
| vrs_back_pain | intervention | followup3 | 3.904 | 2.902 | 4.907 |
| vrs_back_pain | control | baseline | 5.172 | 4.252 | 6.093 |
| vrs_back_pain | control | followup1 | 5.103 | 4.183 | 6.024 |
| vrs_back_pain | control | followup2 | 4.751 | 3.756 | 5.747 |
| pain_detect | intervention | baseline | 11.076 | 9.112 | 13.039 |
| pain_detect | intervention | followup1 | 9.205 | 7.177 | 11.233 |
| pain_detect | intervention | followup2 | 8.067 | 6.039 | 10.095 |
| pain_detect | intervention | followup3 | 9.861 | 7.629 | 12.093 |
| pain_detect | control | baseline | 13.138 | 10.841 | 15.435 |
| pain_detect | control | followup1 | 11.483 | 9.186 | 13.780 |
| pain_detect | control | followup2 | 11.387 | 8.999 | 13.775 |
| basmi | intervention | baseline | 1.958 | 1.612 | 2.303 |
| basmi | intervention | followup1 | 1.797 | 1.430 | 2.164 |
| basmi | intervention | followup2 | 2.250 | 1.877 | 2.622 |
| basmi | control | baseline | 1.510 | 1.104 | 1.916 |
| basmi | control | followup1 | 1.779 | 1.373 | 2.185 |
| basmi | control | followup2 | 2.245 | 1.807 | 2.682 |
| basfi | intervention | baseline | 2.317 | 1.605 | 3.029 |
| basfi | intervention | followup1 | 2.029 | 1.291 | 2.767 |
| basfi | intervention | followup2 | 2.041 | 1.303 | 2.780 |
| basfi | intervention | followup3 | 2.383 | 1.583 | 3.184 |
| basfi | control | baseline | 3.682 | 2.857 | 4.508 |
| basfi | control | followup1 | 3.303 | 2.477 | 4.128 |
| basfi | control | followup2 | 3.560 | 2.708 | 4.412 |
| bsa_sport | intervention | baseline | 192.761 | 97.021 | 288.501 |
| bsa_sport | intervention | followup1 | 258.336 | 162.472 | 354.200 |
| bsa_sport | intervention | followup2 | 283.932 | 183.065 | 384.799 |
| bsa_sport | intervention | followup3 | 345.341 | 192.861 | 497.821 |
| bsa_sport | control | baseline | 194.405 | 72.367 | 316.444 |
| bsa_sport | control | followup1 | 192.326 | 78.943 | 305.709 |
| bsa_sport | control | followup2 | 162.466 | 6.379 | 318.553 |
| patient_assessment_well_bein | intervention | baseline | 4.362 | 3.664 | 5.061 |
| patient_assessment_well_bein | intervention | followup1 | 4.012 | 3.274 | 4.750 |
| patient_assessment_well_bein | intervention | followup2 | 3.761 | 3.023 | 4.499 |
| patient_assessment_well_bein | intervention | followup3 | 3.993 | 3.128 | 4.858 |
| patient_assessment_well_bein | control | baseline | 5.241 | 4.427 | 6.056 |
| patient_assessment_well_bein | control | followup1 | 4.483 | 3.668 | 5.297 |
| patient_assessment_well_bein | control | followup2 | 4.825 | 3.953 | 5.698 |
| sf_36_physical | intervention | baseline | 40.910 | 37.986 | 43.835 |
| sf_36_physical | intervention | followup1 | 43.678 | 40.594 | 46.762 |
| sf_36_physical | intervention | followup2 | 42.953 | 40.028 | 45.877 |
| sf_36_physical | intervention | followup3 | 43.668 | 40.149 | 47.186 |
| sf_36_physical | control | baseline | 38.004 | 34.542 | 41.467 |
| sf_36_physical | control | followup1 | 40.288 | 36.825 | 43.750 |
| sf_36_physical | control | followup2 | 38.954 | 35.304 | 42.604 |
| sf_36_psychological | intervention | baseline | 41.950 | 38.411 | 45.490 |
| sf_36_psychological | intervention | followup1 | 42.403 | 38.639 | 46.167 |
| sf_36_psychological | intervention | followup2 | 45.041 | 41.502 | 48.580 |
| sf_36_psychological | intervention | followup3 | 41.359 | 36.987 | 45.730 |
| sf_36_psychological | control | baseline | 44.429 | 40.249 | 48.609 |
| sf_36_psychological | control | followup1 | 45.773 | 41.593 | 49.954 |
| sf_36_psychological | control | followup2 | 43.464 | 39.019 | 47.909 |
| psqi | intervention | baseline | 7.615 | 6.369 | 8.862 |
| psqi | intervention | followup1 | 6.787 | 5.491 | 8.084 |
| psqi | intervention | followup2 | 6.730 | 5.426 | 8.034 |
| psqi | intervention | followup3 | 7.686 | 6.233 | 9.139 |
| psqi | control | baseline | 10.034 | 8.589 | 11.480 |
| psqi | control | followup1 | 8.966 | 7.520 | 10.411 |
| psqi | control | followup2 | 9.494 | 7.977 | 11.010 |
| patient_assessment_disease_activity | intervention | baseline | 4.701 | 4.010 | 5.393 |
| patient_assessment_disease_activity | intervention | followup1 | 3.446 | 2.708 | 4.183 |
| patient_assessment_disease_activity | intervention | followup2 | 3.660 | 2.922 | 4.398 |
| patient_assessment_disease_activity | intervention | followup3 | 3.548 | 2.660 | 4.435 |
| patient_assessment_disease_activity | control | baseline | 5.103 | 4.298 | 5.909 |
| patient_assessment_disease_activity | control | followup1 | 4.276 | 3.471 | 5.081 |
| patient_assessment_disease_activity | control | followup2 | 4.440 | 3.565 | 5.315 |
| basdai | intervention | baseline | 3.759 | 3.079 | 4.439 |
| basdai | intervention | followup1 | 3.217 | 2.502 | 3.932 |
| basdai | intervention | followup2 | 3.307 | 2.592 | 4.022 |
| basdai | intervention | followup3 | 3.374 | 2.576 | 4.172 |
| basdai | control | baseline | 4.566 | 3.777 | 5.354 |
| basdai | control | followup1 | 4.245 | 3.456 | 5.033 |
| basdai | control | followup2 | 4.411 | 3.586 | 5.236 |

| outcome | model | family | contrast | estimate | lower.CL | upper.CL | df | p.value | p_holm | p_type |
|:---|:---|:---|:---|---:|---:|---:|---:|:---|:---|:---|
| pain_detect | legacy_all_visits | legacy_tukey_intervention | followup1 - baseline | -1.870 | -3.586 | -0.155 | 130.361 | 0.027 | NA | Tukey |
| pain_detect | legacy_all_visits | legacy_tukey_intervention | followup2 - baseline | -3.008 | -4.742 | -1.274 | 131.442 | \<0.001 | NA | Tukey |
| pain_detect | legacy_all_visits | legacy_tukey_intervention | followup2 - followup1 | -1.138 | -2.903 | 0.627 | 128.257 | 0.339 | NA | Tukey |
| pain_detect | legacy_all_visits | legacy_tukey_intervention | followup3 - baseline | -1.214 | -3.335 | 0.906 | 130.985 | 0.446 | NA | Tukey |
| pain_detect | legacy_all_visits | legacy_tukey_intervention | followup3 - followup1 | 0.656 | -1.496 | 2.808 | 129.060 | 0.857 | NA | Tukey |
| pain_detect | legacy_all_visits | legacy_tukey_intervention | followup3 - followup2 | 1.794 | -0.346 | 3.935 | 129.017 | 0.134 | NA | Tukey |
| pain_detect | legacy_all_visits | legacy_tukey_control | followup1 - baseline | -1.655 | -3.317 | 0.007 | 127.061 | 0.051 | NA | Tukey |
| pain_detect | legacy_all_visits | legacy_tukey_control | followup2 - baseline | -1.751 | -3.595 | 0.093 | 128.696 | 0.066 | NA | Tukey |
| pain_detect | legacy_all_visits | legacy_tukey_control | followup2 - followup1 | -0.096 | -1.940 | 1.748 | 128.696 | 0.992 | NA | Tukey |
| basmi | legacy_all_visits | legacy_tukey_intervention | followup1 - baseline | -0.161 | -0.519 | 0.198 | 114.752 | 0.538 | NA | Tukey |
| basmi | legacy_all_visits | legacy_tukey_intervention | followup2 - baseline | 0.292 | -0.074 | 0.659 | 115.130 | 0.146 | NA | Tukey |
| basmi | legacy_all_visits | legacy_tukey_intervention | followup2 - followup1 | 0.453 | 0.080 | 0.825 | 109.640 | 0.013 | NA | Tukey |
| basmi | legacy_all_visits | legacy_tukey_control | followup1 - baseline | 0.269 | -0.113 | 0.651 | 109.031 | 0.221 | NA | Tukey |
| basmi | legacy_all_visits | legacy_tukey_control | followup2 - baseline | 0.734 | 0.304 | 1.165 | 111.921 | \<0.001 | NA | Tukey |
| basmi | legacy_all_visits | legacy_tukey_control | followup2 - followup1 | 0.465 | 0.035 | 0.896 | 111.921 | 0.031 | NA | Tukey |

| outcome | model | family | contrast | estimate | lower.CL | upper.CL | df | p.value | p_holm | p_type |
|:---|:---|:---|:---|---:|---:|---:|---:|:---|:---|:---|
| vrs_generally | legacy_all_visits | cross_sectional | IG-CG: baseline | -1.254 | -2.303 | -0.205 | 102.697 | 0.020 | 0.607 | raw |
| vrs_generally | legacy_all_visits | cross_sectional | IG-CG: followup1 | -0.761 | -1.834 | 0.313 | 109.517 | 0.163 | \>0.999 | raw |
| vrs_generally | legacy_all_visits | cross_sectional | IG-CG: followup2 | -1.045 | -2.160 | 0.069 | 121.849 | 0.066 | \>0.999 | raw |
| vrs_back_pain | legacy_all_visits | cross_sectional | IG-CG: baseline | -0.993 | -2.207 | 0.220 | 113.064 | 0.108 | \>0.999 | raw |
| vrs_back_pain | legacy_all_visits | cross_sectional | IG-CG: followup1 | -1.502 | -2.748 | -0.255 | 120.662 | 0.019 | 0.597 | raw |
| vrs_back_pain | legacy_all_visits | cross_sectional | IG-CG: followup2 | -1.036 | -2.339 | 0.267 | 134.500 | 0.118 | \>0.999 | raw |
| pain_detect | legacy_all_visits | cross_sectional | IG-CG: baseline | -2.062 | -5.084 | 0.959 | 84.671 | 0.178 | \>0.999 | raw |
| pain_detect | legacy_all_visits | cross_sectional | IG-CG: followup1 | -2.277 | -5.341 | 0.786 | 88.876 | 0.143 | \>0.999 | raw |
| pain_detect | legacy_all_visits | cross_sectional | IG-CG: followup2 | -3.320 | -6.452 | -0.187 | 96.189 | 0.038 | \>0.999 | raw |
| basmi | legacy_all_visits | cross_sectional | IG-CG: baseline | 0.447 | -0.086 | 0.980 | 97.524 | 0.099 | \>0.999 | raw |
| basmi | legacy_all_visits | cross_sectional | IG-CG: followup1 | 0.018 | -0.530 | 0.565 | 104.610 | 0.949 | \>0.999 | raw |
| basmi | legacy_all_visits | cross_sectional | IG-CG: followup2 | 0.005 | -0.570 | 0.580 | 119.683 | 0.986 | \>0.999 | raw |
| basfi | legacy_all_visits | cross_sectional | IG-CG: baseline | -1.365 | -2.455 | -0.276 | 78.969 | 0.015 | 0.486 | raw |
| basfi | legacy_all_visits | cross_sectional | IG-CG: followup1 | -1.274 | -2.381 | -0.167 | 83.683 | 0.025 | 0.740 | raw |
| basfi | legacy_all_visits | cross_sectional | IG-CG: followup2 | -1.518 | -2.646 | -0.391 | 89.514 | 0.009 | 0.311 | raw |
| bsa_sport | legacy_all_visits | cross_sectional | IG-CG: baseline | -1.645 | -156.754 | 153.465 | 123.347 | 0.983 | \>0.999 | raw |
| bsa_sport | legacy_all_visits | cross_sectional | IG-CG: followup1 | 66.010 | -82.468 | 214.487 | 120.377 | 0.381 | \>0.999 | raw |
| bsa_sport | legacy_all_visits | cross_sectional | IG-CG: followup2 | 121.466 | -64.361 | 307.293 | 129.741 | 0.198 | \>0.999 | raw |
| patient_assessment_well_bein | legacy_all_visits | cross_sectional | IG-CG: baseline | -0.879 | -1.952 | 0.194 | 104.797 | 0.107 | \>0.999 | raw |
| patient_assessment_well_bein | legacy_all_visits | cross_sectional | IG-CG: followup1 | -0.471 | -1.570 | 0.629 | 111.840 | 0.398 | \>0.999 | raw |
| patient_assessment_well_bein | legacy_all_visits | cross_sectional | IG-CG: followup2 | -1.065 | -2.208 | 0.078 | 124.610 | 0.068 | \>0.999 | raw |
| sf_36_physical | legacy_all_visits | cross_sectional | IG-CG: baseline | 2.906 | -1.626 | 7.438 | 96.168 | 0.206 | \>0.999 | raw |
| sf_36_physical | legacy_all_visits | cross_sectional | IG-CG: followup1 | 3.390 | -1.246 | 8.027 | 103.733 | 0.150 | \>0.999 | raw |
| sf_36_physical | legacy_all_visits | cross_sectional | IG-CG: followup2 | 3.999 | -0.678 | 8.676 | 106.827 | 0.093 | \>0.999 | raw |
| sf_36_psychological | legacy_all_visits | cross_sectional | IG-CG: baseline | -2.478 | -7.955 | 2.999 | 104.045 | 0.372 | \>0.999 | raw |
| sf_36_psychological | legacy_all_visits | cross_sectional | IG-CG: followup1 | -3.371 | -8.995 | 2.254 | 112.832 | 0.238 | \>0.999 | raw |
| sf_36_psychological | legacy_all_visits | cross_sectional | IG-CG: followup2 | 1.577 | -4.105 | 7.259 | 116.445 | 0.584 | \>0.999 | raw |
| psqi | legacy_all_visits | cross_sectional | IG-CG: baseline | -2.419 | -4.328 | -0.510 | 88.505 | 0.014 | 0.462 | raw |
| psqi | legacy_all_visits | cross_sectional | IG-CG: followup1 | -2.178 | -4.120 | -0.237 | 93.577 | 0.028 | 0.821 | raw |
| psqi | legacy_all_visits | cross_sectional | IG-CG: followup2 | -2.764 | -4.764 | -0.764 | 103.338 | 0.007 | 0.260 | raw |
| patient_assessment_disease_activity | legacy_all_visits | cross_sectional | IG-CG: baseline | -0.402 | -1.464 | 0.659 | 116.258 | 0.454 | \>0.999 | raw |
| patient_assessment_disease_activity | legacy_all_visits | cross_sectional | IG-CG: followup1 | -0.830 | -1.922 | 0.262 | 124.084 | 0.135 | \>0.999 | raw |
| patient_assessment_disease_activity | legacy_all_visits | cross_sectional | IG-CG: followup2 | -0.780 | -1.924 | 0.364 | 138.395 | 0.180 | \>0.999 | raw |
| basdai | legacy_all_visits | cross_sectional | IG-CG: baseline | -0.807 | -1.848 | 0.235 | 86.698 | 0.127 | \>0.999 | raw |
| basdai | legacy_all_visits | cross_sectional | IG-CG: followup1 | -1.028 | -2.092 | 0.037 | 93.239 | 0.058 | \>0.999 | raw |
| basdai | legacy_all_visits | cross_sectional | IG-CG: followup2 | -1.104 | -2.196 | -0.012 | 101.535 | 0.048 | \>0.999 | raw |

## STEP 5. Attrition and sensitivity analysis (R2.17)

Missingness is evaluated by group, outcome and visit. Control FU3 is
structurally absent and is not counted as attrition. BASMI at
intervention FU3 is not recorded for any participant; confirm the
planned assessment battery, and do not interpret this outcome-level
absence as participant dropout. Participants with and without observed
core-panel outcomes are compared using baseline descriptives/SMD. This
is an outcome-availability proxy, not verified attendance. The visit-row
definition is retained only in STEP 1 to distinguish placeholder rows
from observed data. Outcome-specific complete-visit sensitivity is a
selection-sensitive check, not a correction for informative dropout. The
likelihood-based LMM uses available outcomes under the missing-at-random
assumption conditional on the model; this assumption cannot be verified
from these data.

| outcome | group | visit | baseline_n | n_observed | n_missing | pct_observed |
|:---|:---|:---|---:|---:|---:|---:|
| basdai | intervention | baseline | 42 | 39 | 3 | 92.857 |
| basdai | intervention | followup1 | 42 | 30 | 12 | 71.429 |
| basdai | intervention | followup2 | 42 | 30 | 12 | 71.429 |
| basdai | intervention | followup3 | 42 | 17 | 25 | 40.476 |
| basdai | control | baseline | 29 | 29 | 0 | 100.000 |
| basdai | control | followup1 | 29 | 29 | 0 | 100.000 |
| basdai | control | followup2 | 29 | 22 | 7 | 75.862 |
| basfi | intervention | baseline | 42 | 39 | 3 | 92.857 |
| basfi | intervention | followup1 | 42 | 30 | 12 | 71.429 |
| basfi | intervention | followup2 | 42 | 30 | 12 | 71.429 |
| basfi | intervention | followup3 | 42 | 17 | 25 | 40.476 |
| basfi | control | baseline | 29 | 29 | 0 | 100.000 |
| basfi | control | followup1 | 29 | 29 | 0 | 100.000 |
| basfi | control | followup2 | 29 | 22 | 7 | 75.862 |
| basmi | intervention | baseline | 42 | 40 | 2 | 95.238 |
| basmi | intervention | followup1 | 42 | 32 | 10 | 76.190 |
| basmi | intervention | followup2 | 42 | 30 | 12 | 71.429 |
| basmi | intervention | followup3 | 42 | 0 | 42 | 0.000 |
| basmi | control | baseline | 29 | 29 | 0 | 100.000 |
| basmi | control | followup1 | 29 | 29 | 0 | 100.000 |
| basmi | control | followup2 | 29 | 21 | 8 | 72.414 |
| bsa_sport | intervention | baseline | 42 | 28 | 14 | 66.667 |
| bsa_sport | intervention | followup1 | 42 | 28 | 14 | 66.667 |
| bsa_sport | intervention | followup2 | 42 | 25 | 17 | 59.524 |
| bsa_sport | intervention | followup3 | 42 | 10 | 32 | 23.810 |
| bsa_sport | control | baseline | 29 | 17 | 12 | 58.621 |
| bsa_sport | control | followup1 | 29 | 20 | 9 | 68.966 |
| bsa_sport | control | followup2 | 29 | 10 | 19 | 34.483 |
| pain_detect | intervention | baseline | 42 | 39 | 3 | 92.857 |
| pain_detect | intervention | followup1 | 42 | 32 | 10 | 76.190 |
| pain_detect | intervention | followup2 | 42 | 32 | 10 | 76.190 |
| pain_detect | intervention | followup3 | 42 | 18 | 24 | 42.857 |
| pain_detect | control | baseline | 29 | 29 | 0 | 100.000 |
| pain_detect | control | followup1 | 29 | 29 | 0 | 100.000 |
| pain_detect | control | followup2 | 29 | 22 | 7 | 75.862 |
| patient_assessment_disease_activity | intervention | baseline | 42 | 39 | 3 | 92.857 |
| patient_assessment_disease_activity | intervention | followup1 | 42 | 32 | 10 | 76.190 |
| patient_assessment_disease_activity | intervention | followup2 | 42 | 32 | 10 | 76.190 |
| patient_assessment_disease_activity | intervention | followup3 | 42 | 18 | 24 | 42.857 |
| patient_assessment_disease_activity | control | baseline | 29 | 29 | 0 | 100.000 |
| patient_assessment_disease_activity | control | followup1 | 29 | 29 | 0 | 100.000 |
| patient_assessment_disease_activity | control | followup2 | 29 | 22 | 7 | 75.862 |
| patient_assessment_well_bein | intervention | baseline | 42 | 39 | 3 | 92.857 |
| patient_assessment_well_bein | intervention | followup1 | 42 | 32 | 10 | 76.190 |
| patient_assessment_well_bein | intervention | followup2 | 42 | 32 | 10 | 76.190 |
| patient_assessment_well_bein | intervention | followup3 | 42 | 18 | 24 | 42.857 |
| patient_assessment_well_bein | control | baseline | 29 | 29 | 0 | 100.000 |
| patient_assessment_well_bein | control | followup1 | 29 | 29 | 0 | 100.000 |
| patient_assessment_well_bein | control | followup2 | 29 | 22 | 7 | 75.862 |
| psqi | intervention | baseline | 42 | 39 | 3 | 92.857 |
| psqi | intervention | followup1 | 42 | 32 | 10 | 76.190 |
| psqi | intervention | followup2 | 42 | 31 | 11 | 73.810 |
| psqi | intervention | followup3 | 42 | 18 | 24 | 42.857 |
| psqi | control | baseline | 29 | 29 | 0 | 100.000 |
| psqi | control | followup1 | 29 | 29 | 0 | 100.000 |
| psqi | control | followup2 | 29 | 22 | 7 | 75.862 |
| sf_36_physical | intervention | baseline | 42 | 39 | 3 | 92.857 |
| sf_36_physical | intervention | followup1 | 42 | 30 | 12 | 71.429 |
| sf_36_physical | intervention | followup2 | 42 | 39 | 3 | 92.857 |
| sf_36_physical | intervention | followup3 | 42 | 17 | 25 | 40.476 |
| sf_36_physical | control | baseline | 29 | 29 | 0 | 100.000 |
| sf_36_physical | control | followup1 | 29 | 29 | 0 | 100.000 |
| sf_36_physical | control | followup2 | 29 | 22 | 7 | 75.862 |
| sf_36_psychological | intervention | baseline | 42 | 39 | 3 | 92.857 |
| sf_36_psychological | intervention | followup1 | 42 | 30 | 12 | 71.429 |
| sf_36_psychological | intervention | followup2 | 42 | 39 | 3 | 92.857 |
| sf_36_psychological | intervention | followup3 | 42 | 17 | 25 | 40.476 |
| sf_36_psychological | control | baseline | 29 | 29 | 0 | 100.000 |
| sf_36_psychological | control | followup1 | 29 | 29 | 0 | 100.000 |
| sf_36_psychological | control | followup2 | 29 | 22 | 7 | 75.862 |
| vrs_back_pain | intervention | baseline | 42 | 39 | 3 | 92.857 |
| vrs_back_pain | intervention | followup1 | 42 | 32 | 10 | 76.190 |
| vrs_back_pain | intervention | followup2 | 42 | 32 | 10 | 76.190 |
| vrs_back_pain | intervention | followup3 | 42 | 18 | 24 | 42.857 |
| vrs_back_pain | control | baseline | 29 | 29 | 0 | 100.000 |
| vrs_back_pain | control | followup1 | 29 | 29 | 0 | 100.000 |
| vrs_back_pain | control | followup2 | 29 | 22 | 7 | 75.862 |
| vrs_generally | intervention | baseline | 42 | 39 | 3 | 92.857 |
| vrs_generally | intervention | followup1 | 42 | 32 | 10 | 76.190 |
| vrs_generally | intervention | followup2 | 42 | 32 | 10 | 76.190 |
| vrs_generally | intervention | followup3 | 42 | 18 | 24 | 42.857 |
| vrs_generally | control | baseline | 29 | 29 | 0 | 100.000 |
| vrs_generally | control | followup1 | 29 | 29 | 0 | 100.000 |
| vrs_generally | control | followup2 | 29 | 22 | 7 | 75.862 |

| visit | group | variable | n_observed_core | n_no_core | n_baseline_value_observed | n_baseline_value_no_core | mean_observed | mean_no_core | smd |
|:---|:---|:---|---:|---:|---:|---:|---:|---:|---:|
| followup2 | control | age_years | 22 | 7 | 22 | 7 | 50.091 | 42.429 | 0.647 |
| followup2 | intervention | age_years | 33 | 9 | 32 | 9 | 42.812 | 39.333 | 0.333 |
| followup2 | control | bmi | 22 | 7 | 22 | 7 | 26.636 | 29.186 | -0.517 |
| followup2 | intervention | bmi | 33 | 9 | 31 | 7 | 24.223 | 25.857 | -0.323 |
| followup2 | control | basmi | 22 | 7 | 22 | 7 | 1.555 | 1.371 | 0.137 |
| followup2 | intervention | basmi | 33 | 9 | 33 | 7 | 1.976 | 1.871 | 0.117 |
| followup2 | control | basfi | 22 | 7 | 22 | 7 | 3.628 | 3.853 | -0.098 |
| followup2 | intervention | basfi | 33 | 9 | 32 | 7 | 2.058 | 3.499 | -0.719 |
| followup2 | control | psqi | 22 | 7 | 22 | 7 | 10.000 | 10.143 | -0.038 |
| followup2 | intervention | psqi | 33 | 9 | 32 | 7 | 7.406 | 8.571 | -0.328 |
| followup2 | control | vrs_generally | 22 | 7 | 22 | 7 | 5.000 | 4.857 | 0.074 |
| followup2 | intervention | vrs_generally | 33 | 9 | 32 | 7 | 3.562 | 4.143 | -0.249 |
| followup2 | control | basdai | 22 | 7 | 22 | 7 | 4.609 | 4.429 | 0.085 |
| followup2 | intervention | basdai | 33 | 9 | 32 | 7 | 3.575 | 4.600 | -0.491 |
| followup2 | control | vrs_back_pain | 22 | 7 | 22 | 7 | 4.909 | 6.000 | -0.440 |
| followup2 | intervention | vrs_back_pain | 33 | 9 | 32 | 7 | 4.031 | 4.571 | -0.220 |
| followup2 | control | pain_detect | 22 | 7 | 22 | 7 | 13.545 | 11.857 | 0.244 |
| followup2 | intervention | pain_detect | 33 | 9 | 32 | 7 | 10.500 | 13.714 | -0.538 |
| followup3 | intervention | age_years | 18 | 24 | 18 | 23 | 44.667 | 40.000 | 0.433 |
| followup3 | intervention | bmi | 18 | 24 | 17 | 21 | 24.294 | 24.710 | -0.091 |
| followup3 | intervention | basmi | 18 | 24 | 18 | 22 | 1.967 | 1.950 | 0.021 |
| followup3 | intervention | basfi | 18 | 24 | 18 | 21 | 2.292 | 2.338 | -0.024 |
| followup3 | intervention | psqi | 18 | 24 | 18 | 21 | 7.278 | 7.905 | -0.177 |
| followup3 | intervention | vrs_generally | 18 | 24 | 18 | 21 | 3.556 | 3.762 | -0.090 |
| followup3 | intervention | basdai | 18 | 24 | 18 | 21 | 3.300 | 4.152 | -0.404 |
| followup3 | intervention | vrs_back_pain | 18 | 24 | 18 | 21 | 3.556 | 4.619 | -0.418 |
| followup3 | intervention | pain_detect | 18 | 24 | 18 | 21 | 9.000 | 12.857 | -0.673 |

| outcome | model | family | contrast | estimate | lower.CL | upper.CL | df | p.value | p_holm | p_type |
|:---|:---|:---|:---|---:|---:|---:|---:|:---|:---|:---|
| vrs_generally | complete_visits | difference_in_change | IG change - CG change: followup1 vs baseline | 0.503 | -0.500 | 1.507 | 96.000 | 0.322 | \>0.999 | raw |
| vrs_generally | complete_visits | difference_in_change | IG change - CG change: followup2 vs baseline | 0.260 | -0.744 | 1.263 | 96.000 | 0.609 | \>0.999 | raw |
| vrs_generally | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup1 | 0.178 | -0.656 | 1.011 | 93.541 | 0.673 | \>0.999 | raw |
| vrs_generally | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup2 | -0.054 | -0.955 | 0.846 | 97.398 | 0.905 | \>0.999 | raw |
| vrs_back_pain | complete_visits | difference_in_change | IG change - CG change: followup1 vs baseline | -0.666 | -1.881 | 0.550 | 96.000 | 0.280 | \>0.999 | raw |
| vrs_back_pain | complete_visits | difference_in_change | IG change - CG change: followup2 vs baseline | 0.049 | -1.167 | 1.264 | 96.000 | 0.937 | \>0.999 | raw |
| vrs_back_pain | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup1 | -0.674 | -1.643 | 0.296 | 96.650 | 0.171 | \>0.999 | raw |
| vrs_back_pain | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup2 | -0.178 | -1.225 | 0.869 | 98.999 | 0.736 | \>0.999 | raw |
| pain_detect | complete_visits | difference_in_change | IG change - CG change: followup1 vs baseline | -0.091 | -2.247 | 2.065 | 96.000 | 0.933 | \>0.999 | raw |
| pain_detect | complete_visits | difference_in_change | IG change - CG change: followup2 vs baseline | -0.747 | -2.902 | 1.409 | 96.000 | 0.493 | \>0.999 | raw |
| pain_detect | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup1 | 0.207 | -1.709 | 2.122 | 86.644 | 0.831 | \>0.999 | raw |
| pain_detect | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup2 | -0.794 | -2.848 | 1.260 | 93.317 | 0.445 | \>0.999 | raw |
| basmi | complete_visits | difference_in_change | IG change - CG change: followup1 vs baseline | -0.380 | -0.849 | 0.089 | 92.000 | 0.111 | \>0.999 | raw |
| basmi | complete_visits | difference_in_change | IG change - CG change: followup2 vs baseline | -0.488 | -0.957 | -0.019 | 92.000 | 0.042 | \>0.999 | raw |
| basmi | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup1 | -0.174 | -0.578 | 0.229 | 89.063 | 0.393 | \>0.999 | raw |
| basmi | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup2 | -0.271 | -0.707 | 0.164 | 92.313 | 0.219 | \>0.999 | raw |
| basfi | complete_visits | difference_in_change | IG change - CG change: followup1 vs baseline | 0.013 | -0.685 | 0.711 | 94.000 | 0.971 | \>0.999 | raw |
| basfi | complete_visits | difference_in_change | IG change - CG change: followup2 vs baseline | -0.154 | -0.853 | 0.544 | 94.000 | 0.662 | \>0.999 | raw |
| basfi | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup1 | 0.078 | -0.571 | 0.727 | 86.661 | 0.812 | \>0.999 | raw |
| basfi | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup2 | -0.164 | -0.856 | 0.527 | 91.401 | 0.638 | \>0.999 | raw |
| bsa_sport | complete_visits | difference_in_change | IG change - CG change: followup1 vs baseline | 80.887 | -279.129 | 440.904 | 46.000 | 0.653 | \>0.999 | raw |
| bsa_sport | complete_visits | difference_in_change | IG change - CG change: followup2 vs baseline | 56.825 | -303.192 | 416.842 | 46.000 | 0.752 | \>0.999 | raw |
| bsa_sport | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup1 | 87.393 | -106.571 | 281.358 | 56.000 | 0.371 | \>0.999 | raw |
| bsa_sport | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup2 | 77.846 | -177.166 | 332.858 | 56.000 | 0.543 | \>0.999 | raw |
| patient_assessment_well_bein | complete_visits | difference_in_change | IG change - CG change: followup1 vs baseline | 0.484 | -0.581 | 1.548 | 96.000 | 0.369 | \>0.999 | raw |
| patient_assessment_well_bein | complete_visits | difference_in_change | IG change - CG change: followup2 vs baseline | -0.110 | -1.175 | 0.954 | 96.000 | 0.837 | \>0.999 | raw |
| patient_assessment_well_bein | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup1 | 0.238 | -0.619 | 1.094 | 91.915 | 0.583 | \>0.999 | raw |
| patient_assessment_well_bein | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup2 | -0.398 | -1.317 | 0.520 | 96.198 | 0.392 | \>0.999 | raw |
| sf_36_physical | complete_visits | difference_in_change | IG change - CG change: followup1 vs baseline | 0.855 | -2.836 | 4.546 | 96.000 | 0.647 | \>0.999 | raw |
| sf_36_physical | complete_visits | difference_in_change | IG change - CG change: followup2 vs baseline | 1.684 | -2.007 | 5.375 | 96.000 | 0.367 | \>0.999 | raw |
| sf_36_physical | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup1 | 0.785 | -2.440 | 4.009 | 95.487 | 0.630 | \>0.999 | raw |
| sf_36_physical | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup2 | 1.245 | -2.074 | 4.563 | 97.749 | 0.458 | \>0.999 | raw |
| sf_36_psychological | complete_visits | difference_in_change | IG change - CG change: followup1 vs baseline | -1.248 | -5.616 | 3.119 | 96.000 | 0.572 | \>0.999 | raw |
| sf_36_psychological | complete_visits | difference_in_change | IG change - CG change: followup2 vs baseline | 2.182 | -2.185 | 6.550 | 96.000 | 0.324 | \>0.999 | raw |
| sf_36_psychological | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup1 | -1.845 | -6.286 | 2.596 | 77.025 | 0.411 | \>0.999 | raw |
| sf_36_psychological | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup2 | 2.612 | -1.916 | 7.141 | 80.866 | 0.254 | \>0.999 | raw |
| psqi | complete_visits | difference_in_change | IG change - CG change: followup1 vs baseline | -0.597 | -1.968 | 0.773 | 96.000 | 0.389 | \>0.999 | raw |
| psqi | complete_visits | difference_in_change | IG change - CG change: followup2 vs baseline | -0.659 | -2.030 | 0.712 | 96.000 | 0.342 | \>0.999 | raw |
| psqi | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup1 | 0.050 | -1.486 | 1.586 | 67.120 | 0.948 | \>0.999 | raw |
| psqi | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup2 | -0.345 | -1.951 | 1.261 | 75.820 | 0.670 | \>0.999 | raw |
| patient_assessment_disease_activity | complete_visits | difference_in_change | IG change - CG change: followup1 vs baseline | -0.714 | -1.787 | 0.359 | 96.000 | 0.189 | \>0.999 | raw |
| patient_assessment_disease_activity | complete_visits | difference_in_change | IG change - CG change: followup2 vs baseline | -0.474 | -1.547 | 0.599 | 96.000 | 0.383 | \>0.999 | raw |
| patient_assessment_disease_activity | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup1 | -0.346 | -1.262 | 0.570 | 80.961 | 0.455 | \>0.999 | raw |
| patient_assessment_disease_activity | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup2 | -0.233 | -1.203 | 0.736 | 88.340 | 0.634 | \>0.999 | raw |
| basdai | complete_visits | difference_in_change | IG change - CG change: followup1 vs baseline | -0.241 | -1.016 | 0.533 | 94.000 | 0.537 | \>0.999 | raw |
| basdai | complete_visits | difference_in_change | IG change - CG change: followup2 vs baseline | -0.170 | -0.944 | 0.604 | 94.000 | 0.664 | \>0.999 | raw |
| basdai | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup1 | -0.250 | -0.940 | 0.440 | 89.033 | 0.473 | \>0.999 | raw |
| basdai | baseline_ancova | baseline_adjusted_followup_difference | IG-CG: followup2 | -0.276 | -1.016 | 0.465 | 93.307 | 0.462 | \>0.999 | raw |

| outcome | model | family | contrast | estimate | lower.CL | upper.CL | df | p.value | p_holm | p_type |
|:---|:---|:---|:---|---:|---:|---:|---:|:---|:---|:---|
| vrs_generally | ig_fu3_only | within_intervention | intervention: followup1 - baseline | -0.093 | -0.713 | 0.526 | 81.382 | 0.765 | \>0.999 | raw |
| vrs_generally | ig_fu3_only | within_intervention | intervention: followup2 - baseline | -0.290 | -0.915 | 0.335 | 82.367 | 0.359 | \>0.999 | raw |
| vrs_generally | ig_fu3_only | within_intervention | intervention: followup3 - baseline | -0.356 | -1.121 | 0.409 | 82.248 | 0.357 | \>0.999 | raw |
| vrs_generally | ig_fu3_only | within_intervention | intervention: followup2 - followup1 | -0.197 | -0.836 | 0.442 | 79.494 | 0.542 | \>0.999 | raw |
| vrs_generally | ig_fu3_only | within_intervention | intervention: followup3 - followup1 | -0.263 | -1.041 | 0.516 | 80.497 | 0.504 | \>0.999 | raw |
| vrs_generally | ig_fu3_only | within_intervention | intervention: followup3 - followup2 | -0.066 | -0.840 | 0.708 | 80.392 | 0.866 | \>0.999 | raw |
| vrs_back_pain | ig_fu3_only | within_intervention | intervention: followup1 - baseline | -0.577 | -1.376 | 0.223 | 82.728 | 0.155 | \>0.999 | raw |
| vrs_back_pain | ig_fu3_only | within_intervention | intervention: followup2 - baseline | -0.464 | -1.270 | 0.341 | 83.975 | 0.255 | \>0.999 | raw |
| vrs_back_pain | ig_fu3_only | within_intervention | intervention: followup3 - baseline | -0.276 | -1.261 | 0.709 | 84.322 | 0.579 | \>0.999 | raw |
| vrs_back_pain | ig_fu3_only | within_intervention | intervention: followup2 - followup1 | 0.112 | -0.715 | 0.940 | 80.398 | 0.787 | \>0.999 | raw |
| vrs_back_pain | ig_fu3_only | within_intervention | intervention: followup3 - followup1 | 0.301 | -0.704 | 1.306 | 82.121 | 0.553 | \>0.999 | raw |
| vrs_back_pain | ig_fu3_only | within_intervention | intervention: followup3 - followup2 | 0.188 | -0.812 | 1.189 | 81.883 | 0.709 | \>0.999 | raw |
| pain_detect | ig_fu3_only | within_intervention | intervention: followup1 - baseline | -1.884 | -3.228 | -0.539 | 80.202 | 0.007 | 0.463 | raw |
| pain_detect | ig_fu3_only | within_intervention | intervention: followup2 - baseline | -3.029 | -4.387 | -1.671 | 80.969 | \<0.001 | 0.002 | raw |
| pain_detect | ig_fu3_only | within_intervention | intervention: followup3 - baseline | -1.255 | -2.916 | 0.406 | 80.707 | 0.137 | \>0.999 | raw |
| pain_detect | ig_fu3_only | within_intervention | intervention: followup2 - followup1 | -1.145 | -2.530 | 0.239 | 78.711 | 0.104 | \>0.999 | raw |
| pain_detect | ig_fu3_only | within_intervention | intervention: followup3 - followup1 | 0.629 | -1.058 | 2.316 | 79.339 | 0.460 | \>0.999 | raw |
| pain_detect | ig_fu3_only | within_intervention | intervention: followup3 - followup2 | 1.774 | 0.096 | 3.452 | 79.294 | 0.039 | \>0.999 | raw |
| basmi | ig_fu3_only | within_intervention | intervention: followup1 - baseline | -0.164 | -0.505 | 0.176 | 66.397 | 0.339 | \>0.999 | raw |
| basmi | ig_fu3_only | within_intervention | intervention: followup2 - baseline | 0.294 | -0.054 | 0.642 | 66.994 | 0.097 | \>0.999 | raw |
| basmi | ig_fu3_only | within_intervention | intervention: followup2 - followup1 | 0.458 | 0.099 | 0.817 | 62.095 | 0.013 | 0.899 | raw |
| basfi | ig_fu3_only | within_intervention | intervention: followup1 - baseline | -0.284 | -0.644 | 0.076 | 75.359 | 0.121 | \>0.999 | raw |
| basfi | ig_fu3_only | within_intervention | intervention: followup2 - baseline | -0.271 | -0.631 | 0.090 | 75.399 | 0.139 | \>0.999 | raw |
| basfi | ig_fu3_only | within_intervention | intervention: followup3 - baseline | 0.071 | -0.373 | 0.515 | 75.384 | 0.750 | \>0.999 | raw |
| basfi | ig_fu3_only | within_intervention | intervention: followup2 - followup1 | 0.013 | -0.354 | 0.380 | 73.610 | 0.943 | \>0.999 | raw |
| basfi | ig_fu3_only | within_intervention | intervention: followup3 - followup1 | 0.355 | -0.096 | 0.806 | 74.249 | 0.121 | \>0.999 | raw |
| basfi | ig_fu3_only | within_intervention | intervention: followup3 - followup2 | 0.342 | -0.105 | 0.789 | 74.104 | 0.132 | \>0.999 | raw |
| bsa_sport | ig_fu3_only | within_intervention | intervention: followup1 - baseline | 65.618 | -71.006 | 202.243 | 64.374 | 0.341 | \>0.999 | raw |
| bsa_sport | ig_fu3_only | within_intervention | intervention: followup2 - baseline | 92.685 | -47.719 | 233.090 | 63.409 | 0.192 | \>0.999 | raw |
| bsa_sport | ig_fu3_only | within_intervention | intervention: followup3 - baseline | 158.478 | -35.020 | 351.977 | 69.672 | 0.107 | \>0.999 | raw |
| bsa_sport | ig_fu3_only | within_intervention | intervention: followup2 - followup1 | 27.067 | -112.809 | 166.944 | 62.125 | 0.700 | \>0.999 | raw |
| bsa_sport | ig_fu3_only | within_intervention | intervention: followup3 - followup1 | 92.860 | -99.713 | 285.433 | 68.283 | 0.339 | \>0.999 | raw |
| bsa_sport | ig_fu3_only | within_intervention | intervention: followup3 - followup2 | 65.793 | -128.978 | 260.563 | 66.989 | 0.502 | \>0.999 | raw |
| patient_assessment_well_bein | ig_fu3_only | within_intervention | intervention: followup1 - baseline | -0.351 | -1.045 | 0.344 | 81.678 | 0.318 | \>0.999 | raw |
| patient_assessment_well_bein | ig_fu3_only | within_intervention | intervention: followup2 - baseline | -0.601 | -1.302 | 0.099 | 82.856 | 0.091 | \>0.999 | raw |
| patient_assessment_well_bein | ig_fu3_only | within_intervention | intervention: followup3 - baseline | -0.369 | -1.226 | 0.488 | 83.011 | 0.394 | \>0.999 | raw |
| patient_assessment_well_bein | ig_fu3_only | within_intervention | intervention: followup2 - followup1 | -0.251 | -0.969 | 0.468 | 79.457 | 0.490 | \>0.999 | raw |
| patient_assessment_well_bein | ig_fu3_only | within_intervention | intervention: followup3 - followup1 | -0.018 | -0.892 | 0.855 | 80.926 | 0.967 | \>0.999 | raw |
| patient_assessment_well_bein | ig_fu3_only | within_intervention | intervention: followup3 - followup2 | 0.232 | -0.637 | 1.101 | 80.737 | 0.596 | \>0.999 | raw |
| sf_36_physical | ig_fu3_only | within_intervention | intervention: followup1 - baseline | 2.748 | 0.487 | 5.008 | 80.874 | 0.018 | \>0.999 | raw |
| sf_36_physical | ig_fu3_only | within_intervention | intervention: followup2 - baseline | 2.015 | -0.091 | 4.121 | 81.685 | 0.061 | \>0.999 | raw |
| sf_36_physical | ig_fu3_only | within_intervention | intervention: followup3 - baseline | 2.733 | -0.064 | 5.531 | 81.660 | 0.055 | \>0.999 | raw |
| sf_36_physical | ig_fu3_only | within_intervention | intervention: followup2 - followup1 | -0.733 | -2.993 | 1.528 | 80.874 | 0.521 | \>0.999 | raw |
| sf_36_physical | ig_fu3_only | within_intervention | intervention: followup3 - followup1 | -0.015 | -2.908 | 2.878 | 80.848 | 0.992 | \>0.999 | raw |
| sf_36_physical | ig_fu3_only | within_intervention | intervention: followup3 - followup2 | 0.718 | -2.079 | 3.516 | 81.660 | 0.611 | \>0.999 | raw |
| sf_36_psychological | ig_fu3_only | within_intervention | intervention: followup1 - baseline | 0.458 | -2.794 | 3.709 | 83.465 | 0.780 | \>0.999 | raw |
| sf_36_psychological | ig_fu3_only | within_intervention | intervention: followup2 - baseline | 3.085 | 0.059 | 6.111 | 84.336 | 0.046 | \>0.999 | raw |
| sf_36_psychological | ig_fu3_only | within_intervention | intervention: followup3 - baseline | -0.568 | -4.587 | 3.450 | 84.725 | 0.779 | \>0.999 | raw |
| sf_36_psychological | ig_fu3_only | within_intervention | intervention: followup2 - followup1 | 2.628 | -0.624 | 5.879 | 83.465 | 0.112 | \>0.999 | raw |
| sf_36_psychological | ig_fu3_only | within_intervention | intervention: followup3 - followup1 | -1.026 | -5.186 | 3.135 | 83.681 | 0.625 | \>0.999 | raw |
| sf_36_psychological | ig_fu3_only | within_intervention | intervention: followup3 - followup2 | -3.654 | -7.672 | 0.365 | 84.725 | 0.074 | \>0.999 | raw |
| psqi | ig_fu3_only | within_intervention | intervention: followup1 - baseline | -0.831 | -1.726 | 0.063 | 80.511 | 0.068 | \>0.999 | raw |
| psqi | ig_fu3_only | within_intervention | intervention: followup2 - baseline | -0.891 | -1.797 | 0.015 | 80.703 | 0.054 | \>0.999 | raw |
| psqi | ig_fu3_only | within_intervention | intervention: followup3 - baseline | 0.066 | -1.039 | 1.170 | 81.144 | 0.906 | \>0.999 | raw |
| psqi | ig_fu3_only | within_intervention | intervention: followup2 - followup1 | -0.060 | -0.984 | 0.864 | 78.318 | 0.898 | \>0.999 | raw |
| psqi | ig_fu3_only | within_intervention | intervention: followup3 - followup1 | 0.897 | -0.226 | 2.020 | 79.623 | 0.116 | \>0.999 | raw |
| psqi | ig_fu3_only | within_intervention | intervention: followup3 - followup2 | 0.957 | -0.162 | 2.075 | 79.201 | 0.093 | \>0.999 | raw |
| patient_assessment_disease_activity | ig_fu3_only | within_intervention | intervention: followup1 - baseline | -1.249 | -2.026 | -0.473 | 82.811 | 0.002 | 0.138 | raw |
| patient_assessment_disease_activity | ig_fu3_only | within_intervention | intervention: followup2 - baseline | -1.041 | -1.823 | -0.259 | 84.234 | 0.010 | 0.666 | raw |
| patient_assessment_disease_activity | ig_fu3_only | within_intervention | intervention: followup3 - baseline | -1.153 | -2.108 | -0.197 | 85.178 | 0.019 | \>0.999 | raw |
| patient_assessment_disease_activity | ig_fu3_only | within_intervention | intervention: followup2 - followup1 | 0.208 | -0.597 | 1.013 | 80.222 | 0.608 | \>0.999 | raw |
| patient_assessment_disease_activity | ig_fu3_only | within_intervention | intervention: followup3 - followup1 | 0.097 | -0.880 | 1.073 | 82.688 | 0.845 | \>0.999 | raw |
| patient_assessment_disease_activity | ig_fu3_only | within_intervention | intervention: followup3 - followup2 | -0.111 | -1.083 | 0.860 | 82.306 | 0.820 | \>0.999 | raw |
| basdai | ig_fu3_only | within_intervention | intervention: followup1 - baseline | -0.538 | -1.007 | -0.069 | 76.960 | 0.025 | \>0.999 | raw |
| basdai | ig_fu3_only | within_intervention | intervention: followup2 - baseline | -0.446 | -0.915 | 0.024 | 77.018 | 0.063 | \>0.999 | raw |
| basdai | ig_fu3_only | within_intervention | intervention: followup3 - baseline | -0.376 | -0.955 | 0.202 | 77.068 | 0.199 | \>0.999 | raw |
| basdai | ig_fu3_only | within_intervention | intervention: followup2 - followup1 | 0.092 | -0.387 | 0.572 | 74.579 | 0.703 | \>0.999 | raw |
| basdai | ig_fu3_only | within_intervention | intervention: followup3 - followup1 | 0.162 | -0.427 | 0.750 | 75.521 | 0.586 | \>0.999 | raw |
| basdai | ig_fu3_only | within_intervention | intervention: followup3 - followup2 | 0.070 | -0.514 | 0.654 | 75.311 | 0.813 | \>0.999 | raw |

## STEP 6. Model diagnostics (R2.11, R4)

Residual skewness, Q-Q correlation, association of absolute residuals
with fitted values, extreme standardized residuals, singularity, rank
deficiency, fitting warnings and errors are reported. These are
screening summaries, not formal model validation. If plots are enabled,
residual-versus-fitted and Q-Q plots are saved for the
trajectory-adjusted models and log1p BSA-Sport sensitivity. No automatic
rejection based on Shapiro-Wilk or arbitrary diagnostic thresholds.
BSA-Sport log1p contrasts are on the log(1 + score) scale and are not
directly comparable in units to original-scale mean differences.
Negative BSA-Sport observations, if present, are excluded only from the
log1p sensitivity and flagged in STEP 3.

| outcome | model | singular | dropped_fixed | residual_sd | residual_skew | residual_fitted_abs_cor | qq_cor | max_abs_std_residual | warnings | error |
|:---|:---|:---|---:|---:|---:|---:|---:|---:|:---|:---|
| vrs_generally | adjusted_core | FALSE | 0 | 1.214 | 0.180 | -0.051 | 0.995 | 2.457 |  | NA |
| vrs_generally | adjusted_expanded | FALSE | 0 | 1.208 | 0.431 | -0.153 | 0.992 | 2.780 |  | NA |
| vrs_generally | adjusted_trajectory | FALSE | 0 | 1.218 | 0.141 | -0.056 | 0.996 | 2.269 |  | NA |
| vrs_back_pain | adjusted_core | FALSE | 0 | 1.477 | 0.511 | 0.019 | 0.984 | 2.899 |  | NA |
| vrs_back_pain | adjusted_expanded | FALSE | 0 | 1.465 | 0.831 | -0.012 | 0.974 | 3.517 |  | NA |
| vrs_back_pain | adjusted_trajectory | FALSE | 0 | 1.490 | 0.363 | 0.021 | 0.987 | 2.897 |  | NA |
| pain_detect | adjusted_core | FALSE | 0 | 2.705 | 0.224 | 0.065 | 0.994 | 2.538 |  | NA |
| pain_detect | adjusted_expanded | FALSE | 0 | 2.697 | 0.159 | 0.074 | 0.996 | 2.612 |  | NA |
| pain_detect | adjusted_trajectory | FALSE | 0 | 2.757 | 0.208 | 0.023 | 0.996 | 2.489 |  | NA |
| basmi | adjusted_core | FALSE | 0 | 0.560 | 0.393 | 0.196 | 0.994 | 2.702 |  | NA |
| basmi | adjusted_expanded | FALSE | 0 | 0.560 | 0.330 | 0.183 | 0.995 | 2.689 |  | NA |
| basmi | adjusted_trajectory | FALSE | 0 | 0.572 | 0.339 | 0.199 | 0.995 | 2.485 |  | NA |
| basfi | adjusted_core | FALSE | 0 | 0.884 | -0.386 | 0.243 | 0.957 | 4.378 |  | NA |
| basfi | adjusted_expanded | FALSE | 0 | 0.884 | -0.570 | 0.253 | 0.960 | 4.493 |  | NA |
| basfi | adjusted_trajectory | FALSE | 0 | 0.884 | -0.409 | 0.254 | 0.966 | 4.053 |  | NA |
| bsa_sport | adjusted_core | FALSE | 0 | 215.114 | 3.310 | 0.638 | 0.814 | 5.432 |  | NA |
| bsa_sport | adjusted_expanded | FALSE | 0 | 216.403 | 3.147 | 0.656 | 0.828 | 5.367 |  | NA |
| bsa_sport | adjusted_trajectory | FALSE | 0 | 200.269 | 2.769 | 0.659 | 0.854 | 4.569 |  | NA |
| patient_assessment_well_bein | adjusted_core | FALSE | 0 | 1.290 | 0.402 | -0.026 | 0.986 | 3.425 |  | NA |
| patient_assessment_well_bein | adjusted_expanded | FALSE | 0 | 1.282 | 0.501 | -0.056 | 0.982 | 3.530 |  | NA |
| patient_assessment_well_bein | adjusted_trajectory | FALSE | 0 | 1.298 | 0.347 | -0.025 | 0.990 | 3.151 |  | NA |
| sf_36_physical | adjusted_core | FALSE | 0 | 4.734 | -0.151 | -0.023 | 0.988 | 2.939 |  | NA |
| sf_36_physical | adjusted_expanded | FALSE | 0 | 4.718 | -0.203 | -0.008 | 0.990 | 3.144 |  | NA |
| sf_36_physical | adjusted_trajectory | FALSE | 0 | 4.576 | -0.217 | 0.012 | 0.991 | 2.819 |  | NA |
| sf_36_psychological | adjusted_core | FALSE | 0 | 5.901 | 0.252 | -0.092 | 0.991 | 3.309 |  | NA |
| sf_36_psychological | adjusted_expanded | FALSE | 0 | 5.906 | 0.337 | -0.111 | 0.991 | 3.342 |  | NA |
| sf_36_psychological | adjusted_trajectory | FALSE | 0 | 5.864 | 0.265 | -0.097 | 0.991 | 3.261 |  | NA |
| psqi | adjusted_core | FALSE | 0 | 1.857 | 0.248 | 0.052 | 0.993 | 2.259 |  | NA |
| psqi | adjusted_expanded | FALSE | 0 | 1.848 | 0.020 | 0.064 | 0.994 | 2.546 |  | NA |
| psqi | adjusted_trajectory | FALSE | 0 | 1.877 | 0.190 | 0.087 | 0.994 | 2.103 |  | NA |
| patient_assessment_disease_activity | adjusted_core | FALSE | 0 | 1.354 | 0.562 | 0.072 | 0.987 | 2.872 |  | NA |
| patient_assessment_disease_activity | adjusted_expanded | FALSE | 0 | 1.343 | 0.854 | -0.013 | 0.977 | 3.204 |  | NA |
| patient_assessment_disease_activity | adjusted_trajectory | FALSE | 0 | 1.332 | 0.499 | 0.053 | 0.990 | 2.634 |  | NA |
| basdai | adjusted_core | FALSE | 0 | 0.974 | -0.354 | 0.215 | 0.990 | 3.235 |  | NA |
| basdai | adjusted_expanded | FALSE | 0 | 0.968 | -0.286 | 0.221 | 0.994 | 3.184 |  | NA |
| basdai | adjusted_trajectory | FALSE | 0 | 0.979 | -0.269 | 0.214 | 0.992 | 2.914 |  | NA |
| bsa_sport | bsa_log1p | FALSE | 0 | 0.597 | -0.238 | 0.065 | 0.980 | 2.806 |  | NA |

| outcome | model | family | contrast | estimate | lower.CL | upper.CL | df | p.value | p_holm | p_type |
|:---|:---|:---|:---|---:|---:|---:|---:|:---|:---|:---|
| bsa_sport | bsa_log1p | difference_in_change | IG change - CG change: followup1 vs baseline | 0.331 | -0.205 | 0.867 | 68.883 | 0.222 | 0.445 | raw |
| bsa_sport | bsa_log1p | difference_in_change | IG change - CG change: followup2 vs baseline | 0.303 | -0.337 | 0.944 | 75.743 | 0.349 | 0.445 | raw |

## STEP 7. Figure 2 (combined panels A-C; R4)

The original Figure 2 outcomes are retained: overall pain, back pain and
PainDETECT. The combined figure contains three panels (A-C), a shared
group legend, and no embedded caption. Individual observations and EMMs
are derived from the same outcome-specific trajectory-adjusted model
sample. FU3 is excluded from the comparative figure. The figure is saved
locally as PNG and PDF, without displaying it in the GFM report. Set
`make_plots <- FALSE` to suppress plot creation.

## STEP 8. Export and review checkpoints

### 8.1 Manuscript-ready statistical tables (provisional until source confirmation)

The trajectory-adjusted model is recommended as the main comparative
model for the revision because baseline age, sex and BMI are allowed to
have visit-specific associations with the outcome. This decision is
methodological, not based on the p-values. All other fitted models
remain available for sensitivity and historical verification. No patient
eligibility rule, endpoint hierarchy, score or raw datum is changed. The
original-scale BSA-Sport model is retained for comparability, but its
results require particular caution given the residual diagnostics; the
log1p sensitivity is reported separately. All confidence intervals are
pointwise, not multiplicity-adjusted.

| group        | baseline_n |
|:-------------|-----------:|
| intervention |         42 |
| control      |         29 |

| Variable | Intervention | Control | SMD |
|:---|:---|:---|---:|
| Age, years | 42.05 (10.76); n=41 | 48.24 (11.12); n=29 | -0.566 |
| Female | 32 (76.2%); n=42 | 21 (72.4%); n=29 | 0.087 |
| BMI, kg/m2 | 24.52 (4.66); n=38 | 27.25 (5.04); n=29 | -0.562 |
| Disease duration (source units, to confirm) | 4.00 \[2.00; 7.00\]; n=42 | 4.00 \[2.00; 8.00\]; n=29 | 0.108 |
| CRP, mg/L | 5.20 \[5.00; 5.20\]; n=39 | 5.20 \[5.00; 5.20\]; n=27 | -0.280 |
| Overall pain (VRS) | 3.67 (2.26); n=39 | 4.97 (1.88); n=29 | -0.624 |
| Back pain (VRS) | 4.13 (2.58); n=39 | 5.17 (2.42); n=29 | -0.418 |
| PainDETECT | 11.08 (6.00); n=39 | 13.14 (6.66); n=29 | -0.325 |
| BASMI | 1.96 (0.81); n=40 | 1.51 (1.32); n=29 | 0.408 |
| BASFI | 2.32 (1.93); n=39 | 3.68 (2.39); n=29 | -0.629 |
| BSA-Sport | 150.00 \[77.81; 228.75\]; n=28 | 180.00 \[95.00; 240.00\]; n=17 | -0.113 |
| Patient-assessed well-being | 4.31 (2.28); n=39 | 5.24 (2.28); n=29 | -0.409 |
| SF-36 physical | 40.58 (10.11); n=39 | 38.00 (9.30); n=29 | 0.265 |
| SF-36 psychological | 42.09 (12.30); n=39 | 44.43 (10.79); n=29 | -0.202 |
| PSQI | 7.62 (3.57); n=39 | 10.03 (3.82); n=29 | -0.654 |
| Patient-assessed disease activity | 4.67 (2.39); n=39 | 5.10 (2.27); n=29 | -0.187 |
| BASDAI | 3.76 (2.13); n=39 | 4.57 (2.15); n=29 | -0.377 |
| Physical activity: High | 11 (28.9%); n=38 | 6 (20.7%); n=29 | NA |
| Physical activity: Low | 7 (18.4%); n=38 | 7 (24.1%); n=29 | NA |
| Physical activity: Moderate | 11 (28.9%); n=38 | 12 (41.4%); n=29 | NA |
| Physical activity: No | 9 (23.7%); n=38 | 4 (13.8%); n=29 | NA |
| Physical activity: missing | 4/42 | 0/29 | NA |

| Outcome | intervention_BL | intervention_FU1 | intervention_FU2 | control_BL | control_FU1 | control_FU2 |
|:---|:---|:---|:---|:---|:---|:---|
| Overall pain (VRS) | 3.93 \[3.18; 4.69\]; n=37 | 3.62 \[2.82; 4.43\]; n=30 | 3.79 \[2.99; 4.59\]; n=29 | 4.76 \[3.94; 5.59\]; n=29 | 4.10 \[3.27; 4.93\]; n=29 | 4.32 \[3.42; 5.21\]; n=22 |
| Back pain (VRS) | 3.96 \[3.09; 4.83\]; n=37 | 3.33 \[2.40; 4.26\]; n=30 | 3.83 \[2.90; 4.76\]; n=29 | 4.84 \[3.89; 5.79\]; n=29 | 4.67 \[3.71; 5.63\]; n=29 | 4.49 \[3.44; 5.53\]; n=22 |
| PainDETECT | 11.07 \[8.90; 13.25\]; n=37 | 9.45 \[7.19; 11.72\]; n=30 | 8.69 \[6.43; 10.96\]; n=29 | 12.16 \[9.79; 14.54\]; n=29 | 10.08 \[7.69; 12.46\]; n=29 | 10.42 \[7.91; 12.93\]; n=22 |
| BASMI | 1.93 \[1.59; 2.27\]; n=35 | 1.77 \[1.41; 2.13\]; n=29 | 2.12 \[1.75; 2.49\]; n=27 | 1.22 \[0.85; 1.58\]; n=29 | 1.43 \[1.06; 1.80\]; n=29 | 1.92 \[1.51; 2.32\]; n=21 |
| BASFI | 2.50 \[1.77; 3.22\]; n=37 | 2.25 \[1.48; 3.02\]; n=28 | 2.34 \[1.57; 3.10\]; n=28 | 3.20 \[2.41; 3.99\]; n=29 | 2.85 \[2.06; 3.64\]; n=29 | 2.87 \[2.04; 3.70\]; n=22 |
| BSA-Sport | 215.81 \[106.81; 324.80\]; n=26 | 271.74 \[162.42; 381.05\]; n=26 | 372.04 \[253.59; 490.48\]; n=23 | 190.10 \[59.05; 321.15\]; n=17 | 144.04 \[13.32; 274.76\]; n=20 | 267.41 \[102.36; 432.47\]; n=10 |
| Patient-assessed well-being | 4.64 \[3.86; 5.43\]; n=37 | 4.24 \[3.40; 5.07\]; n=30 | 3.95 \[3.11; 4.78\]; n=29 | 5.29 \[4.43; 6.15\]; n=29 | 4.33 \[3.47; 5.19\]; n=29 | 4.81 \[3.87; 5.74\]; n=22 |
| SF-36 physical | 40.14 \[37.05; 43.23\]; n=37 | 42.86 \[39.52; 46.20\]; n=28 | 41.34 \[38.08; 44.59\]; n=34 | 40.39 \[37.02; 43.75\]; n=29 | 41.40 \[38.02; 44.78\]; n=29 | 41.25 \[37.63; 44.86\]; n=22 |
| SF-36 psychological | 41.60 \[37.38; 45.81\]; n=37 | 42.95 \[38.42; 47.48\]; n=28 | 44.45 \[40.03; 48.87\]; n=34 | 45.05 \[40.45; 49.64\]; n=29 | 47.64 \[43.02; 52.25\]; n=29 | 43.87 \[38.97; 48.77\]; n=22 |
| PSQI | 7.86 \[6.48; 9.23\]; n=37 | 6.74 \[5.30; 8.18\]; n=30 | 6.82 \[5.37; 8.26\]; n=29 | 9.69 \[8.18; 11.19\]; n=29 | 8.25 \[6.73; 9.76\]; n=29 | 9.01 \[7.41; 10.61\]; n=22 |
| Patient-assessed disease activity | 4.67 \[3.88; 5.45\]; n=37 | 3.45 \[2.61; 4.28\]; n=30 | 4.04 \[3.20; 4.88\]; n=29 | 4.92 \[4.07; 5.78\]; n=29 | 4.06 \[3.20; 4.92\]; n=29 | 4.36 \[3.42; 5.30\]; n=22 |
| BASDAI | 3.85 \[3.10; 4.61\]; n=37 | 3.31 \[2.51; 4.12\]; n=28 | 3.74 \[2.93; 4.55\]; n=28 | 4.28 \[3.45; 5.11\]; n=29 | 4.01 \[3.18; 4.84\]; n=29 | 4.16 \[3.29; 5.04\]; n=22 |

| Outcome | Visit | n_ig | n_cg | IG change minus CG change \[95% CI\] | p | Holm_p | Interaction_p | Interaction_Holm_p |
|:---|:---|---:|---:|:---|:---|:---|:---|:---|
| Overall pain (VRS) | FU1 | 37 | 29 | 0.35 \[-0.58; 1.29\] | 0.457 | \>0.999 | 0.723 | \>0.999 |
| Overall pain (VRS) | FU2 | 37 | 29 | 0.31 \[-0.69; 1.31\] | 0.543 | \>0.999 | 0.723 | \>0.999 |
| Back pain (VRS) | FU1 | 37 | 29 | -0.46 \[-1.60; 0.68\] | 0.428 | \>0.999 | 0.523 | \>0.999 |
| Back pain (VRS) | FU2 | 37 | 29 | 0.23 \[-0.99; 1.45\] | 0.715 | \>0.999 | 0.523 | \>0.999 |
| PainDETECT | FU1 | 37 | 29 | 0.47 \[-1.66; 2.59\] | 0.662 | \>0.999 | 0.635 | \>0.999 |
| PainDETECT | FU2 | 37 | 29 | -0.64 \[-2.91; 1.64\] | 0.581 | \>0.999 | 0.635 | \>0.999 |
| BASMI | FU1 | 35 | 29 | -0.37 \[-0.82; 0.08\] | 0.110 | \>0.999 | 0.086 | \>0.999 |
| BASMI | FU2 | 35 | 29 | -0.51 \[-1.00; -0.03\] | 0.037 | 0.883 | 0.086 | \>0.999 |
| BASFI | FU1 | 37 | 29 | 0.10 \[-0.59; 0.79\] | 0.773 | \>0.999 | 0.901 | \>0.999 |
| BASFI | FU2 | 37 | 29 | 0.17 \[-0.58; 0.91\] | 0.656 | \>0.999 | 0.901 | \>0.999 |
| BSA-Sport | FU1 | 30 | 23 | 101.99 \[-97.57; 301.54\] | 0.312 | \>0.999 | 0.575 | \>0.999 |
| BSA-Sport | FU2 | 30 | 23 | 78.91 \[-143.54; 301.37\] | 0.483 | \>0.999 | 0.575 | \>0.999 |
| Patient-assessed well-being | FU1 | 37 | 29 | 0.55 \[-0.44; 1.55\] | 0.275 | \>0.999 | 0.333 | \>0.999 |
| Patient-assessed well-being | FU2 | 37 | 29 | -0.21 \[-1.28; 0.85\] | 0.691 | \>0.999 | 0.333 | \>0.999 |
| SF-36 physical | FU1 | 37 | 29 | 1.71 \[-1.85; 5.27\] | 0.343 | \>0.999 | 0.614 | \>0.999 |
| SF-36 physical | FU2 | 37 | 29 | 0.34 \[-3.32; 4.00\] | 0.856 | \>0.999 | 0.614 | \>0.999 |
| SF-36 psychological | FU1 | 37 | 29 | -1.23 \[-5.79; 3.33\] | 0.594 | \>0.999 | 0.087 | \>0.999 |
| SF-36 psychological | FU2 | 37 | 29 | 4.03 \[-0.66; 8.72\] | 0.091 | \>0.999 | 0.087 | \>0.999 |
| PSQI | FU1 | 37 | 29 | 0.33 \[-1.12; 1.77\] | 0.656 | \>0.999 | 0.683 | \>0.999 |
| PSQI | FU2 | 37 | 29 | -0.36 \[-1.91; 1.18\] | 0.644 | \>0.999 | 0.683 | \>0.999 |
| Patient-assessed disease activity | FU1 | 37 | 29 | -0.36 \[-1.38; 0.66\] | 0.486 | \>0.999 | 0.763 | \>0.999 |
| Patient-assessed disease activity | FU2 | 37 | 29 | -0.06 \[-1.16; 1.03\] | 0.908 | \>0.999 | 0.763 | \>0.999 |
| BASDAI | FU1 | 37 | 29 | -0.27 \[-1.04; 0.50\] | 0.490 | \>0.999 | 0.740 | \>0.999 |
| BASDAI | FU2 | 37 | 29 | 0.00 \[-0.82; 0.82\] | \>0.999 | \>0.999 | 0.740 | \>0.999 |

| Outcome | contrast | Estimate \[95% CI\] | p | Holm_p |
|:---|:---|:---|:---|:---|
| Overall pain (VRS) | intervention: followup3 - baseline | -0.36 \[-1.12; 0.41\] | 0.357 | \>0.999 |
| Overall pain (VRS) | intervention: followup3 - followup1 | -0.26 \[-1.04; 0.52\] | 0.504 | \>0.999 |
| Overall pain (VRS) | intervention: followup3 - followup2 | -0.07 \[-0.84; 0.71\] | 0.866 | \>0.999 |
| Back pain (VRS) | intervention: followup3 - baseline | -0.28 \[-1.26; 0.71\] | 0.579 | \>0.999 |
| Back pain (VRS) | intervention: followup3 - followup1 | 0.30 \[-0.70; 1.31\] | 0.553 | \>0.999 |
| Back pain (VRS) | intervention: followup3 - followup2 | 0.19 \[-0.81; 1.19\] | 0.709 | \>0.999 |
| PainDETECT | intervention: followup3 - baseline | -1.25 \[-2.92; 0.41\] | 0.137 | \>0.999 |
| PainDETECT | intervention: followup3 - followup1 | 0.63 \[-1.06; 2.32\] | 0.460 | \>0.999 |
| PainDETECT | intervention: followup3 - followup2 | 1.77 \[0.10; 3.45\] | 0.039 | \>0.999 |
| BASFI | intervention: followup3 - baseline | 0.07 \[-0.37; 0.52\] | 0.750 | \>0.999 |
| BASFI | intervention: followup3 - followup1 | 0.36 \[-0.10; 0.81\] | 0.121 | \>0.999 |
| BASFI | intervention: followup3 - followup2 | 0.34 \[-0.11; 0.79\] | 0.132 | \>0.999 |
| BSA-Sport | intervention: followup3 - baseline | 158.48 \[-35.02; 351.98\] | 0.107 | \>0.999 |
| BSA-Sport | intervention: followup3 - followup1 | 92.86 \[-99.71; 285.43\] | 0.339 | \>0.999 |
| BSA-Sport | intervention: followup3 - followup2 | 65.79 \[-128.98; 260.56\] | 0.502 | \>0.999 |
| Patient-assessed well-being | intervention: followup3 - baseline | -0.37 \[-1.23; 0.49\] | 0.394 | \>0.999 |
| Patient-assessed well-being | intervention: followup3 - followup1 | -0.02 \[-0.89; 0.86\] | 0.967 | \>0.999 |
| Patient-assessed well-being | intervention: followup3 - followup2 | 0.23 \[-0.64; 1.10\] | 0.596 | \>0.999 |
| SF-36 physical | intervention: followup3 - baseline | 2.73 \[-0.06; 5.53\] | 0.055 | \>0.999 |
| SF-36 physical | intervention: followup3 - followup1 | -0.01 \[-2.91; 2.88\] | 0.992 | \>0.999 |
| SF-36 physical | intervention: followup3 - followup2 | 0.72 \[-2.08; 3.52\] | 0.611 | \>0.999 |
| SF-36 psychological | intervention: followup3 - baseline | -0.57 \[-4.59; 3.45\] | 0.779 | \>0.999 |
| SF-36 psychological | intervention: followup3 - followup1 | -1.03 \[-5.19; 3.13\] | 0.625 | \>0.999 |
| SF-36 psychological | intervention: followup3 - followup2 | -3.65 \[-7.67; 0.36\] | 0.074 | \>0.999 |
| PSQI | intervention: followup3 - baseline | 0.07 \[-1.04; 1.17\] | 0.906 | \>0.999 |
| PSQI | intervention: followup3 - followup1 | 0.90 \[-0.23; 2.02\] | 0.116 | \>0.999 |
| PSQI | intervention: followup3 - followup2 | 0.96 \[-0.16; 2.08\] | 0.093 | \>0.999 |
| Patient-assessed disease activity | intervention: followup3 - baseline | -1.15 \[-2.11; -0.20\] | 0.019 | \>0.999 |
| Patient-assessed disease activity | intervention: followup3 - followup1 | 0.10 \[-0.88; 1.07\] | 0.845 | \>0.999 |
| Patient-assessed disease activity | intervention: followup3 - followup2 | -0.11 \[-1.08; 0.86\] | 0.820 | \>0.999 |
| BASDAI | intervention: followup3 - baseline | -0.38 \[-0.95; 0.20\] | 0.199 | \>0.999 |
| BASDAI | intervention: followup3 - followup1 | 0.16 \[-0.43; 0.75\] | 0.586 | \>0.999 |
| BASDAI | intervention: followup3 - followup2 | 0.07 \[-0.51; 0.65\] | 0.813 | \>0.999 |

| Outcome | intervention_BL | intervention_FU1 | intervention_FU2 | intervention_FU3 | control_BL | control_FU1 | control_FU2 |
|:---|:---|:---|:---|:---|:---|:---|:---|
| BASDAI | 39/42 (92.9%) | 30/42 (71.4%) | 30/42 (71.4%) | 17/42 (40.5%) | 29/29 (100.0%) | 29/29 (100.0%) | 22/29 (75.9%) |
| BASFI | 39/42 (92.9%) | 30/42 (71.4%) | 30/42 (71.4%) | 17/42 (40.5%) | 29/29 (100.0%) | 29/29 (100.0%) | 22/29 (75.9%) |
| BASMI | 40/42 (95.2%) | 32/42 (76.2%) | 30/42 (71.4%) | Not available (0 recorded) | 29/29 (100.0%) | 29/29 (100.0%) | 21/29 (72.4%) |
| BSA-Sport | 28/42 (66.7%) | 28/42 (66.7%) | 25/42 (59.5%) | 10/42 (23.8%) | 17/29 (58.6%) | 20/29 (69.0%) | 10/29 (34.5%) |
| PainDETECT | 39/42 (92.9%) | 32/42 (76.2%) | 32/42 (76.2%) | 18/42 (42.9%) | 29/29 (100.0%) | 29/29 (100.0%) | 22/29 (75.9%) |
| Patient-assessed disease activity | 39/42 (92.9%) | 32/42 (76.2%) | 32/42 (76.2%) | 18/42 (42.9%) | 29/29 (100.0%) | 29/29 (100.0%) | 22/29 (75.9%) |
| Patient-assessed well-being | 39/42 (92.9%) | 32/42 (76.2%) | 32/42 (76.2%) | 18/42 (42.9%) | 29/29 (100.0%) | 29/29 (100.0%) | 22/29 (75.9%) |
| PSQI | 39/42 (92.9%) | 32/42 (76.2%) | 31/42 (73.8%) | 18/42 (42.9%) | 29/29 (100.0%) | 29/29 (100.0%) | 22/29 (75.9%) |
| SF-36 physical | 39/42 (92.9%) | 30/42 (71.4%) | 39/42 (92.9%) | 17/42 (40.5%) | 29/29 (100.0%) | 29/29 (100.0%) | 22/29 (75.9%) |
| SF-36 psychological | 39/42 (92.9%) | 30/42 (71.4%) | 39/42 (92.9%) | 17/42 (40.5%) | 29/29 (100.0%) | 29/29 (100.0%) | 22/29 (75.9%) |
| Back pain (VRS) | 39/42 (92.9%) | 32/42 (76.2%) | 32/42 (76.2%) | 18/42 (42.9%) | 29/29 (100.0%) | 29/29 (100.0%) | 22/29 (75.9%) |
| Overall pain (VRS) | 39/42 (92.9%) | 32/42 (76.2%) | 32/42 (76.2%) | 18/42 (42.9%) | 29/29 (100.0%) | 29/29 (100.0%) | 22/29 (75.9%) |

| model | family | n_estimable | n_raw_p_lt_005 | n_holm_p_lt_005 |
|:---|:---|---:|---:|---:|
| adjusted_core | difference_in_change | 24 | 2 | 0 |
| adjusted_expanded | difference_in_change | 24 | 2 | 0 |
| adjusted_trajectory | difference_in_change | 24 | 1 | 0 |
| baseline_ancova | baseline_adjusted_followup_difference | 24 | 0 | 0 |
| bsa_log1p | difference_in_change | 2 | 0 | 0 |
| complete_visits | difference_in_change | 24 | 1 | 0 |
| unadjusted_comparative | difference_in_change | 24 | 0 | 0 |

Table 2 reports mean (SD) or median \[Q1; Q3\] and observed
denominators, and categorical n (%) among available observations;
missing physical activity is explicitly reported. SMDs are signed,
intervention minus control, and descriptive. Table 3 uses
outcome-specific analytic samples. Table 4 reports the difference in
change from baseline, not a difference of within-group p-values. FU3
results are noncomparative and should be supplementary. The clinical
team must confirm whether all 71 baseline participants are eligible,
BASMI scoring, the registered endpoints, disease and medication codes,
and the intended FU3 assessment battery before manuscript finalization.

### 8.2 Full audit export

Manuscript-facing p-values are formatted as in STEP 4.1. The underlying
audit worksheets retain full-precision numeric p-values for
reproducibility and further calculations.

This version is provisional. No statistical response to reviewers should
claim the reanalysis has been completed until the data audit, model
failures, missing covariates and diagnostics have been reviewed. The
clinical team must confirm participant flow, eligibility (including
axial involvement in participants coded PsA), registered endpoints,
BASMI scoring and source discrepancies, medication and adherence data,
and interpretation/MCID thresholds. No causal inference or superiority
of supervised versus self-directed yoga can be established by this
analysis.

| check                                        | count |
|:---------------------------------------------|------:|
| Conflicting participant-visit-variable cells |     0 |
| Non-numeric input cells                      |     0 |
| Range flags                                  |     0 |
| Model errors                                 |     0 |
| Singular models                              |     1 |
| Rank deficient models                        |    11 |

``` text
R version 4.5.1 (2025-06-13 ucrt)
Platform: x86_64-w64-mingw32/x64
Running under: Windows 11 x64 (build 26200)

Matrix products: default
  LAPACK version 3.12.1

locale:
[1] LC_COLLATE=German_Germany.utf8  LC_CTYPE=German_Germany.utf8    LC_MONETARY=German_Germany.utf8 LC_NUMERIC=C                    LC_TIME=German_Germany.utf8    

time zone: Europe/Berlin
tzcode source: internal

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
 [1] patchwork_1.3.2 writexl_1.5.4   knitr_1.50      emmeans_1.11.1  lmerTest_3.1-3  lme4_1.1-37     Matrix_1.7-3    janitor_2.2.1   readxl_1.4.5    lubridate_1.9.4 forcats_1.0.0   stringr_1.5.1   dplyr_1.1.4     purrr_1.0.4     readr_2.1.5    
[16] tidyr_1.3.1     tibble_3.3.0    ggplot2_4.0.3   tidyverse_2.0.0

loaded via a namespace (and not attached):
 [1] gtable_0.3.6        xfun_0.52           lattice_0.22-7      tzdb_0.5.0          numDeriv_2016.8-1.1 vctrs_0.7.3         tools_4.5.1         Rdpack_2.6.4        generics_0.1.4      sandwich_3.1-1      pkgconfig_2.0.3     RColorBrewer_1.1-3 
[13] S7_0.2.2            lifecycle_1.0.5     compiler_4.5.1      farver_2.1.2        textshaping_1.0.1   codetools_0.2-20    snakecase_0.11.1    htmltools_0.5.8.1   yaml_2.3.10         pillar_1.11.1       nloptr_2.2.1        MASS_7.3-65        
[25] reformulas_0.4.1    boot_1.3-31         multcomp_1.4-28     nlme_3.1-168        tidyselect_1.2.1    digest_0.6.37       mvtnorm_1.3-3       stringi_1.8.7       labeling_0.4.3      splines_4.5.1       fastmap_1.2.0       grid_4.5.1         
[37] cli_3.6.6           magrittr_2.0.5      survival_3.8-3      dichromat_2.0-0.1   TH.data_1.1-3       withr_3.0.2         scales_1.4.0        timechange_0.3.0    estimability_1.5.1  rmarkdown_2.29      cellranger_1.1.0    ragg_1.4.0         
[49] zoo_1.8-14          hms_1.1.4           coda_0.19-4.1       evaluate_1.0.4      rbibutils_2.3       rlang_1.2.0         Rcpp_1.1.1-1.1      xtable_1.8-4        glue_1.8.1          minqa_1.2.8         jsonlite_2.0.0      R6_2.6.1           
[61] systemfonts_1.2.3  
```

### 8.3 Publication-ready supplementary document (S1-S6)

The supplementary document follows the final in-text citation order in
the 14:37 manuscript. It is generated directly from the same fitted
models and aggregate data as STEP 8.1. No model is refitted and no
p-value is recalculated in this export. The full audit workbook is
retained separately. The Word export uses landscape A4, editable tables,
repeating column headers, non-splitting rows, English labels, decimal
points, and table-specific explanatory notes. The document is
regenerated on each render when `export_supplementary_docx` is TRUE.
Review the Word file after rendering, particularly if source data or
model availability change.

| outcome   | model           | warnings                                        |
|:----------|:----------------|:------------------------------------------------|
| bsa_sport | baseline_ancova | boundary (singular) fit: see help(‘isSingular’) |

| Table | Rows | Title |
|:---|---:|:---|
| S1 | 12 | Availability of outcome measurements by study group and visit |
| S2 | 108 | Secondary within-group and cross-sectional comparisons |
| S3 | 122 | Sensitivity analyses of longitudinal outcomes |
| S4 | 33 | Exploratory longitudinal analyses including Follow-up3 in the intervention group |
| S5 | 27 | Baseline characteristics according to follow-up outcome availability |
| S6 | 85 | Residual diagnostics of longitudinal mixed-effects models |

Supplementary Word document exported:
r_hm_sr_yoga_v08_outputs/yoga_supplementary_material_v08.docx

## STEP 9. Manuscript revision: exact replacement instructions

The following English text is intended for integration by the study
authors, not an already revised manuscript. The current-text excerpts
are taken from `ms_without_title_Author_Statement(1).docx` (the supplied
manuscript); typographic dashes and nonbreaking spaces are normalized
for searchability. Proposed replacements are based on the verified v04
outputs. The numerical analysis, models, source data, and participant
inclusion rules in v06 are identical to v04. If the underlying data,
confirmed eligibility, scoring, or model specification changes,
regenerate the tables and recheck all numerical statements in this
section before using them. The protocol-defined endpoint hierarchy is
not changed. The comparative model was selected for methodological
reasons during revision, not according to its p-values. No clinical
manuscript sections are rewritten except for the statistical wording
explicitly identified below.

### 9.1 Abstract and Methods

#### 9.1.1 Abstract, Results

**Current manuscript text (locate and replace):**

> Compared with the CG, the IG showed significantly lower back pain at
> Follow-up1 (3.6 \[2.8-4.4\] vs. 5.1 \[4.2-6\]; p=0.019) and lower
> PainDETECT scores at Follow-up2 (8.1 \[6-10.1\] vs. 11.4 \[9-13.8\];
> p=0.038). Within the IG, pain improved from baseline to Follow-up2
> (11.1 \[9.1-13\] vs. 8.1 \[6-10.1\]; p\<0.001), and patient-reported
> disease activity improved from baseline to Follow-up3 (4.7 \[4-5.4\]
> vs. 3.5 \[2.7-4.4\]; p=0.041), while BASMI scores worsened between
> Follow-up1 and Follow-up2 (1.8 \[1.4-2.2\] vs. 2.2 \[1.9-2.6\];
> p=0.013).

**Replacement text:**

In the adjusted longitudinal analyses, none of the 24 between-group
differences in change from baseline to weeks 12 and 24, or the 12 global
group-by-visit interaction tests, remained statistically significant
after Holm correction. The adjusted between-group difference in change
in back pain at week 12 was -0.46 (95% CI -1.60 to 0.68; Holm-adjusted p
\> 0.999), and in PainDETECT at week 24 it was -0.64 (95% CI -2.91 to
1.64; Holm-adjusted p \> 0.999). BASMI showed a nominal between-group
difference in change at week 24 (-0.51, 95% CI -1.00 to -0.03;
unadjusted p = 0.037; Holm-adjusted p = 0.883).

**Editorial note (not for manuscript):** Abstract Methods currently
reports 68 enrolled participants. The analysis files contain 71
participants with baseline records, but this is not a verified
enrollment count. Confirm enrollment and eligibility before changing the
abstract sample size. The authors must also revise the abstract
Conclusion to avoid efficacy, equivalence, or supervision-specific
claims; see STEP 9.5.

#### 9.1.2 Section 2.6, Statistical Analysis (replace entire paragraph)

**Current manuscript text (locate and replace):**

> Linear mixed-effects models (lme4::lmer) assessed longitudinal
> changes, with visit, group, and their interaction as fixed effects and
> a random intercept for participant ID. Estimated marginal means (95%
> CI) were computed with emmeans, with pairwise comparisons for
> between-group and within-group changes. Additional mixed models
> examined associations with selected predictors. Estimates and p-values
> were obtained with broom.mixed; p \< 0.05 was considered significant.
> Analyses were conducted in R 4.4.1. Prior to the study, no sample size
> calculation or statistical power analysis was conducted.

**Replacement text:**

Baseline characteristics were summarized using means and standard
deviations (SD) or medians and interquartile ranges (IQR), as
appropriate, with mean (SD) used for approximately symmetric variables
and median (IQR) for skewed variables, and categorical variables using
counts and percentages among participants with available data.
Variable-specific denominators and missing values were reported.
Baseline imbalances were quantified using standardized mean differences
(SMDs; intervention minus control). Exploratory baseline comparisons
used Welch’s t-test for continuous variables and Fisher’s exact test for
categorical variables; these tests were not used to select adjustment
covariates.

For each of the 12 outcomes, longitudinal comparisons between groups
were restricted to baseline, 12 weeks and 24 weeks. Linear mixed-effects
models were fitted by restricted maximum likelihood, with a
participant-specific random intercept and fixed effects for group,
categorical visit, their interaction, baseline age, sex and BMI, and
interactions between each baseline covariate and visit. Baseline group
means were not constrained to be equal. Estimated marginal means (EMMs)
were calculated at the mean continuous covariate values of the
outcome-specific model reference grid, with equal weighting over sex
levels. The principal comparative estimates were between-group
differences in change from baseline to weeks 12 and 24 (intervention
minus control). A joint two-degree-of-freedom test assessed the
group-by-visit interaction. Degrees of freedom were approximated using
the Satterthwaite method.

Effect estimates are presented with pointwise 95% confidence intervals
(CIs), unadjusted p-values and Holm-adjusted p-values. Holm correction
was applied separately within each model specification to the 24
between-group differences in change and to the 12 global interaction
tests. Secondary cross-sectional contrasts (36 tests) and within-group
contrasts (36 tests per group) were adjusted in separate families. FU3
data were analyzed separately using intervention-only mixed models with
visit as a fixed effect and a participant random intercept; multiplicity
was controlled across the planned 72 within-intervention contrasts,
including contrasts not involving FU3. Non-estimable comparisons were
not interpreted. Analyses are exploratory; multiplicity control was
introduced for this revision, not prospectively prespecified.

Available outcome observations were analyzed without imputation; models
including baseline covariates required complete values for those
covariates. Likelihood-based mixed-model inference assumes that missing
outcomes are missing at random conditional on the observed data and
model assumptions. Outcome availability was summarized by group and
visit; absent control FU3 assessments and unperformed BASMI assessments
at FU3 were treated as structurally unavailable, not as participant
dropout. Baseline characteristics of participants with and without
observed core outcomes at week 24 and, in the intervention group, at FU3
were compared descriptively using SMDs. Sensitivity analyses included
unadjusted models, additive age-, sex- and BMI-adjusted models,
additional additive adjustment for baseline BASFI, PSQI and overall pain
where these were not the modeled outcome, post-baseline models adjusted
for the corresponding baseline outcome and core covariates, and additive
adjusted models restricted to participants with all three comparative
outcome measurements.

Conditional residual distributions and variance patterns were assessed
using residual-versus-fitted and normal Q-Q plots, supplemented by
numerical diagnostics, checks for singular fits and rank deficiency.
BSA-Sport showed pronounced residual skewness and heteroscedasticity on
the original scale; a log(1 + score) model with additive baseline
covariate adjustment was fitted as a sensitivity analysis. Its two
change contrasts were adjusted as a separate family. No a priori sample
size calculation was conducted, and no retrospective power calculation
was performed. All tests were two-sided; Holm-adjusted p-values below
0.05 were considered statistically significant within their respective
families. Pointwise CIs do not provide simultaneous coverage. Analyses
were conducted in R 4.5.1 using lme4, lmerTest and emmeans.

**Editorial note (not for manuscript):** The proposed text describes the
revised v04/v06 analysis, including the actual multiplicity families and
sensitivity models. The older predictor-association models are not part
of this revised analysis. Do not retain their results without separately
documenting and verifying their methods and multiplicity. Confirm the
timing of FU3 against the protocol; use FU3 consistently in the
meantime.

### 9.2 Results: replacement paragraphs

All numerical text below is provisional until the clinical team confirms
the analysis population and BASMI source records. Pointwise 95% CIs and
Holm-adjusted p-values are distinguished throughout.

#### 9.2.1 Section 3, Results (opening paragraph)

**Current manuscript text (locate and replace):**

> Data from 67 patients were included in this study. Baseline
> characteristics are summarized in Table 2. The CONSORT flow diagram is
> presented in Figure 1. There were 76.3% female patients with a mean
> age of 43.08 ± 10.76 years in the intervention group and 72.4% female
> with a mean age of 48.24 ± 11.12 years in the control group. Physical
> activity levels were not different between the groups at baseline
> (BSA-Sport Intervention: 192.8 \[96.9-288.6\] vs. BSA-Sport Control:
> 194.4 \[72-316.8\]; p = 0.983). Table 3 shows BASMI outcomes and
> patient reported outcomes, including within-group and between-group
> comparisons, along with their respective p-values.

**Replacement text:**

The available analysis dataset contained baseline records for 71
participants (42 in the intervention group \[IG\] and 29 in the control
group \[CG\]). Baseline characteristics are summarized in Table 2, with
variable-specific denominators. The IG included 32 women (76.2%) and had
a mean age of 42.05 years (SD 10.76; n = 41), while the CG included 21
women (72.4%) and had a mean age of 48.24 years (SD 11.12; n = 29).
Baseline differences were evident in age, BMI, overall pain, BASFI and
PSQI (absolute SMDs approximately 0.56 to 0.65). The number of available
observations varied by outcome and visit (Supplementary Table S1).
Adjusted longitudinal estimated marginal means and differences in change
are reported in Tables 3 and 4. None of the 24 comparative change
contrasts or 12 global group-by-visit interaction tests remained
statistically significant after Holm correction.

**Editorial note (not for manuscript):** Do not describe the 71 baseline
records as the verified enrolled or intention-to-treat population. The
authors must reconcile Figure 1 and the original 67/68/69 counts. The
proposed sample-size wording is conditional on eligibility confirmation.
Supplementary table numbering in this section is proposed, not final.

#### 9.2.2 Section 3.1, Pain

**Current manuscript text (locate and replace):**

> General pain (by VRS) differed significantly between groups at
> baseline being higher in the control group (intervention: 3.7
> \[3-4.4\] vs. control: 5 \[4.2-5.8\]; p = 0.02), and decreased in both
> groups over the course of the study. Back pain, (by VRS) was similar
> in both groups at baseline (intervention: 4.2 \[3.4-5\] vs. control:
> 5.2 \[4.3-6.1\]; p = 0.108), and improved to Follow-up1 in the
> intervention group while remaining consisten in the control group
> (intervention: 3.6 \[2.8-4.4\] vs. control: 5.1 \[4.2-6\], p=0.019).
> Similar results were observed with PainDETECT scores; no group
> differences at baseline (intervention: 11.1 \[9.1-13\] vs. control:
> 13.1 \[10.8-15.4\]; p = 0.178) and Follow-up1 (intervention: 9.2
> \[7.2-11.2\] vs. control: 11.5 \[9.2-13.8\]; p = 0.143) while scores
> improved for the intervention group to Follow-up2 resulting in
> significant lower scores (intervention: 8.1 \[6-10.1\] vs. control:
> 11.4 \[9-13.8\]; p = 0.038). Additionally in the intervention group
> PainDETECT scores decreased significantly from Baseline to Follow-up1
> (1.87 \[0.15 - 3.59\]; p = 0.027) and from Follow-up1 to Follow-up2
> (3.01 \[1.27 - 4.74\]; p \< 0.001). EMMs for patient perceived general
> pain, back pain and PainDETECT scores over the course of the study are
> visualized in Figure 2.

**Replacement text:**

After adjustment for baseline age, sex and BMI, including their
interactions with visit, no between-group difference in change in
overall pain, back pain or PainDETECT remained statistically significant
after Holm correction. For overall pain, the adjusted between-group
difference in change at FU2 was 0.31 (95% CI -0.69 to 1.31;
Holm-adjusted p \> 0.999). For back pain at FU1, the corresponding
estimate was -0.46 (95% CI -1.60 to 0.68; Holm-adjusted p \> 0.999), and
for PainDETECT at FU2 it was -0.64 (95% CI -2.91 to 1.64; Holm-adjusted
p \> 0.999). In secondary within-group analysis, the IG PainDETECT score
decreased from baseline to FU2 by 2.38 points (change -2.38, 95% CI
-3.95 to -0.81; unadjusted p = 0.003; Holm-adjusted p = 0.114). This
change did not remain statistically significant after multiplicity
correction. Figure 2 displays the observed individual scores and
adjusted estimated marginal means for the three pain outcomes.

**Editorial note (not for manuscript):** The original 3.01-point
decrease with Tukey p \< 0.001 referred to baseline to FU2, not FU1 to
FU2 (legacy Tukey p = 0.339). The revised paragraph uses new estimates
rather than mixing legacy and revised models.

#### 9.2.3 Section 3.2, Spinal mobility

**Current manuscript text (locate and replace):**

> While BASMI scores did not differ significantly between the two groups
> at any time point, there was a trend toward improvement in the
> intervention group from Baseline to Follow-up1. Within-group
> improvement in BASMI score were observed in the intervention group
> from Follow-up1 to Follow-up2 (mean change: -0.45, 95% CI: -0.83 to
> -0.08; p = 0.013) and in the control group from Baseline to Follow-up2
> (mean change: -0.73, 95% CI: -1.16 to -0.30; p \< 0.001) and from
> Follow-up1 to Follow-up2 (mean change: -0.47, 95% CI: -0.90 to -0.03;
> p = 0.031). Moreover, a positive association was observed between
> patients’ BMI and BASMI scores (p = 0.023), indicating that a higher
> BMI was associated with wores flexibility.

**Replacement text:**

The adjusted between-group differences in BASMI change were -0.37 (95%
CI -0.82 to 0.08; Holm-adjusted p \> 0.999) at FU1 and -0.51 (95% CI
-1.00 to -0.03; unadjusted p = 0.037; Holm-adjusted p = 0.883) at FU2.
The global group-by-visit interaction was not statistically significant
after Holm correction (unadjusted p = 0.086; Holm-adjusted p \> 0.999).
In secondary within-group analyses, BASMI increased from FU1 to FU2 in
the IG (change 0.35, 95% CI 0.004 to 0.69; unadjusted p = 0.047;
Holm-adjusted p \> 0.999) and from baseline to FU2 in the CG (change
0.70, 95% CI 0.34 to 1.07; Holm-adjusted p = 0.009). Higher BASMI scores
indicate poorer spinal mobility. These within-group changes do not
demonstrate a statistically significant difference in change between
groups.

**Editorial note (not for manuscript):** Recorded BASMI totals were
retained. Ten recorded values disagree with the candidate
component-derived scores; clinical source verification is required. The
legacy BMI-BASMI association was not re-estimated and is omitted from
this replacement.

#### 9.2.4 Section 3.3, Physical function (BASFI and BSA-Sport; replace both paragraphs)

**Current manuscript text (locate and replace):**

> BASFI scores differed significantly between the groups with higher
> scores in the control group at all measured time points (Baseline:
> intervention: 2.3 \[1.6-3\] vs. control: 3.7 \[2.9-4.5\]; p = 0.015;
> Follow-up1: intervention: 2 \[1.3-2.8\] vs. control: 3.3 \[2.5-4.1\];
> p = 0.025; Follow-up2: intervention: 2 \[1.3-2.8\] vs. control: 3.6
> \[2.7-4.4\]; p = 0.009). The within group comparison did not show
> significant changes over the cours of the study in either group. In
> addition, higher patients´ BMI was associated with higher/worse BASFI
> scores (β = 0.065, 95% CI 0.007-0.123, p = 0.029) and high BASFI
> scores were associated with higher general pain (β = 0. 295, 95% CI
> 0.080-0.509, p = 0.007). Moreover, lower BASFI scores were associated
> with better/higher SF-36 physical component scores (β = -1.346, 95% CI
> -2.034 to -0.657, p \< 0.001).
>
> While BSA-Sport scores did not show a significant between-group
> difference over the course of the study, there was a trend toward
> increasing hours of sport activities in the intervention group and a
> decline in the control group (Baseline: intervention: 192.8
> \[96.9-288.6\] vs. control: 194.4 \[72-316.8\]; p = 0.983; Follow-up1:
> intervention: 258.3 \[162.3-354.3\] vs. control: 192.3 \[78.8-305.9\];
> p = 0.381; Follow-up2: intervention: 283.9 \[182.8-385\] vs. control:
> 162.5 \[5.4-319.5\]; p = 0.2). No significant influence on
> questionnaires or clinical assesments was observed when separating
> into no physical activity vs. physical activity subgroups.

**Replacement text:**

For BASFI, the adjusted between-group differences in change at FU1 and
FU2 were 0.10 (95% CI -0.59 to 0.79) and 0.17 (95% CI -0.58 to 0.91),
respectively (both Holm-adjusted p \> 0.999). For BSA-Sport, the
corresponding differences were 101.99 (95% CI -97.57 to 301.54) and
78.91 (95% CI -143.54 to 301.37), respectively (both Holm-adjusted p \>
0.999). The original-scale BSA-Sport estimates were imprecise and the
residuals showed marked skewness and heteroscedasticity. A log(1 +
score) sensitivity analysis improved residual diagnostics and likewise
yielded no statistically significant adjusted between-group change
contrasts (both Holm-adjusted p = 0.445).

**Editorial note (not for manuscript):** The original BMI-BASFI,
BASFI-pain, BASFI-SF-36 and physical-activity subgroup associations were
not part of the revised model set. They are intentionally omitted here;
if retained, they require a separate verified description of methods,
estimates and multiplicity. Do not infer clinical improvement from the
numerical BSA-Sport direction.

#### 9.2.5 Section 3.4, Quality of life

**Current manuscript text (locate and replace):**

> Patient perceived well-being (by VRS), SF-36-physical- and
> -psychological component scores did not differ significantly either
> between groups at any point or within groups over the course of the
> study. PSQI scores differed significantly between the groups at
> baseline with higher scores indicating a worse sleep quality in the
> control group (intervention: 7.6 \[6.4-8.9) vs. control: 10
> \[8.6-11.5\]; p = 0.014). Scores improved in both groups by
> Follow-up1, yet the difference between the groups remained significant
> (intervention: 6.8 \[5.5-8.1\] vs. control: 9 \[7.5-10.4\]; p =
> 0.028). By Follow-up2, the intervention group showed further
> improvement, while the control groups´s scores slightly worsened,
> resulting in a greater between-group difference (intervention: 6.7
> \[6.2-9.1\] vs. control: 9.5 \[8-11\]; p = 0.007). At Follow-up3,
> scores in the intervention group worsened to 7.7 \[6.2-9.1\]. Although
> this change was not statistically significant, it remains noteworthy.
> Additionally, higher PSQI scores were associated with worse BASFI
> scores (p = 0.003).

**Replacement text:**

The adjusted longitudinal analyses did not identify statistically
significant between-group differences in change in patient-assessed
well-being, SF-36 physical or psychological component scores, or PSQI
after Holm correction. At FU2, the between-group differences in change
were 0.34 (95% CI -3.32 to 4.00) for the SF-36 physical component, 4.03
(95% CI -0.66 to 8.72) for the psychological component, and -0.36 (95%
CI -1.91 to 1.18) for PSQI (all Holm-adjusted p \> 0.999). Baseline PSQI
differed descriptively between groups (IG mean 7.62, SD 3.57; CG mean
10.03, SD 3.82; SMD -0.654), but baseline differences do not demonstrate
differential improvement.

**Editorial note (not for manuscript):** Keep the section heading. The
legacy PSQI-BASFI association was not re-estimated in the current
revision and is omitted.

#### 9.2.6 Section 3.5, Disease activity

**Current manuscript text (locate and replace):**

> Between-group comparison did not reveal any group differences in
> patient perceived disease activity (by VRS) at any point during the
> study. However, withing-group analysis showed significant improvements
> in the intervention group from baseline to Follow-up1 (1.26 \[0.35 -
> 2.16\]; p = 0.003), Follow-up2 (1.04 \[0.13 - 1.96\]; p = 0.019) and
> Follow-up3 (1.15 \[0.03 - 2.27\]; p = 0.041). BASDAI scores differed
> significantly between the two groups at Follow-up2 with lower scores
> in the Intervention group (Intervention: 3.3 \[2.6-4\] vs. control:
> 4.4 \[3.6-5.2\]; p = 0.048).

**Replacement text:**

For patient-assessed disease activity, the adjusted between-group
differences in change at FU1 and FU2 were -0.36 (95% CI -1.38 to 0.66)
and -0.06 (95% CI -1.16 to 1.03), respectively (both Holm-adjusted p \>
0.999). For BASDAI, the corresponding estimates were -0.27 (95% CI -1.04
to 0.50) and 0.00 (95% CI -0.82 to 0.82), respectively (both
Holm-adjusted p \> 0.999). In the separate intervention-only analysis,
patient-assessed disease activity decreased from baseline to FU3 (change
-1.15, 95% CI -2.11 to -0.20; unadjusted p = 0.019; Holm-adjusted p \>
0.999). No comparative inference can be made at FU3 because the control
group was not assessed at this visit.

#### 9.2.7 Insert after Section 3.5, before Section 3.6

**New paragraph (missing outcome data and sensitivity analyses):**

At FU1, FU2 and FU3, at least one of the recorded outcomes was available
for 35/42, 40/42 and 18/42 IG participants, respectively; the
corresponding numbers in the CG were 29/29 at FU1 and 22/29 at FU2.
Excluding SF-36 and BSA-Sport from the outcome-availability definition,
33/42 IG and 22/29 CG participants had at least one core-panel outcome
at FU2. These counts describe the availability of outcome measurements
rather than documented attendance. Outcome-specific denominators are
reported in Supplementary Table S1. Baseline characteristics were
compared according to the availability of core-panel outcomes at FU2
and, in the IG, at FU3 (Supplementary Table S5). Unadjusted,
additive-adjusted, expanded additive-adjusted, baseline-outcome-adjusted
and complete-visit sensitivity analyses did not identify statistically
significant comparative contrasts after Holm correction (Supplementary
Table S3). The possibility of informative missingness remains.

**Editorial note:** Missingness reasons are not available in the
analysis files. The clinical team must supply them. Complete-visit
results are a sensitivity check, not a demonstration that the
missing-at-random assumption is satisfied. One BSA-Sport
baseline-adjusted model had a singular random-intercept fit; report this
limitation in Supplementary Table S3 or its notes rather than treating
all sensitivity fits as equally reliable.

### 9.3 Tables and supplementary material: direct replacement instructions

The following tables are generated in STEP 8.1 and written to
`yoga_revision_tables_v08.xlsx`. Do not manually copy legacy p-values
into these tables. The final manuscript uses Tables 2, 3 and 4 and
Supplementary Tables S1-S6 in citation order; STEP 8.3 exports the
supplementary document.

| Current manuscript item | Replace with | Source in v08 Excel / QMD |
|----|----|----|
| Table 2 (67 participants and physical activity counts only) | Revised baseline table with variable-specific n, mean (SD) or median \[Q1; Q3\], n (%) for categorical observations, and SMD where calculated. | `manuscript_table2`; STEP 8.1 |
| Table 3 (legacy EMMs and within-/between-group p-values) | Table 3: trajectory-adjusted EMMs with pointwise 95% CIs and observed n per cell. Table 4: both differences in change, raw/Holm p-values, and global group-by-visit tests. | `manuscript_table3_emm`, `manuscript_table3_change`; STEP 8.1 |
| Table 3 secondary cross-sectional and within-group comparisons | Supplementary Table S2: retain effect estimates and both p-values. | `manuscript_secondary` |
| Table 3 FU3 column and FU3 comparisons | Supplementary Table S4: separate intervention-only FU3 supplement. Do not combine these estimates with the comparative adjusted model. | `manuscript_fu3` (FU3 contrasts); `emmeans` filtered to `model = ig_fu3_only` (EMMs) |
| Outcome-specific sample sizes (new) | Supplementary Table S1: outcome availability by group and visit. | `manuscript_availability` |
| Completer/noncompleter baseline comparison (new) | Supplementary Table S5: baseline characteristics by availability of core-panel outcomes. | `attrition`; STEP 5 |
| Sensitivity results (new) | Supplementary Table S3: model-specific effect estimates and adjusted p-values, including model denominators and diagnostic qualifications. | `manuscript_sensitivity`; STEPs 5, 6, 8.1 |

**Table 2 replacement caption:** Baseline characteristics of
participants by group. Values are mean (SD), median \[Q1; Q3\], or n (%)
as appropriate, with variable-specific available denominators.
Percentages use available observations; missing physical activity
responses are reported separately. Standardized mean differences are
signed (intervention minus control).

**Table 3 replacement caption:** Adjusted estimated marginal means and
pointwise 95% confidence intervals for clinical and patient-reported
outcomes at baseline, FU1 and FU2, with the number of observed outcomes
contributing to the corresponding trajectory-adjusted model at each
visit.

**Table 4 replacement caption:** Adjusted between-group differences in
change from baseline at FU1 and FU2 (intervention minus control) and
global group-by-visit interaction tests. Confidence intervals are
pointwise; p-values are shown before and after Holm adjustment,
separately for 24 change contrasts and 12 global interaction tests.

**Physical activity cells in Table 2 (explicit replacement):**

| Baseline physical activity | Intervention (38 available) | Control (29 available) |
|----|---:|---:|
| No | 9 (23.7%) | 4 (13.8%) |
| Low | 7 (18.4%) | 7 (24.1%) |
| Moderate | 11 (28.9%) | 12 (41.4%) |
| High | 11 (28.9%) | 6 (20.7%) |
| Missing, of baseline participants | 4/42 | 0/29 |

**Editorial note:** Verify the disease-duration units, disease coding
and medication coding before including them in the final baseline table.
Radiographic status, HLA-B27, structural disease measures and other
requested clinical descriptors cannot be supplied from this statistical
output.

### 9.4 Figure 2

#### 9.4.1 Replace the current Figure 2 caption

**Current manuscript text (locate and replace):**

> Fig. 2 - Estimated marginal means (EMMs) with 95% confidence intervals
> for verbal rating scale (VRS) pain scores (general and back pain) and
> PainDETECT scores over time. Values (y-axis) are shown for the control
> (red) and intervention (blue) groups at baseline, Follow-up1,
> Follow-up2, and Follow-up3 (y-axis). EMMs are derived from linear
> mixed-effects models adjusted for repeated measures within
> participants.

**Replacement text:**

Fig. 2. Observed individual scores and adjusted estimated marginal means
(EMMs) with pointwise 95% confidence intervals for overall pain (A),
back pain (B), and PainDETECT (C) at baseline, Follow-up1, and
Follow-up2. Small dots represent individual observed measurements from
the corresponding model-specific analysis samples. Larger points
connected by lines represent EMMs, and error bars indicate 95%
confidence intervals. EMMs were derived from linear mixed-effects models
adjusted for baseline age, sex, BMI, and their interactions with visit,
with a participant-specific random intercept. Follow-up3 is not
displayed because no corresponding control group data were available.

**Editorial note (not for manuscript):** Replace the original figure
with `figure2_combined_ABC.png` or `figure2_combined_ABC.pdf` from the
v08 output folder. The three panels are assembled in STEP 7 with a
common group legend and no embedded caption.

### 9.5 Statistical wording flags for the Abstract, Discussion and Conclusion (authors to integrate)

These are statistical boundaries, not a rewrite of the clinical
Discussion or Conclusion. The manuscript authors remain responsible for
clinical context, literature, intervention descriptions, safety and
interpretation. Where an existing sentence makes a statistical or causal
claim that is not supported by the revision, the suggested replacement
below may be used.

#### 9.5.1 Abstract, Conclusion

**Current manuscript text (locate and replace):**

> Additional online yoga combined with movement coaching resulted in
> small but significant improvements in pain and disease activity. The
> decline in mobility after supervised training suggest that controlled
> interventions may achieve better results than self-guided
> interventions.

**Replacement text:**

The exploratory adjusted analyses did not demonstrate statistically
significant between-group differences in change after multiplicity
correction. The nonrandomized design, incomplete follow-up and absence
of a parallel comparison of supervised and self-directed yoga limit
interpretation.

**Editorial note (not for manuscript):** Statistical-only replacement;
the authors may add an appropriately qualified clinical interpretation
without claiming efficacy, equivalence or safety.

#### 9.5.2 Discussion, opening statistical interpretation

**Current manuscript text (locate and replace):**

> It is important to mention while several findings were statistically
> significant, the magnitude of both the within-group changes and the
> between-group differences remained small. Furthermore, different types
> of interventions were introduced at various time points during the
> study period. Consequently, observed changes in outcomes should be
> interpreted in light of the potential additional effects attributable
> to these interventions.

**Replacement text:**

The revised comparative analyses did not identify statistically
significant differences in change after adjustment for multiplicity. The
estimates and their confidence intervals reflect substantial uncertainty
and should not be interpreted as evidence of equivalence or absence of
clinically relevant effects. Because allocation was preference-based and
the intervention comprised several components, the adjusted comparisons
remain susceptible to residual confounding and do not isolate the
effects of individual intervention components.

#### 9.5.3 Other passages requiring author review

| Location / existing claim to locate | Required statistical interpretation |
|----|----|
| Discussion 4.1 Pain: claims of significantly reduced neuropathic pain or superior analgesia | PainDETECT captures neuropathic pain features; the revised comparative change contrast was not significant after Holm correction. Distinguish screening scores from a diagnosis. |
| Discussion 4.2 Spinal mobility: improvement attributed to supervision | Higher BASMI indicates poorer mobility; the difference-in-change at FU2 was not significant after Holm correction. The sequential phases cannot establish supervision-specific benefit. |
| Discussion 4.3 to 4.6: physical function, quality of life, disease activity and activity trends used to infer efficacy | Describe estimates and uncertainty, not efficacy based on nonsignificant numerical differences. |
| Conclusion: “does lead to an improvement in spinal mobility and pain” and “benefits can only be sustained” | The adjusted data do not establish comparative superiority or the effect of supervision. |
| Conclusion: “those opting for yoga did not experience any disadvantage compared with standard care” | A nonsignificant superiority test is not a noninferiority or equivalence test. |

## STEP 10. Statistical response to reviewers (draft, three-column format)

The first column summarizes the actual reviewer requests from
`CTIM-D-26-01605-reviews(1).pdf` (Reviewer 2 and Reviewer 4), rather
than reproducing the full review. The second column is proposed English
response wording. The third column identifies the proposed manuscript
locations and the corresponding QMD steps. This is a working response
table: the manuscript has not been edited, and the proposed text and
table locations must be verified before sending the response to the
journal. Only statistical contributions are included; do not present
this as a complete reply to the full review.

| Reviewer suggestion (summary) | Draft statistical response | Proposed manuscript location / QMD reference |
|----|----|----|
| R2.1: Reconcile sample sizes, allocation and follow-up denominators. | The data audit identified 71 unique participants with baseline records (42 intervention, 29 control). Baseline BASMI, BASDAI and BMI were available for 69, 68 and 67 participants, respectively. Outcome-specific denominators and missing observations are now tabulated in the statistical output. Recruitment and allocation counts and eligibility must be reconciled against the source records before a definitive flow diagram can be provided. | STEP 1, STEP 8.1, STEP 9.2.1; Results, Table 2, Supplementary Table S1; Figure 1 (clinical team confirmation). |
| R2.2: Account for preference-based allocation and baseline imbalances; avoid causal conclusions. | We fitted revised longitudinal models including group, visit, their interaction, baseline age, sex and BMI, and covariate-by-visit interactions. Additional additive adjustment for baseline BASFI, PSQI and overall pain, where applicable, and baseline-outcome-adjusted models were examined as sensitivity analyses. Adjustment does not eliminate residual or unmeasured confounding. Comparative estimates are interpreted as associations. The post-baseline ANCOVA sensitivity addresses baseline outcome differences using a distinct estimand; additional additive covariates do not directly model covariate-specific changes over time. | STEP 2, STEP 4.4, STEP 9.1.2; Statistical Analysis, Table 2, Tables 3 and 4 and Supplementary Table S3. |
| R2.8: Address absence of sample size calculation; emphasize precision and effect sizes. | No retrospective power calculation was performed. The revised output emphasizes estimated differences in change with pointwise 95% confidence intervals and adjusted p-values. The modest sample size, incomplete follow-up and resulting uncertainty limit inference. | STEP 9.1.2 and STEP 9.2; Statistical Analysis, Results and Tables 3 and 4; clinical limitations to be integrated by authors. |
| R2.9: Describe and address multiplicity. | Holm correction was applied to the 24 comparative change contrasts and separately to 12 global interaction tests per model. Cross-sectional and within-group contrasts were adjusted in separate families; the intervention-only analysis used a planned family of 72 contrasts. The correction was introduced during revision and was not prospectively specified. None of the 24 principal comparative contrasts remained significant. | STEP 4.3, STEP 8.1 and STEP 9.1.2; Statistical Analysis, Table 4 and secondary/FU3 supplements. |
| R2.10: Prioritize adjusted change estimates and group-by-time interactions. | The proposed main comparative results use trajectory-adjusted differences in change and joint group-by-visit interaction tests rather than isolated cross-sectional contrasts. No global interaction or difference in change remained significant after Holm adjustment. FU3 is analyzed separately because no control FU3 data are available. | STEP 4.4, STEP 8.1 and STEP 9.2; Statistical Analysis, Table 4, Results and FU3 supplement. |
| R2.11: Evaluate assumptions and justify models, particularly BSA-Sport. | Conditional residuals were examined visually and numerically. No main adjusted model was singular or rank deficient. BSA-Sport showed substantial skewness and heteroscedasticity; a log(1 + score) additive-adjusted sensitivity model improved diagnostics and yielded no significant corrected change contrasts. Some tail departures, particularly for BASFI, remain; Gaussian models are treated as working approximations. The original-scale BSA-Sport estimates require caution. The BSA-Sport baseline-adjusted ANCOVA sensitivity had a singular fit and should be interpreted with particular caution. | STEP 6, STEP 9.1.2 and STEP 9.2.4; Statistical Analysis, diagnostic plots and Supplementary Table S3. |
| R2.12: Correct inconsistent PainDETECT comparisons. | Reproduction of the submitted analysis confirmed that the approximately 3-point reduction was from baseline to FU2, not FU1 to FU2 (legacy Tukey p \< 0.001 versus p = 0.339, respectively). In the revised trajectory-adjusted model, the IG baseline-to-FU2 change was -2.38 (95% CI -3.95 to -0.81; Holm p = 0.114). The original text should be replaced using the revised estimates. | STEP 4.6, STEP 9.1.1, STEP 9.2.2; Abstract Results, Section 3.1, Tables 3 and 4 and secondary supplement. |
| R2.13: Correct BASMI scoring direction. | Higher BASMI indicates poorer mobility. In the revised analysis, IG BASMI increased from FU1 to FU2 (change 0.35, 95% CI 0.004 to 0.69; Holm p \> 0.999), whereas CG BASMI increased from baseline to FU2 (0.70, 95% CI 0.34 to 1.07; Holm p = 0.009). These within-group changes do not demonstrate comparative superiority. Ten discrepancies between recorded totals and candidate component-derived scores require source verification. | STEP 1.5, STEP 4.6, STEP 9.2.3; Section 3.2, Tables 3 and 4; source verification pending. |
| R2.17: Report attrition, missingness assumptions and sensitivity analyses. | Outcome-specific availability is reported. Core outcome observations at FU2 were available in 33/42 IG and 22/29 CG participants; at FU3, in 18/42 IG participants. These are observation counts, not confirmed attendance. Baseline characteristics were compared by outcome availability, and complete-visit sensitivity models did not identify significant adjusted comparative contrasts. Missing-at-random assumptions are stated; informative missingness cannot be excluded. Reasons for missingness require clinical records. Missing outcome values were not imputed; adjusted analyses require observed baseline covariates. | STEP 5, STEP 9.1.2, STEP 9.2.7; Statistical Analysis, Supplementary Tables S1, S3 and S5, limitations. |
| R2.19 (statistical contribution only): Expand baseline characteristics. | Baseline age, BMI, disease duration, CRP, outcome scores and physical activity are summarized with available denominators and SMDs where applicable. Disease and medication coding and additional clinical variables require confirmation. No unavailable clinical data were imputed or inferred. | STEP 2, STEP 8.1, STEP 9.3; Table 2; additional clinical descriptors to be supplied by study authors. |
| R2.22 (statistical contribution only): Distinguish effect estimates from clinical significance. | Original-unit effect estimates and pointwise 95% confidence intervals accompany the revised p-values. Nominal statistical significance is not interpreted as clinical importance. Established outcome-specific clinical thresholds and their applicability should be evaluated by the clinical authors. No post hoc clinical threshold was chosen from these data. | STEP 4.4, STEP 8.1, STEP 9.2; Tables 3 and 4, Results; clinical threshold interpretation by authors. |
| R4: Present physical activity as absolute and relative frequencies. | In the revised statistical table, physical activity is expressed as n (%) among available baseline responses, with four missing IG values explicitly reported. IG: no 9/38 (23.7%), low 7/38 (18.4%), moderate 11/38 (28.9%), high 11/38 (28.9%). CG: no 4/29 (13.8%), low 7/29 (24.1%), moderate 12/29 (41.4%), high 6/29 (20.7%). | STEP 8.1 and STEP 9.3; Table 2. |
| R4: Specify comparison methods and distribution checks. | The revised statistical methods specify descriptive summaries, exploratory Welch and Fisher tests, mixed model formulas, Satterthwaite degrees of freedom, Holm adjustment and conditional residual diagnostics. The BSA-Sport transformation sensitivity is reported. | STEP 2, STEP 6, STEP 9.1.2; Statistical Analysis and diagnostic supplement. |
| R4: Supplement Figure 2 EMMs with individual data points. | Three revised panels show observed individual scores alongside trajectory-adjusted EMMs and pointwise 95% confidence intervals, using the corresponding analytic sample. Comparative panels are restricted to baseline, FU1 and FU2. | STEP 7 and STEP 9.4; Figure 2 and caption. |

## STEP 11. Handover: items requiring clinical or source-data confirmation

| Open issue | Statistical output / decision | Required action before submission |
|----|----|----|
| Recruitment and eligibility (R2.1) | 71 baseline participants recorded (42 IG, 29 CG); outcome-specific observed n vary. | Reconcile source recruitment and flow diagram; confirm who is eligible. Do not equate baseline record count with enrollment or ITT. |
| PsA coding (R2.1, R2.19) | 15 participants coded PsA (10 IG, 5 CG); no automatic exclusion. | Confirm axial involvement and eligibility. |
| Primary outcome and assessment time (R2.7) | All revised tests treated as exploratory pending protocol confirmation. | Verify registered protocol, prespecified endpoint(s) and time point; revise the analytical hierarchy if warranted. |
| BASMI scoring (R2.13) | Ten participant-visit discrepancies between recorded total and candidate component mean, absolute differences 0.2-0.8. No scores overwritten. | Verify scoring version, source dates and discrepant records; use local review export only within authorized environment. |
| Medication, radiographic status and other clinical descriptors (R2.18-19, R4) | Medication codes 0, 1, 3 and missing values tabulated; no new clinical variables manufactured. | Confirm categories, concomitant exposure, structural measures and availability of other descriptors. |
| Reasons for missingness (R2.17) | Outcome availability and sensitivity analyses provided. | Confirm attendance, withdrawals and reasons for absent measurements. |
| MCID (R2.22) | Original-unit estimates and pointwise CIs available. | Identify defensible clinical thresholds and contextualize estimates; no unverified threshold assumed. |
| Legacy predictor/subgroup associations | Not re-estimated by the revised comparative model set. | Omit from the revised Results as proposed above, or independently verify and document if retained. |
| Clinical interpretation, safety, intervention details and adherence | Not established by these statistical models. | Study authors to revise non-statistical portions of the manuscript and responses. |

No new analyses were introduced in v06. Compared with v05, only p-value
presentation and version-specific output filenames were changed. The
appended manuscript and reviewer text uses v04 reference values and is
not dynamically recalculated when the data change. If any clinical
confirmation changes the dataset, revise the relevant text and tables
after rerendering. No separate Word document is generated.

**V07 update:** Figure 2 is exported as a combined A-C panel with a
single shared group legend and no embedded caption. Statistical models,
data processing, and numerical results remain unchanged from v06.
