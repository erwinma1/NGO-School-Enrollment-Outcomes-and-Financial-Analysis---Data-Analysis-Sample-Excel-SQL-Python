NGO School Enrollment Outcomes and Financial Analysis (Demo)
Overview

This repository demonstrates how to process and analyze education program data in a humanitarian/development context. It uses synthetic, rescaled data to replicate the kinds of challenges analysts face when working with messy, multi-year NGO statistics.

The project covers:

Converting wide, shifting annual reports into a consistent long format.

Cleaning and verifying headcount indicators (e.g., students, teachers, caregivers).

Calculating cost per beneficiary using program spending and enrollment totals.

Producing visualizations and reports that communicate results clearly to non-technical stakeholders.

Disclaimer

All figures in this repository are entirely synthetic and were generated for illustrative purposes only.

They do not represent any real organization’s programs, finances, or outcomes.

Numbers were rescaled, adjusted, and shifted across years to avoid correspondence with real data.

Program category names and indicator codes were renamed or fabricated.

Because the data are synthetic, totals may not reconcile perfectly across all tables and charts.

Any resemblance to real datasets or organizations is coincidental.

Key Features

ETL pipeline: Python scripts to ingest multiple annual files, reshape them to long format, and standardize indicators.

Quality control: Checks for duplicate records, mixed aggregation levels (country vs global), and consistency across years.

Cost analysis: Combines beneficiary counts with financial data to compute cost per head.

Visualizations: Clear charts (matplotlib / seaborn / Power BI examples) showing enrollment trends, spending by funding type, and per-beneficiary costs.

Narrative reporting: A short memo summarizing results and lessons learned, styled after NGO donor reporting.

Lessons Learned

Annual stats are fragile. Mixing global and country-level aggregates under the same label can inflate results.

Long format is key. Standardizing to year, country, indicator, value avoids hidden duplication.

QC saves credibility. Simple checks (duplicates, totals vs. subtotals) can prevent major reporting errors.

Communication matters. Clear documentation and visuals help decision-makers trust the analysis.


About This Project

This project was developed as part of a portfolio of analytic demos showcasing data cleaning, validation, and reporting skills for NGO and humanitarian contexts. It is not based on any real organization’s internal data.
