# Gold Standard RECH v5.0 and Tools 05, 06 and 07 for Hedera Guardian

A [Hedera Guardian](https://github.com/hashgraph/guardian) policy and three tools for four Gold Standard for the Global Goals documents:

- **Reduced Emissions from Cooking and Heating (RECH) V5.0**, GS4GG PAA M400-08, published 05/05/2026 (formerly TPDDTEC): a Guardian **policy**.
- **Methodology Tool 05 – Downward Adjustment Factor Determination V1.0**, GS4GG PAA MT400-05, published 22/12/2025: a Guardian **tool**. The policy takes the factor of each vintage from its country table.
- **Methodology Tool 06 – Common Practice Analysis V1.0**, GS4GG PAA MT400-06, published 22/12/2025: a Guardian **tool**, also embedded in the policy.
- **Methodology Tool 07 – Digital Stove Monitoring, Analysis and Reporting Tool (D-SMART) V1.0**, GS4GG PAA MT400-07, published 05/05/2026: a Guardian **tool**, also embedded in the policy.

Status: **candidate**. All four pass Guardian's validators and were run on Guardian 3.8.0 with a local Hedera network. They are published on Hedera testnet as version 1.0.0, with these message timestamps: policy `1796916038.796129083`, Tool 05 `1796915948.256324104`, Tool 06 `1796915972.449717432`, Tool 07 `1796915997.104326849`. They are not on mainnet. This is an independent implementation by Climate Solutions, not a Gold Standard publication.

## What is here

| Path | Contents |
|---|---|
| [`Methodology Library/Gold Standard/RECH v5.0/`](Methodology%20Library/Gold%20Standard/RECH%20v5.0/) | `RECH-v5.0.policy` (import this into Guardian), the schemas as an Excel workbook, the calculation scripts in readable form, a reference calculation spreadsheet, test cases with expected results, screenshots, manifest and readme |
| [`Methodology Library/Gold Standard/Tools/Tool 05 Downward Adjustment Factor/`](Methodology%20Library/Gold%20Standard/Tools/Tool%2005%20Downward%20Adjustment%20Factor/) | `Tool 05 Downward Adjustment Factor.tool`, its schema workbook, calculation script, three test cases, manifest and readme |
| [`Methodology Library/Gold Standard/Tools/Tool 06 Common Practice Analysis/`](Methodology%20Library/Gold%20Standard/Tools/Tool%2006%20Common%20Practice%20Analysis/) | `Tool 06 Common Practice Analysis.tool`, its schema workbook, calculation script, four test cases, manifest and readme |
| [`Methodology Library/Gold Standard/Tools/Tool 07 D-SMART/`](Methodology%20Library/Gold%20Standard/Tools/Tool%2007%20D-SMART/) | `Tool 07 D-SMART.tool`, its schema workbook, calculation script, test case, manifest and readme |
| [`docs/equation-map.md`](docs/equation-map.md) | Every equation and rule of the four documents, with the schema fields it reads and writes |
| [`docs/parameter-map.md`](docs/parameter-map.md) | The parameters ICS 1–26 and D-SMART 1–11, with their schema fields |
| [`docs/data-dictionary.md`](docs/data-dictionary.md) | Every schema and field |
| [`docs/real-project-fixtures.md`](docs/real-project-fixtures.md) | How the test cases built from public documents of real projects were made, and what they show |

The folder layout under `Methodology Library/` is that of the Guardian Methodology Library, so the four folders can be copied into it as they are.

## Using it

1. In Guardian 3.8.0 or later, log in as a Standard Registry and import `RECH-v5.0.policy` (*Policies → Import → From file*).
2. Start a dry run, or publish the policy, and follow the step-by-step guide in the [policy readme](Methodology%20Library/Gold%20Standard/RECH%20v5.0/readme.md).
3. The files in `test-fixtures/` are complete documents with their expected results. To recompute one without Guardian (Node.js 18 or later):

```bash
cd "Methodology Library/Gold Standard/RECH v5.0/test-fixtures"
```

```bash
node run-fixture.js ../calculation/calculate_report_fields.js case-1-type-a-wood-usage-survey.monitoring.input.json
```

## What was checked

The policy readme lists the checks and their results under *Verification*: Guardian's own validators, a complete run on Guardian 3.8.0 as a dry run and as a published policy, hand-calculated tests of each equation and rule, an independent implementation written from the methodology text, and a spreadsheet with live formulas.

## Licence

Apache-2.0, see [LICENSE](LICENSE). The Gold Standard methodology documents are not part of this repository.
