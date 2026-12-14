# N1 Health Take-Home Data Challenge

Geospatial targeting, equity analysis, and payer cost-benefit modeling for a **Medicare Advantage / Dual-Eligible (65+) Food Access Program**, implemented in [`n1.ipynb`](n1.ipynb).

---

## Data Sources
- **Core Database (`challenge.db`):**
  - **USDA Food Environment Atlas (`access`):** County-level low food access metrics (`LACCESS_*15`, `PCT_LACCESS_*15`) across **3,143 U.S. counties** (50 states + DC).
  - **CDC 500 Cities (`five_hundred_cities`):** Census-tract chronic disease & health access prevalence (`Population2010`-weighted to **325 matched urban/suburban counties**).
- **Official CMS Financial & Reimbursement Benchmarks (`data/`):**
  - [`cms_medicaid_ex5_2024.csv`](data/cms_medicaid_ex5_2024.csv): 2024 CMS Medicaid Scorecard (`EX.5`) Aged (65+) per-enrollee expenditures.
  - [`cms_mco_share_2024.csv`](data/cms_mco_share_2024.csv): 2024 CMS Comprehensive Medicaid Managed Care (MCO) penetration (`Table 5`).
  - [`cms_ma_ratebook_2027.csv`](data/cms_ma_ratebook_2027.csv): CY 2027 CMS Medicare Advantage county capitation benchmarks (`CountyRate2027.csv`).
  - **CMS Section 1115 HRSN Food Waivers:** 10 approved states (`CA, MA, NC, OR, NY, WA, NJ, AZ, AR, DE`).

---

## Key Findings (Q1–Q4)

- **Q1 — Where to Deploy:**
  - Need-only mapping highlights Sunbelt and Rust Belt metros (led by Polk, FL and Genesee, MI), whereas integrating Medicaid senior claim costs and CMS reimbursement shifts the **Top 10 Cost-Benefit Priority Counties** to **OH** (*Cuyahoga, Montgomery, Mahoning, Summit*), **NJ** (*Mercer, Camden*), **NY** (*Erie, Monroe*), and **PA** (*Lehigh, Berks*).
- **Q2 — Addressable Reach & Engagement Funnel:**
  - **211,943** estimated addressable low-access seniors (65+) across the Top 10 CBA counties (USDA population, *not* N1 Health membership) → **114,449** Medicare Advantage enrolled (`54%` national penetration) → **22,890** eligible partner-plan members (illustrative `20%` local share) → **5,722 active participants** at a **25% base-case engagement** midpoint (between `10%–15%` passive mail/digital and `35%–45%` warm clinic/care-manager outreach), or **52,986** across an all-payer market.
- **Q3 — Subgroup Most Likely to Benefit:**
  - Using county shares (`PCT_LACCESS_*15`) and within-food-desert composition (`LACCESS_GROUP15 / LACCESS_POP15`) to avoid baseline population-size bias, **SNAP recipients (`2.55×`, `r = 0.45–0.52`)**, **Black residents (`5.01×`, `+18.8 pp` shift inside high-disease food deserts)**, **No-Vehicle households (`2.02×`)**, **Low-Income residents (`1.90×`)**, and **Seniors 65+ (`1.46×`)** concentrate most heavily in high-burden counties. **Hispanic** low-access communities show the strongest uninsured gap (`r = 0.55`).
- **Q4 — Projected Financial Impact *(Modeled, Not Guaranteed)*:**
  - Anchored to literature-based assumptions (`$1,800/yr` hybrid Produce Rx + MTM cost, `6%–14%` risk-scaled medical savings from *JAMA* / MassHealth MTM studies, and a `50/50` Dual-Eligible Medicare/Medicaid cost base), a `20%`-share D-SNP partner plan models **+\$6.75M/yr net benefit (`+65.5%` ROI)** (`−$2.74M` downside if MA-only at `6%` savings; `+$11.70M` high-touch D-SNP; `+$62.45M` all-payer reference). Realized savings require a matched-control or randomized pilot evaluation.

---

## Quick Run
```bash
/opt/anaconda3/envs/iaa/bin/jupyter nbconvert --to notebook --execute --inplace n1.ipynb
```
