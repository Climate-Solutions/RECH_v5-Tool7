# Test cases built from real projects

The `real-*` files in `Methodology Library/Gold Standard/RECH v5.0/test-fixtures/` are built from public documents of five real Gold Standard cookstove and heating projects. They complement the synthetic `case-*` files: the synthetic cases are designed to reach every calculation path, the real cases show how the methodology and the calculator behave on data as projects actually report them.

**The projects are not named.** Titles, identifiers, developers, product names, localities and document references were replaced by neutral descriptions; identifiers are fictitious (`TEST-R1` to `TEST-R5`). The country and the quantities are the real ones. The purpose is to test the methodology on realistic data, not to say anything about a particular project.

**These cases are not a re-assessment of any project.** The projects were certified under older methodologies (TPDDTEC v1 to v4 and the Simplified Methodology for Efficient Cookstoves). Their documents do not hold everything RECH V5.0 asks for, and the gaps are filled with assumptions. A difference between a result here and the emission reductions a project reported says nothing about the project.

Every value of a case is either reported in a public document, derived from reported values, or an assumption; the tables below say which for the values that matter.

## Where the data come from

Gold Standard had switched off public document downloads from its registry when the cases were built (December 2026). The cases therefore use copies of design documents, monitoring reports and verification reports that developers, credit buyers and researchers publish themselves, and the registry's public metadata for dates, scale and status. No web archive and no site behind a login was used. For most projects only a marketing summary is public, without the numbers of the calculation, which limited the choice.

## The five cases

| Case | Project type | Documents used | What it adds to the synthetic cases |
|---|---|---|---|
| `real-1-india-rural-wood` (design and monitoring) | Rural firewood, two metal stoves per household, India. TPDDTEC v4.0, small scale, stand-alone | Design document and verification report | A complete pair of design and monitoring documents from one project; Baseline KPT that meets 90/10; usage by census; household as the unit with two stoves; positive list for a lower-middle-income country (rural); two vintages |
| `real-2-mongolia-coal-heating` (monitoring) | Coal space-heating stoves in the capital, Mongolia. One activity of a programme, TPDDTEC v4.0 | Design document and monitoring report | Fossil fuel in the baseline and in the activity; space heater with a baseline far above the cap, not capped on request; 240 days of use per year; Project KPT in two seasons, weighted by days; four scenario pairs; three vintages; no unit sold in the period; de minimis market leakage |
| `real-3-uganda-charcoal-commercial` (monitoring) | Charcoal stoves in households and commercial kitchens, Uganda. TPDDTEC v2 | Monitoring and verification reports of one monitoring period | Emission factors of the project in place of the defaults; households and commercial users as two pairs; the stove as the unit with more than one stove per user; Project KPT that misses 90/10 (upper bound); KPT samples below 50; very large volume |
| `real-4-ghana-charcoal-renewal` (design) | Urban charcoal stoves in their third crediting period, Ghana | First design document, registry metadata, and the monitoring values of 2017-2019 as transcribed in a published research dataset | Renewal of the crediting period with the fallback of Section 17.3.5.2; four pairs; combustion-only charcoal factors; activity-specific additionality with investment analysis (large scale, urban); baseline above the threshold but below the cap; six calendar years in a five-year period |
| `real-5-uganda-micro-default-baseline` (monitoring) | Fixed two-pot wood stoves, Uganda. Simplified Methodology for Efficient Cookstoves v1.1, micro scale | One monitoring report | Default baseline consumption (Option B); usage by four age cohorts; survey samples below 50; usage above the cap of the monitoring level; in-situ stove |

## What the old methodologies do not give

The same gaps appear in every project. They are filled the same way in all cases.

| RECH V5.0 input | Status in the project documents | Value used |
|---|---|---|
| Downward Adjustment Factor (GS4GG Tool 05) | Did not exist | None for vintages before 2026: the values of Tool 05 are effective from the 2026 vintage. For forecast years from 2026 the default of Tool 05, Table 3, for the host country: 2.04% for India, 2.76% for Ghana |
| Hawthorne effect | Did not exist | Phase 1 default, HE = 0.90. All vintages precede Table 9, so the calculator adds a warning |
| Market leakage | Projects report zero leakage | Option 2, the 2% default; Option 1 (de minimis) for the Mongolian case, where the old stove is destroyed and all neighbours burn coal |
| Embodied emissions | Did not exist | Default 0.017 tCO2e per stove, deducted upfront |
| Household-level KPT records | Never public | Generated so that the mean, the sample size and the coefficient of variation equal the published statistics; where the spread is not published, the coefficient of variation is an assumption |
| fNRB from MoFuSS or the Article 6.4 tool | Projects used CDM Tool 30 or a CDM standardized baseline | The project's value, entered as an activity-specific assessment |
| Usage monitoring level | Did not exist | In-person survey level (cap 0.90) |
| Common practice analysis, Article 6 route, lock-in assessment, overlap assessment | Not in the documents | Plausible entries, each marked as an assumption in the text of the field |
| Thermal output per unit (kW), where not stated | Partly | Assumption below the 150 kW limit |
| Document versions and the day of document dates | Changed on purpose | Version 1.0; first day of the month |

## Case by case

### India, rural firewood (`real-1-india-rural-wood`)

| Value | Status |
|---|---|
| Baseline 3.125 t wood per household and year (8.5616 kg/day), Baseline KPT of 50 households over 3 days, precision 4.4% at 90% confidence | reported |
| Coefficient of variation 0.1856 | derived: 0.044 × √50 / t(0.95; 49) |
| Household size 5.54; fNRB 0.849 | reported |
| Two stoves, 32.098% and 31.17%, technical life 7 years | reported |
| Project consumption 2.7 kg/day ex ante, 2.6 kg/day in the first monitoring period | reported |
| Sample of 50 households and coefficient of variation 0.30 for the Project KPT | assumed: not public |
| 4,013,487 household-days in a monitoring period of 559 days, usage 90% by census, 8,000 households | reported |
| Split of the days between the two calendar years | derived: in proportion to the certified reductions per year |
| 7,000 households reached in the first year and 1,000 in the second | assumed: only the total is public |
| Embodied emissions 0.034 tCO2e per household | assumed: twice the default, the unit is a household with two stoves |
| Forecast: 8,000 households in the first year, 18,000 afterwards, usage 90% | derived from the design document |

Result: 30,634.5 tCO2e, issuable 30,633. Certified: 30,555. The agreement is a coincidence. The inputs printed in the verification report give about 35,100 tCO2e with the project's own formula, 15% above the certified figure; the calculation sheet that would explain the difference is not public. V5.0 deducts nearly the same share from those inputs (Hawthorne 0.90, 2% leakage, embodied emissions). The design case gives 49,745 tCO2e for a full year against 56,471 in the design document; without the Hawthorne factor and leakage it is within 0.1%.

### Mongolia, coal space heating (`real-2-mongolia-coal-heating`)

| Value | Status |
|---|---|
| Four sampling frames (gers and houses, two areas): 3,805, 6,961, 1,877 and 4,254 stoves; two frames of 13 and 4 stoves are left out | reported |
| Stove-days per monitoring year: 913,200; 1,670,640; 450,480; 1,020,960 (240 heating days per stove) | reported |
| Baseline coal 13.974, 13.104, 14.238 and 14.074 kg per household-day; project 5.72, 5.97, 5.59 and 5.91; KPT samples 105 to 107 and 90 | reported |
| NCV 0.0282 TJ/t, 94.6 tCO2/TJ, no non-CO2 emissions | reported |
| Usage per frame and monitoring year, 0.75 to 0.80, 100 users surveyed per frame | reported |
| Technical life 15 years; efficiency 70% to 75.8% | reported |
| Split of the stove-days over three calendar years | derived: heating days of each year inside the monitoring period (147, 242 and 95) |
| Coefficient of variation of the KPTs: 0.336 (baseline), 0.40 (project) | assumed: the report only states that 90/10 is met |
| Project KPT run in January (winter) and in September and October (autumn) | reported |
| A third of the Project KPT households measured in winter, with 30% higher consumption; records scaled so that the weighted mean is the reported one | assumed: only one mean per frame is public |
| 240 days of use per stove and year | reported |
| Season table `autumn and spring; 121` and `winter; 119` | derived: the 240 days of use split like the 122 and 120 days of the heating period (September to April) |
| Request not to apply the cap to space heating, with its justification | assumed: the rule did not exist when the project was documented; the text of the justification is a placeholder |
| Household size 4 | assumed: the design document says three to five members |
| Efficiency of the traditional stove 22% | derived: ratio of the ex-ante project and baseline consumption applied to 72% |
| Justification for consumption above the threshold | assumed |

Result: 118,194 tCO2e, issuable 118,193. Reported: 131,313 tCO2e; the difference is the Hawthorne factor (131,313 × 0.9 = 118,182). The baseline is 1.01 to 1.09 t of charcoal equivalent per person and year, above the cap of 0.40 t that Section 7.4.2.3 sets for cooking. The case asks that the cap is not applied to space heating and declares 240 days of use per year; both requests are listed for the VVB in `vvb_special_approvals`. Without the first request the cap scales the baseline to 37% to 40%, below the measured project emissions, and nothing is issuable; a test keeps that variant.

The seasonal weighting leaves the means unchanged by construction; the relative precision of the Project KPT is 6.4% to 7.5%. The four frames give the three outcomes of the season test: in one frame the winter sample misses 90/10 on its own (11.6%), so the seasons are not compared; in two frames the difference is significant (Welch test, p = 0.050 and 0.003); in one it is not (p = 0.22), and a single-season KPT is offered for next time.

### Uganda, charcoal in households and commercial kitchens (`real-3-uganda-charcoal-commercial`)

| Value | Status |
|---|---|
| Baseline KPT 0.2015 (households, 75 kitchens) and 0.1980 (commercial, 35 kitchens) kg charcoal per person and meal; Project KPT 0.0997 (61 kitchens) and 0.09453 (36 kitchens, precision 15.64%, upper bound used) | reported |
| Persons per meal 5.824 and 20.608; meals per week 18.06 and 16.16; project stoves per user 1.656 and 2.528; 66% of users are households | reported |
| Consumption per stove and day (the unit of the case is the stove) | derived: kg/person/meal × persons × meals per week / 7 / stoves per user |
| Persons served per stove (3.517 and 8.152), used as household size | derived: persons per meal / stoves per user |
| NCV 0.0295 TJ/t, 173.085 tCO2/TJ including charcoal production, 9.88 tCO2e/TJ non-CO2, fNRB 0.88 | reported |
| Stove-days 42,505,098 and 126,007,540 in the two calendar years; usage 81.25% for all stoves | reported |
| Split of stove-days, stoves and surveys between households and commercial kitchens | derived: 66% and 34% |
| Stoves sold in the period (3,407 and 9,390) | assumed: a quarter and three quarters of the annual sales |
| Thermal efficiency 26.16% (five makes, 23.78% to 27.56%); stoves credited for 10 years | reported |
| Transition exemption for stoves below 30% | assumed: the efficiency check is made on design documents; the claim is only recorded here |

Result: 696,561 tCO2e. Reported: 769,535. Without the Hawthorne factor and leakage the calculator is within 3% of the report. The project also applied the upper bound to the commercial Project KPT; the calculator derives a factor of 1.104 from the one-sided 90% interval where the report used 1.156 (two-sided, z = 1.96).

### Ghana, urban charcoal, third crediting period (`real-4-ghana-charcoal-renewal`)

No monitoring report of this project is public outside the registry. The monitoring values come from a published research dataset that transcribed them, so they are second-hand.

| Value | Status |
|---|---|
| Charcoal per stove and day, baseline and project, for four stove sizes; usage 0.80 to 0.85; stove-days of an 18-month monitoring period; fNRB 0.99; combustion-only factors | reported, second-hand |
| Third crediting period from June 2022, large scale | reported (registry metadata) |
| Crediting period of five years | assumed: the registry shows seven years; V5.0 allows five |
| Stove efficiency 30%, traditional coal pot 23.3% | reported (published laboratory test) |
| Technical life 3 years | reported |
| Renewal fallback: the 2017-2019 baseline is carried forward less 5% | assumed: a real renewal would first have to show that a proxy control group is infeasible |
| Fleet and usage of 2017-2019 continue; a third of the fleet is replaced each year | assumed |
| Persons per stove: 3.6 (households), 25 and 60 (commercial) | assumed |
| Additionality: investment and barrier analysis passed, common practice figures | assumed: no analysis is public |

Result: about 535,000 tCO2e per full year. No V5.0 design exists to compare with; 683,663 credits were issued for one recent vintage.

### Uganda, micro scale with default baseline (`real-5-uganda-micro-default-baseline`)

| Value | Status |
|---|---|
| Stoves in use by age group: 137, 585, 558 and 593; usage 97%, 85%, 97% and 95%; stoves surveyed 27, 33 and 60 | reported |
| Survey sample of the youngest group (30) | assumed: the group was not surveyed in this period |
| Stove efficiency 28.75%; fNRB 0.88; wood saving 2.46 t per household and year | reported |
| Default baseline of 0.5 t wood per person and year (Option B) with a household of 8 | derived: the reported saving at 10% against 26% efficiency implies a baseline of 4.0 t per household and year |
| Project consumption 4.15 kg/day, Project KPT of 60 households, coefficient of variation 0.35 | assumed: the simplified methodology measures no fuel; the value is what the efficiency ratio implies |
| Technical life 5 years | assumed |

Result: 5,724 tCO2e. Reported: 8,753. The differences are the 5% discount on the default baseline, usage capped at 0.90, the Hawthorne factor, leakage and a lower non-CO2 factor for wood.

## Questions raised by the real cases

Decided by the methodology developer on 7 December 2026 and implemented:

1. **Threshold and cap of Section 7.4.2.3 for space heating.** The values were set for cooking. For space heating the developer may ask that the cap is not applied, with a justification and subject to the approval of the VVB.
2. **Technology used for part of the year.** 365 days is the rule; fewer days of use may be declared when no technology-day outside them is credited, with a justification and subject to the approval of the VVB. The season table of a KPT then adds up to the days of use. The per-capita consumption of Section 7.3.7.2 stays on 365 days, the conservative side.

Open:

3. **Efficiency minimum in the monitoring report.** The check of Section 3.2.1.2 and the transition exemption are evaluated on the design document only. A monitoring report with a stove below the minimum, as in the Ugandan charcoal case, passes without a note.
4. **The unit when a user owns several stoves.** The Ugandan charcoal project measures per person and meal and its users own 1.7 to 2.5 project stoves; the Indian project gives two stoves to each household. The cases use the stove as the unit in Uganda and the household in India. For the threshold of Section 7.4.2.3 the household size then has to be read as persons served per unit, and the embodied emissions per unit as the emissions of all stoves of the unit. The methodology does not say so.
5. **"Unadjusted" baseline emissions under the renewal fallback.** The calculator includes the 5% Autonomous Improvement Factor in the unadjusted value (`be_unadj`), while the 5% discount of Options B and C is applied after it. The emission reductions are not affected.

## What the real cases do not cover

These aspects stay with the synthetic cases: fuel switch (Type C), suppressed demand (Option C), Tool 07 D-SMART, batches, Hawthorne Options 2 and 3, market leakage Option 3, amortized embodied emissions, and vintages from 2027 with real Downward Adjustment Factors.

## Independent check

The independent Python implementation, written from the methodology text, runs the six real documents as well: every compared quantity agrees with the calculator within 1e-6. Its renewal fallback was added for the Ghanaian case, with the convention of point 5 above taken from `docs/equation-map.md`. The reference spreadsheet covers the synthetic cases only.

