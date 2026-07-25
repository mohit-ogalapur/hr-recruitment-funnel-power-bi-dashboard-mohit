# Recruitment Funnel Analytics Dashboard

An interactive Power BI dashboard analyzing recruitment funnel performance — from application through hire — built on real HR hiring outcomes extended with a transparently-documented synthetic candidate-journey layer. Designed to surface not just *how many* people were hired, but *where* the funnel leaks, *how fast* roles fill, and *what tradeoffs* departments are making between speed and compliance.

## Objective

To model the full recruitment funnel — not just final hiring outcomes — and translate stage-by-stage conversion, time-to-fill, and SLA adherence patterns into HR-actionable, CHRO-level recommendations.

## Dataset

Built on [rhuebner's Human Resources Data Set](https://www.kaggle.com/datasets/rhuebner/human-resources-data-set) (Kaggle) — 311 real employee hiring records.

**Important transparency note:** the source dataset only contains records of employees who were *actually hired* — it has no data on rejected or in-progress candidates, which are essential for building a funnel. To make funnel analysis possible, I extended the real 311 hired records with a **semi-synthetic layer of ~3,580 additional candidate records** (bringing the total candidate pool to 3,891), simulating realistic application, screening, interview, and offer outcomes calibrated to typical RPO conversion benchmarks. Every synthetic field is explicitly disclosed in the workbook's own **README - Methodology** tab, alongside the real, unmodified source columns.

This hybrid approach was a deliberate choice — real data alone can't support funnel-stage analysis, but a fully synthetic dataset would lose all grounding in actual hiring outcomes. Blending the two, with full disclosure, keeps the analysis both illustrative and honest.

## Tools Used

- Power BI Desktop (data modeling, DAX, visualization)
- DAX (custom stage-count and rate measures)
- Excel (semi-synthetic data layer construction and methodology documentation)

## Dashboard Pages

### 1. Recruitment Funnel Overview
![Overview](recruitment-funnel-overview.png)

KPI summary (requisitions, candidates, time-to-fill, offer acceptance/decline, SLA adherence), fill speed by role level, candidate outcome breakdown, and department-level requisition/time-to-fill matrix.

### 2. Recruitment Deep Dive
![Deep Dive](recruitment-deep-dive.png)

Full candidate funnel (Applied → Screened → Interviewed → Offered → Hired), hire rate by recruitment source, senior vs. non-senior acceptance/compliance comparison, and department efficiency vs. SLA compliance scatter analysis.

### 3. Key Insights
![Key Insights](recruitment-funnel-key-insights.png)

Executive-level summary of four headline findings from the analysis, framed for CHRO/HR Director decision-making.

## Key Insights

**1. The Funnel Loses Talent at Screening, Not Selection**
Nearly 60% of applicants are eliminated before human evaluation begins — a targeting problem upstream, not a selection problem downstream. Sourcing spend is being deployed against a pool mostly discarded pre-engagement.

**2. Senior Acceptance Rate Masks a Speed Risk**
Senior candidates accept offers at 88% — well above non-senior candidates — yet SLA adherence for senior roles is the weakest in the pipeline. High acceptance today is a lagging indicator, not a guarantee, in a market where competitors move faster.

**3. Sourcing Channels Vary — But the Sample Doesn't Support Reallocation Yet**
Hire rate varies by roughly 4 points across recruitment sources, but the top-performing channel draws from a notably smaller candidate pool. Reallocating budget on this evidence alone risks a costly, statistically premature decision.

**4. The Fastest-Filling Department Also Shows the Weakest SLA Compliance**
Speed and process compliance move together everywhere else in the organization — except here. This is the profile of a quality tradeoff that won't surface in the data until it shows up later as attrition or mis-hire cost.

## Methodology Notes

- **Stage-count measures**: `Applied Count`, `Screened Count`, `Interviewed Count`, `Offered Count`, `Hired Count` — built by counting non-blank stage-date fields per candidate, feeding the funnel chart's cumulative conversion view.
- **SLA Adherence Rate**: custom measure flagging whether each requisition's actual time-to-fill met a target threshold, broken out by role level and department.
- **RoleSortOrder**: a Power Query conditional column used to force correct role-level sort order (Entry → Mid → Senior → Leadership) after DAX-based Sort by Column repeatedly failed with circular dependency errors on this dataset.
- All synthetic fields (`RequisitionOpenDate`, funnel-stage timestamps, non-hired candidate records) are documented in full in the workbook's own **README - Methodology** tab, including the logic used to calibrate them against realistic RPO benchmarks.

## Limitations

- **Semi-synthetic data**: while hire outcomes and role/department structure are real, the majority of individual candidate records (rejected/in-progress) are synthetically generated. This dashboard is intended to demonstrate analytical capability, not to represent verified historical hiring data.
- **Small-sample distortions**: Executive Office reflects a single requisition (n = 1), and the top-performing recruitment source (On-line Web Application) is based on only 10 candidates. Both are flagged directly on the relevant charts, not just in this README.
- **Requisition date range** originally spanned over a decade (inherited from the real underlying hire dates); a planned time-trend chart was scrapped after concluding the sparse early/late years would misleadingly imply trend where none reliably exists — a deliberate design decision documented here rather than a chart that was simply left out.

## Skills Demonstrated

- Data modeling and DAX (cumulative stage-count measures, rate calculations, Power Query fallback for sort-order logic)
- Synthetic data design with transparent, documented methodology — extending real data responsibly rather than fabricating silently
- Dashboard design and information hierarchy across multiple report pages
- Recognizing when a planned chart would mislead (sparse-year trend line) and substituting a more defensible alternative
- Translating funnel and conversion statistics into CHRO-level strategic reasoning, not just descriptive reporting
- Identifying and disclosing sample-size limitations directly within visualizations, not just in documentation

## Files

- Full interactive dashboard: [hr-recruitment-funnel-project.pbix](hr-recruitment-funnel-project.pbix) (requires Power BI Desktop to open)
- Underlying dataset with methodology tab: [recruitment-funnel-dataset.xlsx](recruitment-funnel-dataset.xlsx)

## About

Built by Mohit Ogalapur as part of an HR Analytics portfolio, combining 3 years of Talent Acquisition experience with data analytics skills development.

Connect on [LinkedIn](https://www.linkedin.com/in/mohit-ogalapur)
