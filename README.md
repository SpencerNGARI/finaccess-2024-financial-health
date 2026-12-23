# Kenyan Household Financial Health Analytics (FinAccess 2024)

Read-only audit-ready analytics workspace for the 2024 FinAccess Household Survey (n = 20,871 respondents; 3,816 raw variables across 1,849 A07 clusters), built with Python, PostgreSQL, and Power BI.

## Scope & Methodological Caveats
- Source data: KNBS / DataFirst 2024 FinAccess Public Dataset (.dta, ~152.14 MB; raw microdata is excluded from version control).
- Survey design: Complex clustered sampling (A07 clusters; hhWeight and indWeight). Unweighted EDA summaries in V1 are retained for auditability only; V2 enforces weighted estimation and sample-size (n) guardrails.
- Target & leakage note: defaulted is a deterministic composite of E2E (loan repayment history). V1 bivariate rates mix borrowers with non-borrowers (NaN on E2E) and Refused/Don't Know responses; V2 separates borrower-conditional default models from household financial-health indicators and removes duplicate/post-outcome columns.

## Repository Structure
- notebooks/explaratory_development.ipynb — Read-only V1 EDA, metadata manifest export, and E2E/defaulted diagnostics.
- notebooks/weighted_marts_and_modeling.ipynb — Planned V2 survey-weighted summaries, leakage-safe feature filtering, and validation.
- sql/ — Normalized PostgreSQL schema, staging views, and weighted KPI exports.
- powerbi/ — Semantic model, DAX measures, tooltips, and methodology/caveats page.
- outputs/FinAccess_2024_Variable_Report.csv — Generated variable screening manifest.

## Workflow
1. Verify local .dta checksum/size outside Git and load with pyreadstat / pandas.read_stata(convert_categoricals=False).
2. Freeze 01_eda_variable_discovery.ipynb as a historical record.
3. Run 02_weighted_marts_and_modeling.ipynb to produce audited marts and load PostgreSQL.
4. Refresh Power BI only after weighted rates, unweighted n counts, and suppression rules pass checks.

## Key Artifacts & Links
- GitHub: https://github.com/SpencerNGARI
- Portfolio: https://www.spencerngari.dev/
