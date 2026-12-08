# Paying More for Similar Drugs: Medicare Part D

**QST843 Big Data for Business Analytics · Fall 2026 · Team 6**
Linh Le (PM), Anna Wei, Zexuan Wang, Stephanie (Yu-Chien) Chen, Kefei Zhang, Alexander Shah

**Project website:** https://annaweii.github.io/qst843-fall26-team06/ (guided tour, state map, review slider and all 15 charts)

## Business problem

When prescribers choose higher-cost drugs where similar lower-cost options exist, Medicare Part D and its beneficiaries pay more. Using prescriber-level Part D data for 2022–2024, we compare each prescriber with peers in the same specialty and state, identify unusually high-cost prescribing, and estimate where cost-reduction efforts would have the greatest impact. The analysis is aimed at CMS program-integrity teams, plan sponsors and pharmacy benefit managers, health system leaders, and rural health and workforce planners.

## Key findings (2024)

- **Brand-name drugs drive spending:** they were 15% of claims but 88% of Part D spending.
- **108,554 prescribers (9.9%) are flagged as high-cost** relative to an expected-cost benchmark that adjusts for specialty, state, patient mix and prescribing volume.
- **Estimated savings of $34.3B–$55.0B a year** (12.2%–19.6% of eligible spending) if high-cost prescribers came down to their peers' level. These are gross costs, before manufacturer rebates.
- **Effort can be targeted:** the top 15 specialty–state groups hold 23% of excess spending, and nurse practitioners make up 10 of them, led by New York ($1.7B).
- **Volume matters most:** higher prescribing volume goes with a lower chance of being flagged. A small cluster of brand-heavy, lower-volume prescribers is flagged 54.6% of the time, against 2.9% of high-volume prescribers.
- **Provider shortages add little:** raw high-cost rates rise slightly in shortage areas, but shortage data barely improves prediction once rural/urban status, patient mix and volume are known.
- **Generic substitution is a smaller lever:** switching to generics would save $1.3B–$8.3B, because 88.8% of brand spending is on drugs with no comparable generic.

## Research questions

1. How does cost per claim vary by prescriber specialty, 2022–2024?
2. How do brand-name and generic prescribing differ in cost and utilization, 2022–2024?
3. How does cost per 30-day fill vary across prescribers for the same drug?
4. Do rural and urban prescribers in the same specialty differ in cost per claim?
5. Do prescribers serving more dual-eligible (low-income) patients prescribe generics at a different rate?
6. How much do costs vary among comparable prescribers, and is high-cost prescribing linked to provider shortages?

## Data

Five public datasets covering 2022–2024, about 85 million rows (14.8 GB) in total:

| Dataset | Publisher | Use |
|---|---|---|
| [Medicare Part D Prescribers by Provider and Drug](https://data.cms.gov/provider-summary-by-type-of-service/medicare-part-d-prescribers/medicare-part-d-prescribers-by-provider-and-drug) | CMS | Claims, fills and cost for each prescriber and drug |
| [Medicare Part D Prescribers by Provider](https://data.cms.gov/provider-summary-by-type-of-service/medicare-part-d-prescribers/medicare-part-d-prescribers-by-provider) | CMS | Specialty, location, rural/urban status and patient mix |
| [Medicare Part D Spending by Drug](https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-medicaid-spending-by-drug/medicare-part-d-spending-by-drug) | CMS | National brand and generic drug spending |
| [Health Professional Shortage Areas](https://data.hrsa.gov/data/download) | HRSA | Shortage designations and scores (2026 snapshot) |
| [USPS ZIP–County Crosswalk](https://www.huduser.gov/portal/datasets/usps_crosswalk.html) | HUD | Links prescriber ZIP codes to counties |

## Approach

1. **Clean and join** the five datasets in PySpark into a master dataset of about 80.7 million records (Sections 2–5).
2. **Explore** Q1–Q5 (Section 6).
3. **Build an expected-cost benchmark:** a Ridge regression trained on 2022–2023 predicts each prescriber's 2024 cost per claim. The top 10% of each specialty–state peer group by actual ÷ expected cost is flagged as high-cost (Sections 7–8).
4. **Explain the flags** with classification (logistic regression and gradient-boosted trees, county-grouped cross-validation) and k-means clustering (Sections 9–10).
5. **Answer Q6, rank segments and estimate savings** (Sections 11–12).

## Repository contents

| Path | Contents |
|---|---|
| `QST6-Paying-More-for-Similar-Drugs.ipynb` | Full analysis, from raw files to all 15 charts, with interpretations, limitations, references and the Generative AI disclosure |
| `docs/` | Project website, served by GitHub Pages |

## How to reproduce

1. Download the five datasets above into Google Cloud Storage and update the paths at the top of the notebook.
2. Create a multi-node Google Cloud Dataproc cluster with Jupyter. Our final run used 32 vCPUs and 256 GB of RAM in total; a single node ran out of memory in Section 9.
3. Run the notebook top to bottom with the PySpark kernel. Section 8.6 saves the prescriber-level foundation table to Cloud Storage, and Sections 9–12 read it from there.

## Limitations

- CMS costs are gross, before manufacturer rebates, so net savings would be smaller.
- Some high costs reflect sicker patients or specialty drugs rather than avoidable spending.
- CMS suppresses small counts, so some prescribers and fields are missing.
- Shortage data is a 2026 snapshot compared with 2024 prescribing.
- Results show associations, not causes, and savings assume prescription volume stays the same.

## Generative AI use

AI tools were used during this project. See the **Generative AI Disclosure** section at the end of the notebook for each team member's use.
