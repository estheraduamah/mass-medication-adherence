# Bridging the Digital & Cardiovascular Divide in Massachusetts
**Spatial Targeting & Community Pharmacy Adherence Outreach Design for Hypertension**

## Overview
Modern hypertension management increasingly relies on patient portals, smartphone refill applications, SMS reminders, and telehealth. However, roughly **50%** of patients with chronic conditions do not sustain long-term medication adherence, and residents in digitally underserved ("digitally redlined") neighborhoods often lack reliable home broadband or computing devices.

This repository (`mass-medication-adherence`) implements a **two-phase health-systems design framework**:
1. **Phase 1 — Spatial Targeting Engine (Completed):** Integrates four public datasets across **1,591 Massachusetts census tracts** to construct a PCA Digital Exclusion Index, evaluate its independent association with antihypertensive medication burden (`BPMED`), and pinpoint high-priority neighborhoods with existing brick-and-mortar pharmacy supply.
2. **Phase 2 — *The Pharmacy Bridge* Pilot (Proposed):** Deploys an offline-first, phone- and in-person community pharmacy outreach model inside Top-10 Priority Tracts, evaluating 6-month **Proportion of Days Covered ($\text{PDC} \ge 0.80$)** against matched control tracts.

---

## Repository Structure

```text
mass-medication-adherence/
├── data/
│   └── processed/
│       ├── analysis_codebook.csv
│       ├── fcc_exploration_report.csv
│       ├── ma_acs_complete_tracts.csv
│       ├── ma_acs_percentage_variables.csv
│       ├── ma_acs_tracts.csv
│       ├── ma_analysis_merged.csv
│       ├── ma_analysis_with_index.csv
│       ├── ma_complete_tracts.csv
│       ├── ma_county_summary.csv
│       ├── ma_fcc_tracts.csv
│       ├── ma_merged_tracts.csv
│       ├── ma_nppes_pharmacies.csv
│       ├── ma_places_tracts.csv
│       ├── sensitivity_summary.csv
│       └── top10_priority_tracts.csv
├── figures/
│   ├── fig01_ma_digital_exclusion_map.png
│   ├── fig01b_county_only_map.png
│   ├── fig02_index_histogram.png
│   ├── fig03_age_confounding.png
│   ├── fig04_model_comparison.png
│   ├── fig05_bivariate_targeting_map.png
│   └── fig06_county_summary.png
├── notebooks/
│   ├── 00_project_setup.ipynb              # Directory paths & environment setup
│   ├── 01_acs_collection.ipynb             # 2024 ACS 5-Year API extraction
│   ├── 02_nppes_collection.ipynb           # NPPES Massachusetts pharmacy registry extraction
│   ├── 03_fcc_exploration.ipynb            # FCC Broadband Data Collection exploration
│   ├── 04_fcc_processing.ipynb             # FCC location aggregation to 11-digit census tracts
│   ├── 05_cdc_places_collection.ipynb      # CDC PLACES hypertension medication (BPMED) extraction
│   ├── 06_acs_processing.ipynb             # ACS device, broadband & SDoH variable construction
│   ├── 07_data_integration.ipynb           # Master tract-level merge & codebook generation
│   ├── 08_digital_exclusion_index.ipynb    # PCA Digital Exclusion Index construction
│   ├── 09_exploratory_analysis.ipynb       # Distributions, deciles & age confounding checks
│   ├── 10_quality_assurance.ipynb          # Missingness & sensitivity checks
│   ├── 11_strategy_design.ipynb            # County-clustered OLS models (M1–M3) & priority ranking
│   ├── 12_figure_making.ipynb              # Publication maps, charts & system diagrams
│   └── test.ipynb                          # Scratchpad / validation checks
├── .gitignore
├── README.md
└── requirements.txt
```

---

## Data Sources & Index Construction
All datasets were standardized and merged on 11-digit U.S. Census tract FIPS codes (`tract_fips`):
* **2024 American Community Survey (ACS) 5-Year Estimates:** Household device/computer ownership, home internet subscriptions, poverty rate, educational attainment (`pct_bachelors_plus`), unemployment, renter share, median age, and total population (`1,620` MA tracts).
* **FCC Broadband Data Collection:** Share of residential/business locations lacking high-speed `<100/20 Mbps` service (`1,612` MA tracts).
* **CDC PLACES:** Tract-level crude prevalence of adults taking blood pressure medication (`BPMED_CrudePrev`, `1,597` MA tracts).
* **NPPES Registry:** Geocoded active community and retail pharmacies across Massachusetts (`n = 1,141`).
* **PCA Digital Exclusion Index:** Principal Component Analysis (PC1) combining four standardized digital access indicators across the complete-case analytic sample (**`n = 1,591` tracts**, mean `0.0`, right-skewed up to `+5.88`).

---

## Key Analytical Findings

### 1. Age Confounding ($R^2$: `0.007` $\rightarrow$ `0.573`)
In unadjusted decile comparisons, digital exclusion explains less than 1% of raw tract-level variation in blood pressure medication use ($R^2 = 0.007$) because older suburban tracts have higher baseline medication use (`+0.51 pp` per year of median age, $p < 0.001$), while the most digitally excluded urban tracts (`Decile 10`) have substantially younger populations. Controlling for median age and socioeconomic covariates increases explanatory power to **$R^2 = 0.573$ (57.3%)**.

### 2. County-Clustered OLS Regression Results
Across progressively stricter ordinary least squares (OLS) models with county-clustered standard errors:

| Model | Specification | Digital Exclusion $\beta$ | 95% CI | $p$-value | $R^2$ | Sample ($n$) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Model 1** | Unadjusted | `+0.75 pp` | `[+0.05, +1.44]` | `0.035` | `0.007` | `1,592` |
| **Model 2** | Age + SDoH Adjusted | **`+1.10 pp`** | **`[+0.48, +1.73]`** | **`0.001`** | **`0.573`** | `1,591` |
| **Model 3** | Age + SDoH + County Fixed Effects | Positive & Robust | — | `< 0.01` | **`0.592`** | `1,591` |

* **Practical Interpretation:** Each `+1 SD` increase in neighborhood digital exclusion is associated with **`+1.10 percentage points`** higher adult blood pressure medication prevalence—roughly **44 additional adults per 4,000-resident tract** (or `~130` extra adults across a 3-SD connectivity gap)—even when comparing tracts of similar age and socioeconomic status within the same county.

### 3. Top-10 Priority Tracts (Dual $\ge 75\text{th}$ Percentile Threshold)
Ranking tracts scoring in the top 25% statewide on **both** Digital Exclusion and BP Medication Burden (`priority_score = pct_rank(exclusion) + pct_rank(BPMED)`) identifies 10 primary intervention neighborhoods across five counties:

| Rank | Tract FIPS | County | Digital Exclusion Index | BP Med Prevalence (`BPMED`) | Priority Score |
| :---: | :--- | :--- | :---: | :---: | :---: |
| **#1** | `25009210301` | Essex | `+1.67` | `87.2%` | `1.967` |
| **#2** | `25009251100` | Essex | `+4.21` | `81.0%` | `1.956` |
| **#3** | `25023501204` | Plymouth | `+1.39` | `84.6%` | `1.940` |
| **#4** | `25005641101` | Bristol | `+3.44` | `80.3%` | `1.939` |
| **#5** | `25009207000` | Essex | `+3.46` | `80.2%` | `1.934` |
| **#6** | `25025110601` | Suffolk | `+1.39` | `82.1%` | `1.916` |
| **#7** | `25023510504` | Plymouth | `+1.86` | `80.0%` | `1.903` |
| **#8** | `25005651800` | Bristol | `+2.37` | `79.5%` | `1.894` |
| **#9** | `25013812103` | Hampden | `+1.07` | `81.6%` | `1.884` |
| **#10** | `25025101002` | Suffolk | `+1.16` | `80.6%` | `1.882` |

Spatial overlay with NPPES pharmacy coordinates confirms that these clusters (including Essex County and Metro Boston / Suffolk & Norfolk Counties) contain active local pharmacies and are **not** empty pharmacy deserts.

---

## Intervention Design: *The Pharmacy Bridge*
Rather than requiring patients to own smartphones or home broadband, *The Pharmacy Bridge* places automation behind the pharmacy counter while delivering human-centered care at the counter:
* **Communications:** Multilingual phone and landline outreach with zero patient portal or smartphone dependency (`$0` patient tech burden).
* **Education:** Pharmacist-led 90-day medication synchronization, multi-dose blister-pack calendars, and Community Health Worker (CHW) check-ins.
* **Innovation:** Automated back-office dispensing alerts flagging refill gaps (`PDC < 0.80` trigger) paired with *movement-as-medicine* blood pressure self-monitoring and physical activity counseling.
* **Core Design Considerations:** Community advisory board co-design in Priority Tracts; oral-tradition-friendly outreach honoring trust in familiar neighborhood pharmacists; broadband subsidy advocacy and med-sync reimbursement alignment; and cross-sector collaboration across independent pharmacies, health systems, CHWs, local boards of health, and broadband agencies.

---

## Setup & Reproduction

### 1. Environment Installation
Install all pinned dependencies (`geopandas==1.2.0`, `matplotlib==3.11.1`, `numpy==2.2.6`, `pandas==3.1.0`, `python-dotenv==1.1.0`, `requests==2.34.2`, `scikit-learn==1.9.1`, `scipy==1.17.1`, `seaborn==0.13.2`, `statsmodels==0.15.0`):
```bash
pip install -r requirements.txt
```

### 2. Pipeline Execution
1. Run notebooks `00_project_setup.ipynb` through `11_strategy_design.ipynb` sequentially in `notebooks/` to collect raw API data, build `ma_analysis_with_index.csv`, run county-clustered regressions, and export `top10_priority_tracts.csv` and `ma_county_summary.csv`.
2. Run `notebooks/12_figure_making.ipynb` to regenerate all maps, charts, and diagrams in `figures/`.

---

## References
* Anderson, T. "Socioeconomic Impacts of COVID-19 on Vulnerable Populations: A Global Perspective." *American Journal of Public Health*, vol. 111, no. 4, 2020.
* Bazelon, Coleman, Paroma Sanyal, and Yong Paek. *New Brattle Study Finds the Affordable Connectivity Program Pays for Itself.* The Brattle Group, Feb. 2025.
* Centers for Disease Control and Prevention (CDC). *Pharmacy-Based Interventions to Improve Medication Adherence.* Division for Heart Disease and Stroke Prevention, 2024.
* Centers for Disease Control and Prevention (CDC). *PLACES: Local Data for Better Health—Taking High Blood Pressure Medication (`BPMED`).* 2025/2026.
* Centers for Disease Control and Prevention (CDC). *Telehealth, Blood Pressure Control, and Challenges to Telehealth Access.* Best Practices Guide for Cardiovascular Disease Prevention.
* Perzigian, Asher. "Myths vs. Reality: The High-Stakes of Medication Adherence Amid America's Expanding Pharmacy Deserts." *MedCity News*, 12 Mar. 2026.