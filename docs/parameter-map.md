# Parameter map

Field names are written `schema.field`; schema keys are listed in [data-dictionary.md](data-dictionary.md).

## RECH V5.0 - data and parameters (Section 14.2 and 14.3)

| Parameter | Description | Schema fields |
|---|---|---|
| ICS 1 | Activity technology description and thermal efficiency | `activity_scenario.technology_type`<br>`activity_scenario.technology_description`<br>`activity_scenario.efficiency_class`<br>`activity_scenario.thermal_efficiency_pct`<br>`activity_scenario.efficiency_test_reference`<br>`activity_scenario.useful_energy_output_kw`<br>`applicability.technology_tested_to_standard` |
| ICS 2 | Avoidance of double counting among activity participants | `applicability.double_counting_measures_in_place`<br>`applicability.ownership_assertions_reference`<br>`applicability.distribution_method` |
| ICS 3 | Avoidance of double counting with other mitigation actions | `applicability.overlap_assessment_summary`<br>`applicability.overlap_with_safe_water_supply`<br>`applicability.safe_water_overlap_measures`<br>`applicability.overlap_with_jurisdictional_redd`<br>`applicability.redd_overlap_resolved`<br>`applicability.redd_declaration_reference` |
| ICS 4 | Indoor air pollution assessment | `applicability.iap_not_worsened`<br>`applicability.iap_evidence` |
| ICS 5 | Regulatory framework analysis | `applicability.regulatory_compliance`<br>`applicability.regulatory_framework_summary`<br>`additionality.regulatory_surplus_evidence` |
| ICS 6 | Expected technical life of the activity technology | `activity_scenario.technical_lifetime_years`<br>`activity_scenario.technical_lifetime_evidence`<br>`activity_scenario.replacement_measures_documented` |
| ICS 7 | Baseline Scenario Survey results | `baseline_scenario.baseline_description`<br>`baseline_scenario.target_population`<br>`baseline_scenario.baseline_survey_sample_size`<br>`baseline_scenario.baseline_survey_minimum_sample` |
| ICS 8 | EF_b,f,CO2 - baseline CO2 emission factor | `fuel_line.ef_co2_t_per_tj`<br>`fuel_line.parameter_source`<br>`fuel_line.charcoal_ef_basis` |
| ICS 9 | EF_b,f,non-CO2 - baseline non-CO2 emission factor | `fuel_line.ef_non_co2_t_per_tj`<br>`baseline_scenario.omit_non_co2` |
| ICS 10 | EF_p,f,CO2 - activity CO2 emission factor | `fuel_line.ef_co2_t_per_tj`<br>`fuel_line.parameter_justification` |
| ICS 11 | EF_p,f,non-CO2 - activity non-CO2 emission factor | `fuel_line.ef_non_co2_t_per_tj` |
| ICS 12 | NCV_b,fuel - net calorific value of the baseline fuel | `fuel_line.ncv_tj_per_t` |
| ICS 13 | NCV_p,fuel - net calorific value of the activity fuel | `fuel_line.ncv_tj_per_t` |
| ICS 14 | HN_b - individuals per household in the baseline scenario | `baseline_scenario.household_size`<br>`baseline_scenario.household_size_source` |
| ICS 15 | P_b,mean - baseline fuel consumption; P_CAP - methodological cap | `baseline_scenario.baseline_option`<br>`fuel_line.p_mean_kg_day`<br>`baseline_scenario.kpt_household_records`<br>`baseline_scenario.kpt_sample_size`<br>`baseline_scenario.cap_category_applied`<br>`baseline_scenario.threshold_justification`<br>`baseline_scenario.cap_t_per_capita_yr` |
| ICS 16 | P_MSL,capita - Minimum Service Level | `baseline_scenario.msl_per_capita_t_yr`<br>`baseline_scenario.p_msl_hh_kg_day`<br>`baseline_scenario.suppressed_demand_evidence` |
| ICS 17 | WCCF - wood-to-charcoal conversion factor | `fuel_line.charcoal_ef_basis`<br>`report_information.host_country_ssa_or_ldc`<br>`pdd_information.host_country_ssa_or_ldc` |
| ICS 18 | Notification to end-users | `applicability.end_user_notification_system`<br>`report_quality.end_user_notification_evidence` |
| ICS 19 | N_b,p,y - activity technology-days | `scenario_pair.technology_days_source`<br>`pair_year.technology_days_direct`<br>`scenario_pair.batches`<br>`scenario_pair.technology_days`<br>`applicability.unique_identification_system` |
| ICS 20 | fNRB,b,y - fraction of non-renewable biomass | `baseline_scenario.fnrb`<br>`baseline_scenario.fnrb_source`<br>`baseline_scenario.fnrb_update_frequency` |
| ICS 21 | P_p,mean - activity fuel consumption (P-KPT) | `activity_scenario.fuels`<br>`activity_scenario.kpt_household_records`<br>`fuel_line.p_mean_kg_day`<br>`scenario_pair.p_kpt_date` |
| ICS 22 | U_p,y - cumulative usage rate | `scenario_pair.usage_source`<br>`scenario_pair.usage_monitoring_level`<br>`scenario_pair.usage_cohorts`<br>`pair_year.usage_rate_applied` |
| ICS 23 | Presence of stove stacking | `scenario_pair.stove_stacking_summary`<br>`applicability.baseline_displacement_mechanism` |
| ICS 24 | LE_Market,y - market leakage | `adjustment_options.market_leakage_option`<br>`adjustment_options.market_leakage_justification`<br>`adjustment_options.market_leakage_sources`<br>`monitoring_report.le_market_y` |
| ICS 25 | DAF_NetZero,y - Downward Adjustment Factor, from GS4GG Tool 05 for the host country and the year | `monitoring_report.vintages`<br>`pdd.annual_parameters`<br>`pdd_information.host_country`<br>`report_information.host_country`<br>`annual_parameter.daf`<br>`annual_parameter.daf_source`<br>`annual_parameter.daf_tool05`<br>`annual_parameter.daf_applied`<br>`annual_parameter.daf_basis` |
| ICS 26 | HE_ind / HE_default - Hawthorne effect adjustment factor | `adjustment_options.hawthorne_option`<br>`annual_parameter.he_ind`<br>`monitoring_report.he_ind` |

## Tool 07 D-SMART - data and parameters monitored (Section 11.6)

| Parameter | Description | Schema fields |
|---|---|---|
| D-SMART 1 | P_p,mean - activity fuel consumption from the Project Field Test | `dsmart.project_field_test`<br>`dsmart_fuel.p_mean_kg_day`<br>`dsmart_fuel.p_applied_kg_day` |
| D-SMART 2 | P_b,mean - baseline fuel consumption from the Baseline Field Test | `dsmart.baseline_field_test`<br>`dsmart_fuel.p_mean_kg_day`<br>`dsmart_fuel.p_applied_kg_day` |
| D-SMART 3 | Σ SAM_b and SAM_avg - Standard Adult Meals of the BFT | `dsmart_household.standard_adult_meals`<br>`dsmart_field_test.sum_standard_adult_meals`<br>`dsmart_field_test.sam_per_household_day` |
| D-SMART 4 | Σ SAM_p and SAM_avg,p - Standard Adult Meals of the PFT | `dsmart_household.standard_adult_meals`<br>`dsmart.sam_avg_target_population`<br>`dsmart.sam_avg_p` |
| D-SMART 5 | CE_KPT,p - cooking events per day during the KPT | `dsmart_household.cooking_events`<br>`dsmart.ce_kpt_mean`<br>`dsmart.ce_kpt_applied`<br>`dsmart.er_claim_blocked` |
| D-SMART 6 | CE_p,y - long-term cooking events per day | `dsmart.usage_cohorts`<br>`dsmart.ce_long_term_mean`<br>`dsmart.csm_loss_rate`<br>`dsmart.ce_long_term_applied` |
| D-SMART 7 | HE_ind - Hawthorne effect adjustment factor | `dsmart.he_ind`<br>`dsmart.hawthorne_exemption_applies` |
| D-SMART 8 | Avoidance of double counting among participants | `applicability.ownership_assertions_reference` |
| D-SMART 9 | OR_p,y - ownership rate | `dsmart.ownership_households_visited`<br>`dsmart.ownership_households_stove_present`<br>`dsmart.ownership_rate`<br>`dsmart.ownership_rate_applied` |
| D-SMART 10 | N_b,p,y - activity technology-days | `dsmart.activity_database_reference`<br>`dsmart.activity_database_batches`<br>`dsmart.technology_days` |
| D-SMART 11 | MC_f - moisture content of solid biomass fuel | `dsmart_fuel.moisture_content_pct`<br>`dsmart_fuel.moisture_basis`<br>`dsmart_fuel.moisture_handling`<br>`dsmart_household_fuel.moisture_content_pct` |

