# Data dictionary

Type `ref:x` embeds the schema with key `x`; `[]` marks a repeatable field. "Output" fields are written by the calculation block and are hidden in the entry form.

## RECH Fuel Consumption Line

Key `fuel_line` · Sub-schema

One fuel of a baseline or activity scenario: consumption (ICS 15 / ICS 21), net calorific value (ICS 12 / ICS 13), emission factors (ICS 8 to ICS 11) and the efficiency of the device it is used in.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `fuel_name` | string | yes |  | Fuel name (must match the name used in the Tool 07 field tests, if applied) |
| `fuel_type` | enum:FUEL_TYPE | yes |  | Fuel type |
| `parameter_source` | enum:PARAMETER_SOURCE | yes |  | Source of NCV and emission factors |
| `charcoal_ef_basis` | enum:CHARCOAL_EF_BASIS |  |  | Charcoal emission factor basis (ICS 8 to ICS 11, ICS 17 WCCF) - charcoal with methodology defaults only |
| `ncv_tj_per_t` | number |  |  | Net calorific value NCV (TJ/tonne) - filled automatically for methodology defaults |
| `ef_co2_t_per_tj` | number |  |  | CO2 emission factor EF_CO2 (tCO2/TJ) - filled automatically for methodology defaults |
| `ef_non_co2_t_per_tj` | number |  |  | Non-CO2 emission factor EF_non-CO2 (tCO2e/TJ) - filled automatically for methodology defaults |
| `parameter_justification` | text |  |  | Justification and source of activity-specific values (cross-check against IPCC defaults) |
| `p_mean_kg_day` | number |  |  | Mean fuel consumption P_mean (kg per household or unit per day). Calculated from the KPT household records or from Tool 07, and filled with the default for Option B. Entered only for the renewal fallback (P_b,adj of the previous crediting period) and, in a design document, as the expected value for the activity, or for the baseline when the B-KPT follows with the first monitoring report |
| `stove_efficiency_pct` | number |  |  | Thermal efficiency of the device this fuel is used in (%). Left empty: 15% for wood and 25% for charcoal in the baseline; the rated efficiency of the activity technology in the activity scenario |
| `households_using_pct` | number |  |  | Baseline fuels: share of households using this fuel in the baseline scenario (%) - consistency check, Section 7.3.2 |
| `observed_households_using_pct` | number |  |  | MONITORING - baseline fuels: share of activity households that used this fuel in the 30 days before receiving the activity technology (%) - consistency check, Section 7.3.2 |
| `prevalence_deviation` | number |  | yes | Consistency check: relative deviation of the share of households using the fuel |
| `consistency_factor` | number |  | yes | Consistency check: factor applied to the baseline consumption of this fuel |
| `p_stat_kg_day` | number |  | yes | Statistically adjusted consumption P_stat (kg per unit per day) - Eq. 2 / Eq. 3, after the consistency adjustment |
| `kpt_fuel_provided_kg` | number |  | yes | Total quantity of this fuel provided to households during the KPT (kg) - Annex 2, A2.3.2 |
| `p_adj_kg_day` | number |  | yes | Final adjusted consumption P_adj (kg per unit per day) - Eq. 4 to Eq. 6 (baseline), Eq. 14 / Eq. 15 (activity) |
| `ef_effective_t_per_tj` | number |  | yes | Effective emission factor EF_CO2 x fNRB + EF_non-CO2 (tCO2e/TJ) |

## RECH Baseline Scenario

Key `baseline_scenario` · Sub-schema

Baseline scenario b (Section 7.3): target population, baseline approach, household size (ICS 14), fNRB (ICS 20) and baseline fuel consumption (ICS 15, ICS 16).

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `baseline_scenario_name` | string | yes |  | Baseline scenario name |
| `baseline_description` | text |  |  | Description of baseline technologies, practices and fuel mix, including stove stacking (Section 7.3.1; ICS 7) |
| `end_user_type` | enum:END_USER_TYPE | yes |  | Type of end-user |
| `target_population` | number |  |  | Target population of this baseline scenario (households or units) - ICS 7 |
| `baseline_survey_sample_size` | integer |  |  | Baseline Scenario Survey sample size - ICS 7 |
| `baseline_option` | enum:BASELINE_OPTION | yes |  | Baseline approach for mean baseline fuel consumption (Section 7.3.7.1) |
| `household_size` | number | yes |  | Average number of individuals per household or unit HN_b (persons) - ICS 14 |
| `household_size_source` | string |  |  | Source of HN_b (baseline survey or official census) |
| `fnrb` | number |  |  | Fraction of non-renewable biomass fNRB_b,y (fraction between 0 and 1) - ICS 20 |
| `fnrb_source` | enum:FNRB_SOURCE |  |  | fNRB determination method |
| `fnrb_update_frequency` | enum:FNRB_FREQUENCY |  |  | fNRB updating frequency (confirmed at design certification) |
| `omit_non_co2` | yesno |  |  | Omit baseline CH4 and N2O emissions (conservative simplification, Section 5.2.2.a) |
| `threshold_justification` | text |  |  | Justification and independent third-party substantiation if baseline consumption exceeds the threshold (Section 7.4.2.4) |
| `space_heating_cap_exemption` | yesno |  |  | Space heating only: request not to apply the cap of Section 7.4.2.3, which was set for cooking. Needs the justification below and the explicit approval of the VVB |
| `space_heating_cap_justification` | text |  |  | Space heating: justification of a baseline consumption above the cap, substantiated by independent third-party sources (for example heating degree days and national fuel statistics) |
| `suppressed_demand_evidence` | text |  |  | Evidence of suppressed demand (Option C only; Annex 1, A1.3) |
| `fuels` | ref:fuel_line [] | yes |  | Baseline fuels |
| `kpt_household_records` | text |  |  | Baseline KPT (B-KPT) household records: one line per household with its identifier, the days measured and the mass of each fuel used over those days (kg), in the order of the fuel lines, separated by semicolons (decimal point), e.g. HH-001; 4; 18.6; 0. For a household that was provided with fuel, add "yes" and the quantity provided of each fuel in kg (HH-002; 4; 20.4; 0; yes; 12; 0): its consumption is discounted by 20%. The mean consumption of each fuel and the 90/10 rule are calculated from them. Design document: may be left empty if the B-KPT is conducted before the first verification; the expected consumption is then entered in the fuel lines. Monitoring report: required, and the same records in every report of the crediting period. Not used with Tool 07 |
| `kpt_fuel_provided` | yesno |  |  | Was fuel provided to any household during the B-KPT (Annex 2, A2.3.2)? If yes, mark these households in the records with the quantity of each fuel provided; a 20% discount is applied to their consumption |
| `kpt_seasons` | text |  |  | B-KPT measured in several seasons (Annex 2, A2.3.6): one line per season with its name and its number of days in the year, e.g. dry; 245 and wet; 120 (the days add up to 365, or to the days of use per year declared for the scenario pair). The season is then the second value of every household record (HH-001; dry; 4; 18.6; 0) and the results are weighted by the days of each season. Leave empty otherwise |
| `kpt_daily_collection_share_pct` | number |  |  | If fuel was provided: share of the sampled households that normally collect fuel daily and cannot store a full day of fuel (%). Fuel may be provided only if this is a significant portion of the sample, e.g. more than 40% (Annex 2, A2.3.2) |
| `kpt_sample_size` | number |  | yes | Baseline KPT: number of households (Tool 07: valid households of the field test) |
| `kpt_fuel_provided_households` | number |  | yes | Baseline KPT: households provided with fuel, whose consumption is discounted by 20% (Annex 2, A2.3.2.b) |
| `kpt_fuel_provided_max_mj_person_day` | number |  | yes | Baseline KPT: largest amount of fuel provided to a household, in MJ per person per day with the average household size (Annex 2, A2.3.2.c: e.g. not exceeding 30) |
| `kpt_season_summary` | string |  | yes | Baseline KPT: mean consumption by season |
| `kpt_season_precision_met` | string |  | yes | Baseline KPT: every season meets 90/10 on its own (condition for comparing the seasons) |
| `kpt_season_f_statistic` | number |  | yes | Baseline KPT: difference between seasons, F statistic of the Welch test (the square of t for two seasons) |
| `kpt_season_p_value` | number |  | yes | Baseline KPT: difference between seasons, p-value |
| `kpt_season_difference_significant` | string |  | yes | Baseline KPT: statistically significant difference between seasons (p < 0.05): Yes, No, or Not assessed when a season does not meet 90/10 |
| `kpt_single_season_next` | string |  | yes | Baseline KPT: the next KPT may be conducted in a single season (every season meets 90/10 and no significant difference) |
| `bkpt_status` | string |  | yes | Source of the baseline consumption: measured B-KPT, Tool 07 Baseline Field Test, expected value in a design document (B-KPT due with the first monitoring report), or not applicable |
| `kpt_records_checksum` | string |  | yes | Checksum of the B-KPT household records, to confirm that later monitoring reports carry the same B-KPT |
| `kpt_relative_precision` | number |  | yes | Baseline KPT: relative precision at 90% confidence (fraction) |
| `kpt_precision_met` | string |  | yes | Baseline KPT: 90/10 precision met |
| `kpt_bound_factor` | number |  | yes | Factor applied to every fuel: 1 if 90/10 is met, otherwise the lower bound of the one-sided 90% confidence interval |
| `default_per_capita_t_yr` | number |  | yes | Option B default consumption (tonnes/person/year) |
| `cap_category_applied` | string |  | yes | Threshold and cap category applied (Section 7.4.2.3) |
| `baseline_survey_minimum_sample` | number |  | yes | Minimum Baseline Scenario Survey sample size (ICS 7) |
| `msl_per_capita_t_yr` | number |  | yes | Per-capita Minimum Service Level P_MSL,capita (tonnes/person/year) - ICS 16 |
| `p_msl_hh_kg_day` | number |  | yes | Household Minimum Service Level P_MSL,hh (kg/household/day) - Eq. 7 |
| `p_per_capita_t_yr` | number |  | yes | Per-capita baseline consumption P_b,person,yr (tonnes/person/year; a mixed baseline in tonnes of charcoal of the same useful energy) - Section 7.3.7.2 |
| `threshold_t_per_capita_yr` | number |  | yes | Threshold value (tonnes/person/year) |
| `cap_t_per_capita_yr` | number |  | yes | Cap value P_CAP (tonnes/person/year) |
| `threshold_exceeded` | string |  | yes | Threshold exceeded |
| `cap_applied` | string |  | yes | Cap applied (Eq. 4) |
| `cap_exemption_applied` | string |  | yes | Space heating: cap not applied at the request of the developer, subject to the approval of the VVB |
| `cap_scaling_factor` | number |  | yes | Cap scaling factor applied to P_b,stat |
| `emission_intensity_unadj_t_day` | number |  | yes | Unadjusted baseline emissions per technology-day at full usage (tCO2e) |
| `emission_intensity_unc_t_day` | number |  | yes | Uncertainty-adjusted baseline emissions per technology-day at full usage (tCO2e) |

## RECH Activity Scenario

Key `activity_scenario` · Sub-schema

Activity scenario p (Section 8.1): technology description and thermal efficiency (ICS 1), technical life (ICS 6), embodied emissions (Section 9.2) and activity fuel consumption (ICS 21).

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `activity_scenario_name` | string | yes |  | Activity scenario name |
| `technology_type` | enum:TECHNOLOGY | yes |  | Technology or practice (Table 3) |
| `intervention_type` | enum:INTERVENTION_TYPE | yes |  | Intervention type (Section 7.3.6.1) |
| `technology_description` | text |  |  | Technology description: manufacturer, product name, type, capacity (ICS 1) |
| `efficiency_class` | enum:EFFICIENCY_CLASS |  |  | Minimum thermal efficiency class (Section 3.2.1.2) |
| `thermal_efficiency_pct` | number |  |  | Rated thermal efficiency (%) - ICS 1 |
| `efficiency_test_reference` | string |  |  | Thermal efficiency test report (ISO 19867-1, national standard or WBT) - ICS 1 |
| `efficiency_transition_exemption` | yesno |  |  | Transition exemption claimed: units distributed on or before 31/12/2027 under an activity submitted before V5.0 (Section 3.2.2) |
| `useful_energy_output_kw` | number |  |  | Continuous useful energy output per unit (kW) - Section 3.2.2.1 |
| `technical_lifetime_years` | number | yes |  | Expected technical life of the activity technology (years) - ICS 6 |
| `technical_lifetime_evidence` | string |  |  | Evidence of technical life (manufacturer specification, certification, guarantee or field reports) - ICS 6 |
| `replacement_measures_documented` | yesno |  |  | Replacement or retrofit measures documented where technical life is shorter than the crediting period (Section 3.2.6.1) |
| `emef_source` | enum:EMEF_SOURCE | yes |  | Embodied emission factor source (Section 9.2.2) |
| `emef_t_per_unit` | number |  |  | Embodied emission factor EMEF (tCO2e per unit) - filled automatically for the default |
| `embodied_pathway` | enum:EMBODIED_PATHWAY | yes |  | Embodied emissions deduction pathway (Section 9.2.3.1) |
| `zero_fuel_activity` | yesno |  |  | The activity scenario consumes no fuel (e.g. solar technology without stacking) |
| `fuels` | ref:fuel_line [] |  |  | Activity fuels: total relevant fuel consumption measured by the P-KPT, including continued use of baseline devices (Section 8.2.2.4) |
| `kpt_household_records` | text |  |  | P-KPT household records: one line per household with its identifier, the days measured and the mass of each fuel used over those days (kg), in the order of the fuel lines, separated by semicolons (decimal point), e.g. HH-001; 4; 18.6; 0. The mean consumption of each fuel and the 90/10 rule are calculated from them. Not used with Tool 07 |
| `kpt_fuel_provided` | yesno |  |  | Was fuel provided to any household during the P-KPT (Annex 2, A2.3.2)? If yes, mark these households in the records with "yes" and the quantity of each fuel provided. No discount applies to the P-KPT |
| `kpt_seasons` | text |  |  | P-KPT measured in several seasons (Annex 2, A2.3.6): one line per season with its name and its number of days in the year, e.g. dry; 245 and wet; 120 (the days add up to 365, or to the days of use per year declared for the scenario pair). The season is then the second value of every household record (HH-001; dry; 4; 18.6; 0) and the results are weighted by the days of each season. Leave empty otherwise |
| `kpt_daily_collection_share_pct` | number |  |  | If fuel was provided: share of the sampled households that normally collect fuel daily and cannot store a full day of fuel (%) (Annex 2, A2.3.2) |
| `kpt_sample_size` | number |  | yes | P-KPT: number of households (Tool 07: valid households of the field test) |
| `kpt_fuel_provided_households` | number |  | yes | P-KPT: households provided with fuel (identified; no discount) |
| `kpt_fuel_provided_max_mj_person_day` | number |  | yes | P-KPT: largest amount of fuel provided to a household, in MJ per person per day with the average baseline household size |
| `kpt_season_summary` | string |  | yes | P-KPT: mean consumption by season |
| `kpt_season_precision_met` | string |  | yes | P-KPT: every season meets 90/10 on its own (condition for comparing the seasons) |
| `kpt_season_f_statistic` | number |  | yes | P-KPT: difference between seasons, F statistic of the Welch test (the square of t for two seasons) |
| `kpt_season_p_value` | number |  | yes | P-KPT: difference between seasons, p-value |
| `kpt_season_difference_significant` | string |  | yes | P-KPT: statistically significant difference between seasons (p < 0.05): Yes, No, or Not assessed when a season does not meet 90/10 |
| `kpt_single_season_next` | string |  | yes | P-KPT: the next KPT may be conducted in a single season (every season meets 90/10 and no significant difference) |
| `kpt_records_checksum` | string |  | yes | Checksum of the P-KPT household records |
| `kpt_relative_precision` | number |  | yes | P-KPT: relative precision at 90% confidence (fraction) |
| `kpt_precision_met` | string |  | yes | P-KPT: 90/10 precision met |
| `kpt_bound_factor` | number |  | yes | Factor applied to every fuel: 1 if 90/10 is met, otherwise the upper bound of the one-sided 90% confidence interval |
| `check_efficiency_threshold` | string |  | yes | Check: minimum thermal efficiency (Section 3.2.1.2) |
| `check_useful_energy_output` | string |  | yes | Check: useful energy output below 150 kW (Section 3.2.2.1) |
| `emission_intensity_unadj_t_day` | number |  | yes | Unadjusted activity emissions per technology-day at full usage (tCO2e) |
| `emission_intensity_t_day` | number |  | yes | Adjusted activity emissions per technology-day at full usage (tCO2e) |

## Activity Database Batch

Key `batch` · Sub-schema

A cohort or batch of activity technology units from the sales/distribution record (RECH ICS 19; Tool 07 Section 11.1 and Eq. 3). Monthly batching: units installed in a calendar month may be treated as commissioned on the last day of that month.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `batch_label` | string | yes |  | Batch or cohort identifier |
| `commissioning_date` | date | yes |  | Commissioning / sale date t_sale (latest commissioning date of the batch) |
| `units` | number | yes |  | Number of units in the batch |
| `end_date` | date |  |  | Date the units leave the database: end of technical life without replacement, or replacement by a new unit (optional) |
| `technology_days` | number |  | yes | Technology-days of the batch in the monitoring period |

## Tool 07 Household Fuel Consumption

Key `dsmart_household_fuel` · Sub-schema

Fuel of one type consumed by one household over its valid measurement days, as logged by the data-logging scale (Tool 07 Annex B).

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `fuel_name` | string | yes |  | Fuel name (as declared in the fuel list of the field test) |
| `fuel_mass_kg` | number | yes |  | Fuel mass consumed over the valid measurement days, as weighed (kg) |
| `moisture_content_pct` | number |  |  | Moisture content of this household's fuel (%) - overrides the field-test value (D-SMART 11) |
| `fuel_provided_kg` | number |  |  | Quantity of this fuel provided to the household by the activity developer over the valid measurement days (kg) - only for a household marked as provided with fuel (RECH Annex 2, A2.3.2) |

## Tool 07 Field Test Household

Key `dsmart_household` · Sub-schema

One household of a Baseline Field Test (BFT) or Project Field Test (PFT) carried out with the digital KPT protocol (Tool 07 Annex B and Annex D).

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `household_id` | string | yes |  | Household identifier (pseudonymised) |
| `valid_measurement_days` | number | yes |  | Valid measurement days (zero-consumption days are kept; orphan stove-event days are excluded) - Annex B.2.2, B.7.2.2 |
| `invalid_measurement_days` | number |  |  | Invalid measurement days flagged (orphan stove events / scale malfunction) |
| `standard_adult_meals` | number |  |  | Standard Adult Meals served over the valid days (leave empty to compute from the attendance below) - D-SMART 3 / 4 |
| `child_meals` | number |  |  | Person-meals: children 0-14 years (factor 0.5) |
| `female_meals` | number |  |  | Person-meals: females over 14 years (factor 0.8) |
| `male_meals` | number |  |  | Person-meals: males 15-59 years (factor 1.0) |
| `elder_male_meals` | number |  |  | Person-meals: males over 59 years (factor 0.8) |
| `fuel_consumption` | ref:dsmart_household_fuel [] |  |  | Fuel consumption by fuel type |
| `cooking_events` | number |  |  | Cooking events recorded by the CSM on the activity stove over the valid days (PFT only) - D-SMART 5 |
| `owns_activity_technology` | yesno |  |  | Household owns the activity technology (BFT: must be No; PFT: must be Yes) |
| `fuel_provided` | yesno |  |  | Fuel was provided to this household during the field test (RECH Annex 2, A2.3.2); enter the quantity with each fuel. In the Baseline Field Test its consumption is discounted by 20% |
| `season` | string |  |  | Season in which the household was measured, as named in the season table of the field test (only when the field test is weighted by season) |
| `socioeconomic_score` | number |  |  | Socioeconomic score, e.g. Poverty Probability Index (BFT) - Annex D.6 |
| `matched_pft_socioeconomic_score` | number |  |  | Socioeconomic score of the matched PFT household (BFT) - Annex D.4.1.1.c |
| `willingness_to_pay` | number |  |  | Willingness to pay for the activity technology, Gabor-Granger method (BFT, commercial programmes) - Annex D.5 |
| `included_in_analysis` | string |  | yes | Included in the analysis |
| `exclusion_reason` | string |  | yes | Reason for exclusion |
| `standard_adult_meals_applied` | number |  | yes | Standard Adult Meals applied |

## Tool 07 Field Test Fuel

Key `dsmart_fuel` · Sub-schema

A fuel type measured in a field test, its moisture handling (Tool 07 Section 6.2.3.1, Annex B.4.2) and the resulting mean consumption (Eq. 2).

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `fuel_name` | string | yes |  | Fuel name |
| `fuel_type` | enum:FUEL_TYPE | yes |  | Fuel type |
| `moisture_handling` | enum:MOISTURE_HANDLING | yes |  | Moisture handling and NCV alignment (Section 6.2.3.1) |
| `moisture_content_pct` | number |  |  | Mean moisture content MC_f (%) - D-SMART 11 |
| `moisture_basis` | enum:MOISTURE_BASIS |  |  | Moisture content basis |
| `reference_moisture_content_pct` | number |  |  | Reference moisture content of the wet-basis NCV (%, wet basis) - normalised handling only |
| `ncv_tj_per_t` | number |  |  | Net calorific value (TJ/tonne) - weights the fuel in the 90/10 metric; methodology default for wood and charcoal if empty |
| `ef_t_per_tj` | number |  |  | Emission factor (tCO2e/TJ) - metric "total emissions"; methodology default for wood and charcoal if empty |
| `stove_efficiency_pct` | number |  |  | Thermal efficiency of the device this fuel is used in (%) - metric "total useful energy"; BFT: 15% for wood and 25% for charcoal if empty |
| `sum_fuel_kg` | number |  | yes | Total fuel consumed, after moisture handling (kg) |
| `fuel_provided_kg_total` | number |  | yes | Total quantity of this fuel provided to households during the field test (kg) |
| `fuel_per_sam_kg` | number |  | yes | Fuel per Standard Adult Meal (kg/SAM) |
| `p_mean_kg_day` | number |  | yes | Mean fuel consumption P_x,mean (kg/household/day) - Eq. 2 |
| `p_applied_kg_day` | number |  | yes | Value fed into the parent methodology (kg/household/day): the mean, or the bound if 90/10 is not met - Section 10 |

## Tool 07 Field Test

Key `dsmart_field_test` · Sub-schema

A Baseline Field Test (BFT) or Project Field Test (PFT) carried out with the digital Kitchen Performance Test protocol (Tool 07 Sections 11.2 and 11.3, Annex B, Annex D).

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `test_start_date` | date | yes |  | Field test start date |
| `test_end_date` | date | yes |  | Field test end date |
| `sampling_design` | enum:SAMPLING_DESIGN |  |  | Sampling design (Section 11.2.1.3.a) |
| `bft_selection_method` | enum:BFT_SELECTION |  |  | Baseline household selection method (BFT; Annex D.2) |
| `schedule_option` | enum:KPT_SCHEDULE |  |  | Measurement schedule (Annex B.3.2) |
| `scale_specification` | string |  |  | Data-logging scale: model, capacity, resolution, logging interval (Annex B.4.1.2) |
| `sampling_audit_trail` | string |  |  | Reference to the auditable sampling record, e.g. random directions used (Section 11.4.a, Annex D.3) |
| `wtp_assessment_required` | yesno |  |  | Willingness-to-pay assessment required (commercial programme) - BFT, Annex D.4.1.1.d |
| `activity_technology_retail_price` | number |  |  | Current retail price of the activity technology (same currency as willingness to pay) - BFT |
| `fuels` | ref:dsmart_fuel [] | yes |  | Fuel types measured (all fuels used by the household for thermal energy) |
| `fuel_provided` | yesno |  |  | Was fuel provided to any household during this field test (RECH Annex 2, A2.3.2)? If yes, mark these households and enter the quantity of each fuel provided |
| `daily_collection_share_pct` | number |  |  | If fuel was provided: share of the sampled households that normally collect fuel daily and cannot store a full day of fuel (%). Fuel may be provided only if this is a significant portion of the sample, e.g. more than 40% |
| `seasons` | text |  |  | Field test conducted in several seasons (RECH Annex 2, A2.3.6): one line per season with its name and its number of days in the year, e.g. dry; 245 and wet; 120 (the days add up to 365). Each household then carries its season and the results are weighted by the days of each season. Leave empty otherwise |
| `households` | ref:dsmart_household [] | yes |  | Household records |
| `households_valid` | number |  | yes | Valid households in the analysis |
| `fuel_provided_households` | number |  | yes | Valid households provided with fuel (Baseline Field Test: consumption discounted by 20%) |
| `season_summary` | string |  | yes | Fuel per Standard Adult Meal by season |
| `season_precision_met` | string |  | yes | Every season meets 90/10 on its own (condition for comparing the seasons) |
| `season_f_statistic` | number |  | yes | Difference between seasons: F statistic of the Welch test on the household totals per Standard Adult Meal (the square of t for two seasons) |
| `season_p_value` | number |  | yes | Difference between seasons: p-value |
| `season_difference_significant` | string |  | yes | Statistically significant difference between seasons (p < 0.05): Yes, No, or Not assessed when a season does not meet 90/10 |
| `single_season_next` | string |  | yes | The next field test may be conducted in a single season (every season meets 90/10 and no significant difference) |
| `households_excluded` | number |  | yes | Households excluded |
| `sum_standard_adult_meals` | number |  | yes | Total Standard Adult Meals |
| `household_days` | number |  | yes | Total valid household-days |
| `sam_per_household_day` | number |  | yes | Standard Adult Meals per household per day in this test |
| `precision_sample_size` | number |  | yes | 90/10 rule: number of valid households in the sample |
| `precision_metric_per_sam` | number |  | yes | 90/10 rule: ratio estimate R = sum of household totals / sum of Standard Adult Meals, in the chosen metric (kg of fuel x NCV x efficiency, or kg of fuel x NCV x EF; kg of fuel for a single fuel) |
| `relative_precision` | number |  | yes | 90/10 rule: relative precision of R at 90% confidence (two-sided), households as the sample (fraction) |
| `precision_met` | string |  | yes | 90/10 precision met |
| `bound_factor` | number |  | yes | Factor applied to every fuel: 1 if 90/10 is met, otherwise the bound of the one-sided 90% confidence interval |

## Tool 07 CSM Usage Cohort

Key `dsmart_usage_cohort` · Sub-schema

Long-term usage intensity measured with Continuous Stove Monitors for one operational age cohort (Tool 07 Annex A).

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `cohort_label` | string | yes |  | Age cohort (e.g. units disseminated in 2027) |
| `fleet_units` | number | yes |  | Activity units surviving in this age cohort (weighting basis, Annex A.1.1.2) |
| `sensors_deployed` | number | yes |  | CSMs deployed in the sample of this cohort |
| `sensors_valid` | number | yes |  | CSMs with valid data (at least 3 months in the monitoring period, Annex A.4.1.1.b) |
| `mean_cooking_events_per_day` | number | yes |  | Mean cooking events per day across valid CSMs |
| `sd_cooking_events_per_day` | number |  |  | Standard deviation of cooking events per day across valid CSMs |
| `fleet_weight` | number |  | yes | Fleet weight of the cohort |

## Tool 07 D-SMART

Key `dsmart` · Sub-schema

GS4GG Methodology Tool 07 - Digital Stove Monitoring, Analysis and Reporting Tool (D-SMART) V1.0: digital KPT, digital activity database and continuous stove monitoring. Outputs feed the parent methodology equations.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `application_mode` | enum:DSMART_APPLICATION | yes |  | Application of Tool 07 (Section 2) |
| `precision_metric` | enum:PRECISION_METRIC |  |  | Total on which the 90/10 rule of the field tests is evaluated (all fuels together, per Standard Adult Meal, with the households as the sample) |
| `intervention_type` | enum:INTERVENTION_TYPE |  |  | Intervention type of the parent methodology scenario |
| `baseline_option` | enum:BASELINE_OPTION |  |  | Baseline option of the parent methodology scenario |
| `monitoring_period_start` | date |  |  | Monitoring period start date t_i |
| `monitoring_period_end` | date |  |  | Monitoring period end date t_f |
| `activity_database_reference` | string |  |  | Digital Sales Platform / Activity Database: system and access reference (Section 11.1) |
| `activity_database_batches` | ref:batch [] |  |  | Activity database batches for this scenario pair (Eq. 3) |
| `baseline_field_test` | ref:dsmart_field_test | yes |  | Baseline Field Test (BFT) |
| `project_field_test` | ref:dsmart_field_test | yes |  | Project Field Test (PFT) |
| `sam_avg_target_population` | number |  |  | SAM_avg,p of the target population (SAM/household/day), a fixed value - leave empty to take it from the PFT |
| `ownership_households_visited` | number |  |  | Ownership survey: households visited for PFT enrolment (D-SMART 9) |
| `ownership_households_stove_present` | number |  |  | Ownership survey: households with the activity stove physically present |
| `csm_deployment_method` | enum:CSM_DEPLOYMENT |  |  | CSM deployment method (Annex A.1) |
| `csm_type_and_placement` | string |  |  | CSM type, placement and attachment (Annex A.2) |
| `cooking_event_algorithm` | string |  |  | Cooking-event detection algorithm: documentation and validation files (Annex A.3) |
| `algorithm_error_rate` | number |  |  | Audited algorithm error rate Err (fraction) - Annex A.3 footnote 13 |
| `usage_cohorts` | ref:dsmart_usage_cohort [] |  |  | Long-term usage intensity by age cohort (D-SMART 6) |
| `mitigation_plan` | text |  |  | Mitigation plan if the CSM loss rate exceeds 20% (Annex A.4.1.1.c) |
| `technology_days` | number |  | yes | Technology-days N_b,p,y - Eq. 3 |
| `sam_avg_p` | number |  | yes | SAM_avg,p applied (SAM/household/day) |
| `ownership_rate` | number |  | yes | Ownership rate OR_p,y (mean) |
| `ownership_rate_relative_precision` | number |  | yes | Ownership rate: relative precision |
| `ownership_rate_precision_met` | string |  | yes | Ownership rate: 90/10 precision met |
| `ownership_rate_applied` | number |  | yes | Ownership rate applied |
| `ce_kpt_mean` | number |  | yes | CE_KPT,p: mean cooking events per day during the PFT |
| `ce_kpt_relative_precision` | number |  | yes | CE_KPT,p: relative precision |
| `ce_kpt_precision_met` | string |  | yes | CE_KPT,p: 90/10 precision met |
| `ce_kpt_applied` | number |  | yes | CE_KPT,p applied |
| `ce_long_term_mean` | number |  | yes | CE_p,y: fleet-weighted mean cooking events per day (long term) |
| `ce_long_term_relative_precision` | number |  | yes | CE_p,y: relative precision |
| `ce_long_term_precision_met` | string |  | yes | CE_p,y: 90/10 precision met |
| `csm_loss_rate` | number |  | yes | CSM loss rate (fraction of deployed CSMs without valid data) |
| `ce_long_term_applied` | number |  | yes | CE_p,y applied |
| `usage_intensity_ratio` | number |  | yes | Continuous usage intensity ratio min(1, CE_p,y / CE_KPT,p) |
| `usage_rate` | number |  | yes | Digital usage rate U_p,y - Eq. 1 |
| `he_ind` | number |  | yes | Hawthorne effect index HE_ind (1.0 when the exemption applies) - Section 9.1.3 |
| `hawthorne_exemption_applies` | string |  | yes | Hawthorne exemption applies |
| `er_claim_blocked` | string |  | yes | Emission reduction claim blocked by the CSM usage safeguard (CE_KPT,p below 0.14 CE/day) - Section 11.4.d |
| `calculation_valid` | string |  | yes | Calculation valid (no blocking errors) |
| `calculation_errors` | string [] |  | yes | Calculation errors (blocking) |
| `calculation_warnings` | string [] |  | yes | Calculation warnings (for VVB attention) |
| `calculation_notes` | string [] |  | yes | Calculation notes (adjustments applied) |
| `tool_version` | string |  | yes | Tool and calculator version |

## Tool 05 Comparison Group Country

Key `tool05_comparison_country` · Sub-schema

A country of the comparison group (Tool 05 Section 5.3 and Annex 01), with its net-zero target year and its GHG emissions of the reference year (Eq. 1 and Eq. 2).

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `country` | string | yes |  | Country |
| `net_zero_target_year` | integer | yes |  | Net-zero target year Y_NetZero (earliest year of a range, 5.2.2) |
| `ghg_emissions` | number | yes |  | GHG emissions including LULUCF in the reference year (any unit, the same for all countries) |
| `daf` | number |  | yes | Country DAF = 1 / (Y_NetZero - 2021) - Eq. 1 |

## Tool 05 Calendar Year

Key `tool05_year` · Sub-schema

Application of the Downward Adjustment Factor to the baseline of one calendar year (Tool 05 Section 6.1, Eq. 3 and Eq. 4).

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `year` | integer | yes |  | Calendar year y in which the emission reductions or removals occur |
| `baseline_before_daf_t` | number |  |  | Baseline before the adjustment: BE_unc,y for emission reductions, BR_unc,y for removals (tCO2e) - optional |
| `daf` | number |  | yes | Downward Adjustment Factor applied in the year (fraction) |
| `baseline_adjusted_t` | number |  | yes | Adjusted baseline: BE_unc,y x (1 - DAF), Eq. 3, or BR_unc,y x (1 + DAF), Eq. 4 (tCO2e) |

## Tool 05 Downward Adjustment Factor

Key `tool05` · Sub-schema

GS4GG Methodology Tool 05 - Downward Adjustment Factor Determination V1.0 (GS4GG PAA MT400-05): the Downward Adjustment Factor of a host country, from the default values of Table 3 (2026 to 2030), from the procedure of Section 5, or as an approved alternative, and its application to the baseline of each calendar year.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `host_country` | enum:HOST_COUNTRY | yes |  | Host country |
| `host_country_other` | string |  |  | Name of the host country, if it is not in the list |
| `activity_type` | enum:TOOL05_ACTIVITY | yes |  | Type of activity (Section 6.1) |
| `floor_sector` | enum:TOOL05_FLOOR_SECTOR |  |  | Sector that applies the Absolute DAF Floor of 1.25% (Step 7.c) |
| `methodology_directs_otherwise` | yesno |  |  | The applied methodology directs or justifies another DAF than the Absolute DAF Floor for this sector (Step 7.c) |
| `determination` | enum:TOOL05_DETERMINATION | yes |  | How the Downward Adjustment Factor is determined |
| `approach` | enum:TOOL05_APPROACH |  |  | Calculated: approach (Step 1) |
| `net_zero_target_year` | integer |  |  | Calculated: net-zero target year of the host country Y_NetZero; leave empty if the country has no net-zero target (Steps 2 and 4) |
| `sector_net_zero_target_year` | integer |  |  | Calculated, sectoral approach: net-zero target year of the sector |
| `comparison_group` | ref:tool05_comparison_country [] |  |  | Calculated: countries of the comparison group selected by Annex 01 (Step 3); leave empty if no comparison group can be established |
| `comparison_group_justification` | text |  |  | Calculated: data sources and selection of the comparison group (Annex 01) |
| `alternative_daf` | number |  |  | Approved alternative: Downward Adjustment Factor (fraction between 0 and 1) |
| `alternative_reference` | string |  |  | Approved alternative: reference of the approval or of the PACM methodology (Section 6.4.1.c) |
| `years` | ref:tool05_year [] |  |  | Calendar years to which the factor is applied |
| `table_net_zero_year` | integer |  | yes | Table 3: net-zero year of the host country |
| `table_net_zero_status` | string |  | yes | Table 3: net-zero status of the host country |
| `table_country_daf` | number |  | yes | Table 3: country DAF (fraction) |
| `table_ambition_floor` | number |  | yes | Table 3: ambition floor of the peer group (fraction) |
| `table_default_daf` | number |  | yes | Table 3: default DAF 2026 to 2030 (fraction) |
| `table_basis` | string |  | yes | Table 3: basis of the default DAF |
| `country_daf` | number |  | yes | Calculated: country DAF = 1 / (Y_NetZero - 2021) - Eq. 1 |
| `comparison_group_average_daf` | number |  | yes | Calculated: Comparison Group Average DAF, the Ambition Floor - Eq. 2 |
| `sector_daf` | number |  | yes | Calculated, sectoral approach: sector DAF - Eq. 1 |
| `daf` | number |  | yes | Applicable Downward Adjustment Factor (fraction) - Step 7 |
| `daf_basis` | string |  | yes | Basis of the applicable Downward Adjustment Factor |
| `calculation_valid` | string |  | yes | Calculation valid (no blocking errors) |
| `calculation_errors` | string [] |  | yes | Calculation errors (blocking) |
| `calculation_warnings` | string [] |  | yes | Calculation warnings (for VVB attention) |
| `calculation_notes` | string [] |  | yes | Calculation notes (adjustments applied) |
| `tool_version` | string |  | yes | Tool and calculator version |

## Tool 06 Attribute Matrix Row

Key `tool06_attribute` · Sub-schema

One attribute of the Attribute Matrix that identifies Similar Activities (Tool 06 Section 7.4, Table 2).

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `attribute` | string | yes |  | Attribute |
| `description` | string |  |  | Description |
| `required_for_similarity` | yesno | yes |  | Required for similarity |

## Tool 06 Common Practice Analysis

Key `tool06` · Sub-schema

GS4GG Methodology Tool 06 - Common Practice Analysis V1.0 (GS4GG PAA MT400-06): market penetration of Similar Activities in the Applicable Geographical Area, F = P_sim / P_all, compared with the Common Practice Threshold F_max.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `analysis_basis` | enum:TOOL06_BASIS | yes |  | Basis of the common practice analysis |
| `technology_description` | text |  |  | Technology, measure or practice assessed |
| `applicable_geographical_area` | string | yes |  | Applicable Geographical Area (AGA) - Section 7.2; RECH 6.7.2.c |
| `aga_scope` | enum:TOOL06_AGA |  |  | Scope of the Applicable Geographical Area |
| `aga_justification` | text |  |  | Justification of an area other than the host country (Section 7.2.2) |
| `assessment_approach` | enum:TOOL06_APPROACH | yes |  | Assessment approach (Section 7.5); RECH: stock-based |
| `reference_period_years` | number |  |  | Flow-based approach: reference period (years; typically the most recent three) |
| `indicator_type` | enum:TOOL06_INDICATOR |  |  | Indicator of common practice P (Section 7.5.1); RECH: count-based |
| `indicator_metric` | string |  |  | Metric of the indicator (e.g. households, MW) |
| `target_market_definition` | text |  |  | Target market: technical applicability, regulatory boundaries and any socioeconomic segmentation with its justification (Section 7.3) |
| `attribute_matrix` | ref:tool06_attribute [] |  |  | Attribute Matrix applied to identify Similar Activities (Section 7.4); RECH: Table 7 or Table 8 |
| `p_all` | number |  |  | P_all: target market size, in the indicator above (Step 2) |
| `p_sim` | number |  |  | P_sim: penetration of Similar Activities, in the indicator above (Step 3) |
| `carbon_finance_excluded` | yesno |  |  | Activities registered under a carbon market scheme, or substantially supported by international climate finance or ODA, are excluded from P_sim (Section 5.2.2) |
| `data_year` | integer |  |  | Year of the data |
| `data_source` | text |  |  | Data sources, calculations and assumptions (Sections 6.3.1.c and 5.2.1) |
| `assessment_date` | date |  |  | Date of submission of the design document for validation - leave empty when the tool is part of a design document that holds this date |
| `max_data_age_years` | number |  |  | Maximum age of the data specified by the applied methodology (years) - leave empty for three years |
| `methodology_threshold` | number |  |  | Common Practice Threshold F_max specified by the applied methodology (fraction) - leave empty to take it from Tables 3 and 4 |
| `technology_maturity_category` | enum:TOOL06_TMC |  |  | Technology Maturity Category (Section 7.6, Step 1) - for the threshold of Tables 3 and 4 |
| `tmc_justification` | text |  |  | Justification of the Technology Maturity Category, with quantitative evidence (Section 7.6.6) |
| `tmc_data_unavailable` | yesno |  |  | Recent data for the classification are unavailable: the TMC-1 threshold applies (Sections 7.6.7 and 7.6.8) |
| `geographical_classification` | enum:TOOL06_GEOGRAPHY |  |  | Classification of the Applicable Geographical Area - for the threshold of Tables 3 and 4 |
| `low_income_target` | yesno |  |  | The methodology targets low-income households or communities: the LDC and SIDS thresholds apply (Section 7.6.4) |
| `methodology_analysis_reference` | string |  |  | Methodology-level analysis or TMC-1 classification: reference in the methodology (Sections 5.3.4.c and 5.4.1.b.iii) |
| `methodology_publication_date` | date |  |  | Methodology-level analysis or TMC-1 classification: publication date of the methodology |
| `methodology_validity_years` | number |  |  | Methodology-level analysis or TMC-1 classification: validity period (years) - leave empty for three |
| `methodology_f` | number |  |  | Methodology-level analysis: Common Practice Factor F of the methodology (fraction) |
| `methodology_f_max` | number |  |  | Methodology-level analysis: Common Practice Threshold F_max of the methodology (fraction) |
| `activity_within_methodology_scope` | yesno |  |  | Methodology-level analysis or TMC-1 classification: the activity falls within its scope, including the area |
| `activity_scale` | enum:TOOL06_SCALE |  |  | Deemed additionality: scale of the activity (Section 5.4.1.a) |
| `common_practice_factor` | number |  | yes | Common Practice Factor F = P_sim / P_all - Eq. 1 |
| `common_practice_threshold` | number |  | yes | Common Practice Threshold F_max |
| `threshold_basis` | string |  | yes | Basis of the threshold |
| `data_age_years` | number |  | yes | Age of the data at submission for validation (years) |
| `check_data_age` | string |  | yes | Check: age of the data |
| `validity_end_date` | date |  | yes | End of the validity period of the methodology-level analysis or classification |
| `common_practice` | string |  | yes | The activity is common practice (F at or above F_max) |
| `conclusion` | string |  | yes | Conclusion of the common practice analysis |
| `check_common_practice` | string |  | yes | Check: not common practice |
| `calculation_valid` | string |  | yes | Calculation valid (no blocking errors) |
| `calculation_errors` | string [] |  | yes | Calculation errors (blocking) |
| `calculation_warnings` | string [] |  | yes | Calculation warnings (for VVB attention) |
| `calculation_notes` | string [] |  | yes | Calculation notes (adjustments applied) |
| `tool_version` | string |  | yes | Tool and calculator version |

## RECH Applicability Conditions

Key `applicability` · Sub-schema

Declarations and evidence for the applicability conditions of Section 3.2. Numerical conditions (thermal efficiency, useful energy output) are checked per activity scenario.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `technology_tested_to_standard` | yesno | yes |  | Activity cookstove models are tested for thermal efficiency to ISO 19867-1, an equivalent national standard or the WBT protocol; three samples per model for artisanal stoves (3.2.1.1) |
| `no_individual_participants` | yesno | yes |  | Individual households and institutions do not act as activity participants (3.2.3.1) |
| `baseline_displacement_mechanism` | text | yes |  | Mechanisms to encourage displacement of baseline technologies and how stove stacking is captured by the P-KPT (3.2.4.1) |
| `new_biomass_feedstock` | yesno |  |  | The activity introduces a new solid biomass feedstock (3.2.5.2) |
| `biomass_feedstock_compliance` | text |  |  | Compliance with the biomass requirements of the Community Services Activity Requirements (3.2.5.2) |
| `double_counting_measures_in_place` | yesno | yes |  | Measures for the avoidance of double counting are in place (3.2.7.1) |
| `distribution_method` | text | yes |  | Distribution method (3.2.7.1.a) |
| `unique_identification_system` | text | yes |  | Unique identification of devices and tracking database (3.2.7.1.b; ICS 19) |
| `ownership_assertions_reference` | string |  |  | Written assertions of ownership rights to participants, manufacturers and retailers (ICS 2) |
| `end_user_notification_system` | text | yes |  | System for end-user informed consent and carbon title waiver (3.2.7.1.d; ICS 18) |
| `overlap_assessment_summary` | text | yes |  | Overlap assessment against Gold Standard, Verra, UNFCCC and national registries (ICS 3) |
| `overlap_with_safe_water_supply` | yesno |  |  | Overlap with a safe water supply intervention in the same area or households (3.2.7.2) |
| `safe_water_overlap_measures` | yesno |  |  | Measures preventing double counting with the safe water supply intervention are in place |
| `overlap_with_jurisdictional_redd` | yesno |  |  | The host country J-REDD+ baseline explicitly accounts for subsistence household fuelwood (3.2.7.3) |
| `redd_overlap_resolved` | yesno |  |  | Accounting exclusion or attribution agreement obtained for the J-REDD+ overlap |
| `redd_declaration_reference` | string |  |  | Declaration of Non-Overlap or supporting documentation (3.2.7.3) |
| `iap_not_worsened` | yesno | yes |  | Indoor air pollution (PM2.5 and CO) is not worsened compared to the baseline (3.2.8) |
| `iap_evidence` | text | yes |  | Indoor air pollution evidence (ICS 4) |
| `gs4gg_requirements_met` | yesno | yes |  | The activity adheres to the GS4GG Principles & Requirements, Safeguarding Principles & Requirements and Community Services Activity Requirements (3.2.9.1) |
| `regulatory_compliance` | yesno | yes |  | The activity does not undermine or conflict with national, sub-national or local regulations (3.2.9.2) |
| `regulatory_framework_summary` | text | yes |  | Regulatory framework analysis (ICS 5) |
| `monitoring_data_access_established` | yesno | yes |  | Access to all required monitoring data and supporting documentation is established (3.2.9.4) |
| `applicability_conditions_met` | string |  | yes | Applicability conditions met (declared conditions and automatic checks) |

## RECH Additionality

Key `additionality` · Sub-schema

Demonstration of additionality (Section 6): approach selection, regulatory surplus, host country eligibility, lock-in risk, investment or barrier analysis and common practice.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `additionality_approach` | enum:ADDITIONALITY_APPROACH | yes |  | Additionality approach (6.2.1) |
| `positive_list_location` | enum:POSITIVE_LIST_LOCATION |  |  | Positive list criterion 1: geographic location and socio-economic context (Annex 4, Table A.4.1) |
| `no_government_subsidy_programme` | yesno |  |  | Positive list criterion 3: the target population is not the recipient of an active, comprehensively funded government clean cooking subsidy programme |
| `regulatory_surplus_demonstrated` | yesno | yes |  | Regulatory surplus demonstrated (6.3) |
| `regulatory_surplus_evidence` | text | yes |  | Regulatory surplus analysis and evidence, including any de facto non-enforcement exemption (6.3.2; not available in high-income countries) |
| `not_on_host_country_negative_list` | yesno | yes |  | The activity type is not excluded by the host country from carbon market mechanisms (6.3.5) |
| `article6_compliance_route` | enum:ARTICLE6_COMPLIANCE | yes |  | Demonstration of compliance with host country eligibility (6.3.6) |
| `article6_evidence` | string |  |  | Citation or document reference for host country eligibility |
| `lock_in_basis` | enum:LOCK_IN_BASIS | yes |  | Lock-in risk analysis basis (6.4) |
| `lock_in_aligned_with_host_strategy` | yesno |  |  | The activity aligns with the host country sustainable energy strategies (6.4.2.a) |
| `lock_in_fossil_transitional_fuel` | yesno |  |  | The host country LT-LEDS or NDC explicitly identifies the fossil fuel as a necessary transitional fuel (6.4.3.3.a) |
| `lock_in_fossil_existing_infrastructure` | yesno |  |  | The activity relies only on existing infrastructure (6.4.3.3.b) |
| `lock_in_assessment_passed` | yesno |  |  | Full lock-in risk assessment passed (6.4.4) |
| `lock_in_evidence` | text |  |  | Lock-in risk evidence |
| `financial_analysis_type` | enum:FINANCIAL_ANALYSIS |  |  | Investment / barrier analysis (6.5, 6.6) |
| `investment_analysis_passed` | yesno |  |  | Investment analysis: not financially viable without carbon revenues and viable with them (6.5.3) |
| `investment_analysis_summary` | text |  |  | Investment analysis summary and reference |
| `barrier_analysis_passed` | yesno |  |  | Barrier analysis: at least one barrier substantiated with verifiable evidence (6.6.1) |
| `barrier_analysis_summary` | text |  |  | Barrier analysis summary and reference |
| `common_practice` | ref:tool06 | yes |  | Common practice analysis (6.7) - GS4GG Tool 06. RECH prescribes the stock-based approach, a count-based indicator, data not older than five years and a threshold of 25% |
| `check_common_practice` | string |  | yes | Check: common practice (GS4GG Tool 06, F below 25%) |
| `check_lock_in_risk` | string |  | yes | Check: lock-in risk |
| `check_positive_list` | string |  | yes | Check: positive list criteria |
| `additionality_demonstrated` | string |  | yes | Additionality demonstrated |

## RECH Ex-ante Forecast Row

Key `forecast_row` · Sub-schema

Ex-ante forecast of one scenario pair for one vintage year.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `year` | integer | yes |  | Vintage year |
| `technology_days` | number | yes |  | Expected technology-days N_b,p,y (days) |
| `usage_rate` | number | yes |  | Expected cumulative usage rate U_p,y (fraction between 0 and 1) |
| `units_disseminated` | number | yes |  | Units disseminated in the year N_disseminated,y |
| `units_prior_amortizing` | number |  |  | Units of earlier years still being amortized (amortized pathway only) |
| `be_unc_t` | number |  | yes | Uncertainty-adjusted baseline emissions (tCO2e) |
| `ae_t` | number |  | yes | Activity emissions (tCO2e) |
| `le_embodied_t` | number |  | yes | Embodied emissions leakage (tCO2e) |

## RECH Usage Survey Cohort

Key `usage_cohort` · Sub-schema

Usage survey result for one age cohort of activity technologies (ICS 22; Section 14.5.4).

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `cohort_label` | string | yes |  | Age cohort (e.g. age 0-1 year) |
| `vintage_year` | integer |  |  | Vintage year the survey applies to - leave empty if the report covers one year or the survey applies to all years |
| `units_operational` | number | yes |  | Units of this age cohort credited in the monitoring period (weighting basis) |
| `sample_size` | integer | yes |  | Usage survey sample size for this cohort (minimum 50 households per age group) |
| `usage_rate` | number | yes |  | Usage rate of the cohort (fraction between 0 and 1); enter 0 for a data gap (14.4.4) |
| `cohort_weight` | number |  | yes | Cohort weight |

## RECH Monitoring Data by Vintage Year

Key `pair_year` · Sub-schema

Monitored data and results of one scenario pair for one vintage (calendar year) of the monitoring period.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `year` | integer | yes |  | Vintage year |
| `technology_days_direct` | number |  |  | Technology-days N_b,p,y of the year from the activity database (days) - direct source |
| `units_disseminated` | number |  |  | New activity units disseminated in the year N_disseminated,y |
| `units_prior_amortizing` | number |  |  | Units of earlier years whose embodied emissions are still being amortized in this crediting period (amortized pathway) |
| `ae_non_activity_devices_t` | number |  |  | Baseline-fuel equivalent emissions of non-activity improved devices added to activity emissions (tCO2e) - 8.2.2.4.b |
| `technology_days` | number |  | yes | Technology-days N_b,p,y applied (days) |
| `usage_rate_mean` | number |  | yes | Usage rate: weighted mean |
| `usage_rate_relative_precision` | number |  | yes | Usage rate: relative precision at 90% confidence |
| `usage_rate_precision_met` | string |  | yes | Usage rate: 90/10 precision met |
| `usage_rate_applied` | number |  | yes | Usage rate U_p,y applied |
| `be_unadj_t` | number |  | yes | Unadjusted baseline emissions (tCO2e) - Eq. 1 |
| `be_unc_t` | number |  | yes | Uncertainty-adjusted baseline emissions (tCO2e) - Eq. 8 |
| `be_t` | number |  | yes | Crediting baseline emissions (tCO2e) - Eq. 9 to Eq. 11 |
| `ae_unadj_t` | number |  | yes | Unadjusted activity emissions (tCO2e) - Eq. 13 |
| `ae_t` | number |  | yes | Activity emissions (tCO2e) - Eq. 16 |
| `le_embodied_t` | number |  | yes | Embodied emissions leakage (tCO2e) - Eq. 18 / Eq. 19 |
| `he_ind` | number |  | yes | Hawthorne effect index applied to this pair |

## RECH Scenario Pair

Key `scenario_pair` · Sub-schema

A baseline scenario b / activity scenario p pair (Sections 7.3.1 and 8.1). The same structure is used in the design document (with the ex-ante forecast) and in the monitoring report (with the monitored data, Section 14.3), so that the registered parameters are carried over to each monitoring report.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `pair_name` | string | yes |  | Scenario pair name (b, p) |
| `baseline` | ref:baseline_scenario | yes |  | Baseline scenario b (parameters fixed ex-ante; fNRB if updated biennially) |
| `activity` | ref:activity_scenario | yes |  | Activity scenario p (design: expected consumption; monitoring: latest P-KPT results, ICS 21) |
| `dsmart_application` | enum:DSMART_APPLICATION | yes |  | Tool 07 D-SMART application for this pair |
| `precision_metric` | enum:PRECISION_METRIC |  |  | Total on which the 90/10 rule of the KPTs is evaluated (all fuels of a scenario together) |
| `usage_monitoring_level` | enum:USAGE_LEVEL | yes |  | Usage monitoring level (design: planned; monitoring: achieved) - ICS 22 |
| `days_of_use_per_year` | number |  |  | Days of use per year, only if the technology is used for part of the year (for example a heating season of 240 days); leave empty for 365. No technology-days are counted outside the use period, and the season table of a KPT adds up to this number. Needs the justification below and the explicit approval of the VVB |
| `days_of_use_justification` | text |  |  | Days of use below 365: the period of use and its source, and how days outside it are kept out of the technology-days |
| `forecast` | ref:forecast_row [] |  |  | DESIGN - Ex-ante forecast by vintage year |
| `p_kpt_date` | date |  |  | MONITORING - Date of the P-KPT data collection (results valid for a maximum of two years, ICS 21) |
| `dsmart` | ref:dsmart |  |  | MONITORING - Tool 07 D-SMART data |
| `technology_days_source` | enum:TECHNOLOGY_DAYS_SOURCE |  |  | MONITORING - Source of technology-days N_b,p,y (ICS 19): entered per vintage year, or computed from the batches |
| `batches` | ref:batch [] |  |  | MONITORING - Commissioning batches of the activity database - batches source |
| `monitoring_years` | ref:pair_year [] |  |  | MONITORING - Data and results by vintage year: one row per calendar year of the monitoring period |
| `usage_source` | enum:USAGE_SOURCE |  |  | MONITORING - Source of the usage rate U_p,y (ICS 22) |
| `usage_cohorts` | ref:usage_cohort [] |  |  | MONITORING - Usage survey results by age cohort (and by vintage year, if the report covers several) |
| `stove_stacking_summary` | text |  |  | MONITORING - Presence of stove stacking: usage of baseline and other non-activity devices (ICS 23) |
| `observed_household_size` | number |  |  | MONITORING - Consistency check: observed average household size of activity households (7.3.2.1.a) |
| `baseline_redefined` | yesno |  |  | MONITORING - The baseline scenario has been redefined via a new Baseline KPT and survey following a deviation above 20% (7.3.2.3.c) |
| `final_issuance_true_up` | yesno |  |  | MONITORING - Final issuance before the end of the first crediting period: apply the true-up in the last vintage of this report (9.2.3.2) |
| `cumulative_units_disseminated` | number |  |  | MONITORING - True-up: cumulative units disseminated in the first crediting period |
| `embodied_deducted_previously_t` | number |  |  | MONITORING - True-up: embodied emissions already deducted in previous monitoring reports (tCO2e) |
| `household_size_deviation` | number |  | yes | Consistency check: household size deviation (fraction) |
| `household_size_adjustment_factor` | number |  | yes | Consistency check: factor applied to the baseline consumption of every fuel for the smaller observed household size |
| `material_discrepancy` | string |  | yes | Consistency check: material discrepancy found |
| `technology_days` | number |  | yes | Technology-days applied, total of the monitoring period (days) |
| `be_unadj_t` | number |  | yes | Unadjusted baseline emissions, total of the monitoring period (tCO2e) - Eq. 1 |
| `be_unc_t` | number |  | yes | Uncertainty-adjusted baseline emissions, total of the monitoring period (tCO2e) - Eq. 8 |
| `be_t` | number |  | yes | Crediting baseline emissions, total of the monitoring period (tCO2e) - Eq. 9 to Eq. 11 |
| `ae_unadj_t` | number |  | yes | Unadjusted activity emissions, total of the monitoring period (tCO2e) - Eq. 13 |
| `ae_t` | number |  | yes | Activity emissions, total of the monitoring period (tCO2e) - Eq. 16 |
| `le_embodied_t` | number |  | yes | Embodied emissions leakage, total of the monitoring period (tCO2e) - Eq. 18 / Eq. 19 |

## RECH Vintage Year: DAF and Results

Key `annual_parameter` · Sub-schema

One vintage (calendar year) of a design document or monitoring report: the Downward Adjustment Factor sourced from GS4GG Methodology Tool 05 (ICS 25) and the resulting emission reductions, reported in the sequence required by Section 7.7.1.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `year` | integer | yes |  | Vintage year (one row per calendar year covered) |
| `daf` | number |  |  | Downward Adjustment Factor DAF_NetZero,y (fraction between 0 and 1). Leave empty: the value of GS4GG Tool 05 for the host country and the year is applied (Table 3, 2026 to 2030). Enter a value only for a year the tool has no value for, or a value above the tool value, with its source below |
| `daf_source` | string |  |  | Source of a value entered above (version of GS4GG Tool 05 and table) |
| `daf_tool05` | number |  | yes | Value of GS4GG Tool 05 V1.0 for the host country and the year: default of Table 3, or the Absolute DAF Floor for a country not in the table (fraction) |
| `daf_applied` | number |  | yes | Downward Adjustment Factor applied (fraction) |
| `daf_basis` | string |  | yes | Basis of the Downward Adjustment Factor applied |
| `be_unadj_t` | number |  | yes | Unadjusted baseline emissions BE_unadj,y (tCO2e) - Eq. 1 |
| `be_unc_t` | number |  | yes | Uncertainty-adjusted baseline emissions BE_unc,y (tCO2e) - Eq. 8 |
| `be_adj_t` | number |  | yes | Downward adjusted baseline emissions BE_adj,y (tCO2e) - Eq. 9 |
| `bau_t` | number |  | yes | Conservative business-as-usual emissions BAU_y (tCO2e) - Eq. 10 |
| `be_t` | number |  | yes | Crediting baseline emissions BE_y (tCO2e) - Eq. 11 |
| `delta_t` | number |  | yes | Emissions excluded by the ambition adjustment (tCO2e) - Eq. 12 |
| `ae_unadj_t` | number |  | yes | Unadjusted activity emissions AE_unadj,y (tCO2e) - Eq. 13 |
| `ae_t` | number |  | yes | Activity emissions AE_y (tCO2e) - Eq. 16 |
| `he_ind` | number |  | yes | Hawthorne effect index HE_ind |
| `le_embodied_t` | number |  | yes | Embodied emissions leakage (tCO2e) - Eq. 18 / Eq. 19 |
| `le_market_t` | number |  | yes | Market and behavioural leakage (tCO2e) - Eq. 20 / Eq. 21 |
| `le_t` | number |  | yes | Total leakage LE_y (tCO2e) - Eq. 17 |
| `er_t` | number |  | yes | Net emission reductions ER_y (tCO2e) - Eq. 22 |
| `period_days` | number |  | yes | MONITORING - days of the monitoring period in this vintage |
| `er_issuable` | integer |  | yes | MONITORING - issuable emission reductions of the vintage (whole tCO2e, rounded down; zero while errors remain) |

## RECH Market Leakage Source

Key `leakage_source` · Sub-schema

An individually assessed market or behavioural leakage source (Section 9.3.2.3, Eq. 21).

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `source_description` | string | yes |  | Leakage source |
| `leakage_t` | number | yes |  | Quantified leakage LE_source,y (tCO2e) |
| `vintage_year` | integer |  |  | Vintage year of the leakage - required when the document covers several vintages |
| `evidence` | string |  |  | Evidence and leakage investigation survey reference |

## RECH Key Information

Key `pdd_information` · Sub-schema

Key information of the activity: identification, host country, scale, dates and boundary (Table 1 and Section 5.1).

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `document_type` | enum:DOCUMENT_TYPE | yes |  | Document type |
| `activity_title` | string | yes |  | Title of the activity |
| `gs_id` | string |  |  | Gold Standard ID (if assigned) |
| `poa_gs_id` | string |  |  | Gold Standard ID of the Programme of Activities (VPA only) |
| `pdd_version` | string | yes |  | Version of the design document |
| `pdd_date` | date | yes |  | Date of the design document |
| `activity_developer` | string | yes |  | Activity developer or Coordinating/Managing Entity |
| `host_country` | enum:HOST_COUNTRY | yes |  | Host country (the Downward Adjustment Factor of GS4GG Tool 05 is taken for this country) |
| `host_country_other` | string |  |  | Name of the host country, if it is not in the list |
| `host_country_ssa_or_ldc` | yesno | yes |  | Host country is in Sub-Saharan Africa or is a Least Developed Country (eligibility for WCCF 6:1, ICS 17) |
| `activity_summary` | text | yes |  | Activity summary (Table 1) |
| `activity_scale` | enum:SCALE | yes |  | Activity scale (Table 1) |
| `activity_start_date` | date |  |  | Activity start date (implementation of the first unit) |
| `design_certification_submission_date` | date | yes |  | Date of submission for design certification |
| `crediting_period_number` | integer | yes |  | Crediting period number (1, 2 or 3) |
| `crediting_period_start` | date | yes |  | Crediting period start date |
| `crediting_period_end` | date | yes |  | Crediting period end date (maximum five years) |
| `activity_boundary` | text | yes |  | Activity boundary: physical boundary, target area, fuel production and collection area (Section 5.1) |

## RECH Hawthorne Effect and Market Leakage Options

Key `adjustment_options` · Sub-schema

Options selected for the Hawthorne effect adjustment (10.1.2.3, ICS 26) and for market and behavioural leakage (9.3, ICS 24). Declared in the design document and carried over to each monitoring report.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `hawthorne_option` | enum:HAWTHORNE_OPTION | yes |  | Hawthorne effect adjustment option (10.1.2.3; ICS 26) |
| `hawthorne_ptc_normal` | number |  |  | PTC_m: cooking events per day over a normal unobserved 30-day period (Option 2, Eq. 24) |
| `hawthorne_ptc_kpt` | number |  |  | PTC_KPT: cooking events per day during the P-KPT observation period (Option 2, Eq. 24) |
| `hawthorne_continuous_sample_representative` | yesno |  |  | Option 3: continuous monitoring covers a statistically representative sample meeting the 90/10 rule |
| `hawthorne_continuous_overlaps_kpt` | yesno |  |  | Option 3: continuous monitoring is contiguous to and overlapping with the P-KPT measurement period |
| `hawthorne_entirely_continuous` | yesno |  |  | Option 3: the activity relies entirely on continuous monitoring for crediting |
| `market_leakage_option` | enum:MARKET_LEAKAGE_OPTION | yes |  | Market and behavioural leakage option (9.3.2; ICS 24) |
| `market_leakage_condition_1` | yesno |  |  | Option 1, condition 1: transfer and reuse of baseline equipment outside the boundary is demonstrably negligible |
| `market_leakage_condition_2` | yesno |  |  | Option 1, condition 2: the P-KPT captures all relevant end-user fuel consumption including stove stacking |
| `market_leakage_justification` | text |  |  | Justification and evidence for the selected market leakage option |
| `market_leakage_sources` | ref:leakage_source [] |  |  | Option 3: quantified leakage sources |

## RECH Monitoring Plan and Supporting Information

Key `design_plan` · Sub-schema

Monitoring and sampling plan (Section 14), reversal risk (Sections 12 and 15), crediting period renewal (Section 17) and supporting information of the design document.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `monitoring_plan` | text | yes |  | Monitoring plan: data collection, recording, analysis and archiving (14.1.1) |
| `sampling_plan` | text | yes |  | Sampling plan for B-KPT, P-KPT and usage surveys (14.5) |
| `kpt_protocol` | string | yes |  | KPT protocol applied and any justified deviation (Annex 2, A2.2) |
| `seasonality_and_space_heating` | text | yes |  | How seasonal variation and space heating are accounted for (14.1.5) |
| `qa_qc_procedures` | text | yes |  | QA/QC and data management procedures (14.4) |
| `reversal_risk_statement` | text |  |  | Reversal risk: "No Control" exemption and dynamic baseline management (Sections 12 and 15) |
| `renewal_baseline_reassessed` | yesno |  |  | Crediting period renewal: baseline scenario and baseline fuel consumption reassessed (17.2, 17.3) |
| `renewal_fnrb_updated` | yesno |  |  | Crediting period renewal: fNRB updated with the latest approved tool (17.3.6) |
| `renewal_regulatory_analysis_updated` | yesno |  |  | Crediting period renewal: regulatory surplus analysis updated (17.4.1) |
| `renewal_ongoing_financial_need` | yesno |  |  | Crediting period renewal: ongoing financial need demonstrated, or positive list exemption applies (6.8) |
| `sdg_contributions` | text |  |  | Sustainable Development Goal contributions (SDG 13 and others) |
| `stakeholder_consultation_summary` | text |  |  | Stakeholder consultation summary |
| `supporting_documents` | string [] |  |  | Supporting documents (URLs, IPFS identifiers or document references) |

## RECH v5.0 Project Design Document

Key `pdd` · Verifiable Credential

Design document (PDD or VPA-DD) of an activity applying Gold Standard RECH V5.0 (GS4GG PAA M400-08): applicability, additionality, baseline determination and ex-ante estimation.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `document_title` | string |  | yes | Document title |
| `key_information` | ref:pdd_information | yes |  | Key information |
| `applicability` | ref:applicability | yes |  | Applicability conditions (Section 3.2) |
| `additionality` | ref:additionality | yes |  | Demonstration of additionality (Section 6) |
| `scenario_pairs` | ref:scenario_pair [] | yes |  | Baseline / activity scenario pairs |
| `annual_parameters` | ref:annual_parameter [] | yes |  | Vintage years of the ex-ante estimate: Downward Adjustment Factor (ICS 25) and results |
| `adjustment_options` | ref:adjustment_options | yes |  | Hawthorne effect (ICS 26) and market leakage (ICS 24) options |
| `monitoring_and_other` | ref:design_plan | yes |  | Monitoring plan, crediting period renewal and supporting information |
| `ex_ante_total_er_t` | number |  | yes | Total ex-ante emission reductions over the forecast (tCO2e) |
| `ex_ante_average_annual_er_t` | number |  | yes | Average annual ex-ante emission reductions (tCO2e per year) |
| `design_assessment_passed` | string |  | yes | Automatic design assessment passed (applicability, additionality and calculation) |
| `calculation_valid` | string |  | yes | Calculation valid (no blocking errors) |
| `calculation_errors` | string [] |  | yes | Calculation errors (blocking) |
| `calculation_warnings` | string [] |  | yes | Calculation warnings (for VVB attention) |
| `calculation_notes` | string [] |  | yes | Calculation notes (adjustments applied) |
| `vvb_special_approvals` | string [] |  | yes | Requests that need the explicit approval of the VVB (space heating above the cap; use period shorter than the year) |
| `methodology_version` | string |  | yes | Methodology and calculator version |

## RECH Monitoring Report Information

Key `report_information` · Sub-schema

Identification of the monitoring report and its monitoring period, which may cover several calendar-year vintages.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `activity_title` | string | yes |  | Title of the activity |
| `gs_id` | string | yes |  | Gold Standard ID |
| `monitoring_report_version` | string | yes |  | Version of the monitoring report |
| `monitoring_period_start` | date | yes |  | Monitoring period start date (inclusive) |
| `monitoring_period_end` | date | yes |  | Monitoring period end date (inclusive). The period may cover several calendar years; results are calculated per vintage |
| `host_country` | enum:HOST_COUNTRY | yes |  | Host country (the Downward Adjustment Factor of GS4GG Tool 05 is taken for this country) |
| `host_country_other` | string |  |  | Name of the host country, if it is not in the list |
| `host_country_ssa_or_ldc` | yesno | yes |  | Host country is in Sub-Saharan Africa or is a Least Developed Country (ICS 17) |
| `activity_scale` | enum:SCALE | yes |  | Activity scale |
| `crediting_period_number` | integer |  |  | Crediting period number (1, 2 or 3) |
| `design_document_id` | string |  | yes | Registered design document (identifier, set by the calculation from the design document the report was added to) |

## RECH Monitoring Quality Assurance and Evidence

Key `report_quality` · Sub-schema

End-user notification (ICS 18), QA/QC summary and data gaps (Section 14.4) and supporting documents of the monitoring report.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `end_user_notification_evidence` | string |  |  | Evidence of notification to end-users and carbon title waiver (ICS 18) |
| `qa_qc_summary` | text |  |  | QA/QC summary: enumerator training, scale calibration checks, data validation (14.4) |
| `data_gaps_and_corrective_actions` | text |  |  | Data gaps and conservative corrective actions applied (14.4.4) |
| `supporting_documents` | string [] |  |  | Supporting documents (URLs, IPFS identifiers or document references) |

## RECH v5.0 Monitoring Report

Key `monitoring_report` · Verifiable Credential

Monitoring report of an activity applying Gold Standard RECH V5.0. The calculation block quantifies baseline, activity and leakage emissions and net emission reductions (Eq. 1 to Eq. 24).

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `document_title` | string |  | yes | Document title |
| `report_information` | ref:report_information | yes |  | Monitoring report information |
| `vintages` | ref:annual_parameter [] | yes |  | Vintage years: Downward Adjustment Factor (ICS 25) and results |
| `adjustment_options` | ref:adjustment_options | yes |  | Hawthorne effect (ICS 26) and market leakage (ICS 24) options (pre-filled from the registered design document) |
| `scenario_pairs` | ref:scenario_pair [] | yes |  | Baseline / activity scenario pairs (pre-filled from the registered design document) |
| `quality_and_evidence` | ref:report_quality |  |  | Quality assurance, data gaps and supporting evidence |
| `vintage_years` | string |  | yes | Vintage years covered |
| `monitoring_period_days` | number |  | yes | Days in the monitoring period |
| `be_unadj_y` | number |  | yes | Unadjusted baseline emissions BE_unadj,y, total of the monitoring period (tCO2e) - Eq. 1 |
| `be_unc_y` | number |  | yes | Uncertainty-adjusted baseline emissions BE_unc,y, total of the monitoring period (tCO2e) - Eq. 8 |
| `be_adj_y` | number |  | yes | Downward adjusted baseline emissions BE_adj,y, total of the monitoring period (tCO2e) - Eq. 9 |
| `bau_y` | number |  | yes | Conservative business-as-usual emissions BAU_y, total of the monitoring period (tCO2e) - Eq. 10 |
| `be_y` | number |  | yes | Crediting baseline emissions BE_y, total of the monitoring period (tCO2e) - Eq. 11 |
| `delta_y` | number |  | yes | Emissions excluded from crediting by the ambition adjustment, total (tCO2e) - Eq. 12 |
| `ae_unadj_y` | number |  | yes | Unadjusted activity emissions AE_unadj,y, total of the monitoring period (tCO2e) - Eq. 13 |
| `ae_y` | number |  | yes | Activity emissions AE_y, total of the monitoring period (tCO2e) - Eq. 16 |
| `le_embodied_y` | number |  | yes | Embodied emissions leakage LE_Embodied,y, total of the monitoring period (tCO2e) - Eq. 18 / Eq. 19 |
| `le_market_y` | number |  | yes | Market and behavioural leakage LE_Market,y, total of the monitoring period (tCO2e) - Eq. 20 / Eq. 21 |
| `le_y` | number |  | yes | Total leakage emissions LE_y, total of the monitoring period (tCO2e) - Eq. 17 |
| `he_ind` | number |  | yes | Hawthorne effect index HE_ind applied (effective, over the monitoring period) |
| `er_y` | number |  | yes | Net emission reductions ER_y, total of the monitoring period (tCO2e) - Eq. 22 |
| `er_y_issuable` | integer |  | yes | Issuable emission reductions, sum of the vintages (whole tCO2e per vintage, rounded down; zero while errors remain) |
| `calculation_valid` | string |  | yes | Calculation valid (no blocking errors) |
| `calculation_errors` | string [] |  | yes | Calculation errors (blocking) |
| `calculation_warnings` | string [] |  | yes | Calculation warnings (for VVB attention) |
| `calculation_notes` | string [] |  | yes | Calculation notes (adjustments applied) |
| `vvb_special_approvals` | string [] |  | yes | Requests that need the explicit approval of the VVB (space heating above the cap; use period shorter than the year) |
| `methodology_version` | string |  | yes | Methodology and calculator version |

## VVB Registration

Key `vvb_account` · Verifiable Credential

Registration of a Validation and Verification Body.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `organization_name` | string | yes |  | Organisation name |
| `contact_name` | string | yes |  | Contact person |
| `contact_email` | string | yes |  | Contact e-mail |
| `accreditation_reference` | string | yes |  | Gold Standard approval / accreditation reference |
| `sectoral_scopes` | string |  |  | Approved sectoral scopes |
| `website` | string |  |  | Website |

## RECH v5.0 Issuance (Vintage)

Key `issuance_request` · Verifiable Credential

Issuance of one vintage of an approved and verified monitoring report. The quantity is the issuable emission reductions calculated for that vintage in the monitoring report. The record is signed by the Standard and published when the issuance is accepted.

| Field | Type | Required | Output | Label |
|---|---|---|---|---|
| `vintage_year` | integer | yes |  | Vintage year to issue (a vintage of the monitoring report that has not been issued yet) |
| `issuance_comment` | string |  |  | Comment |
| `gs_id` | string |  | yes | Gold Standard ID of the activity |
| `activity_title` | string |  | yes | Title of the activity |
| `monitoring_period_start` | date |  | yes | Start of the monitoring period within the vintage |
| `monitoring_period_end` | date |  | yes | End of the monitoring period within the vintage |
| `issued_quantity` | integer |  | yes | GSVERs issued (tCO2e) - issuable emission reductions of the vintage |

