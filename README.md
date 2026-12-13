# NASA Near-Earth Object (NEO) Collision Risk & Radar Triage

## 1. Student Information
* **Name:** Adinda Rosy Djalins
* **NIM:** 2802529506
* **Class:** LA18

---

## 2. Project Overview
This project develops a decision-support analytics pipeline for planetary defense screening using NASA Near-Earth Object (NEO) orbital and impact catalog records (`n = 15,634` objects, including `679` Sentry-monitored candidates and `14,955` unmonitored discoveries). Across descriptive, predictive, and prescriptive stages, the analysis examines how orbital families, multi-decade impact windows, and physical dimensions differentiate Sentry watchlist objects; trains leakage-free classification models (Logistic Regression, Random Forest, and Gradient Boosting) using only baseline first-day telescope parameters; and translates model probabilities into a two-stage radar observation triage policy (`Pred. Risk ≥ 3%`, ranked by `Risk × Diameter³`) that captures `87.3%–87.4%` of expected cumulative kinetic impact hazard within fixed quarterly radar budgets.

---

## 3. Dataset Source & License
* **Dataset:** NASA Near-Earth Objects (NEO) & Sentry Impact Risk Catalog (`orbits.csv` and `impacts.csv`)
* **Source URL:** [https://www.kaggle.com/datasets/nasa/asteroid-impacts](https://www.kaggle.com/datasets/nasa/asteroid-impacts) *(NASA Jet Propulsion Laboratory / CNEOS public catalog)*
* **License:** CC0: Public Domain (NASA Open Data Policy)

---

## 4. Research Questions
1. **Descriptive (Q1):** Which orbital classifications (Apollo, Aten, Amor, Atira) have the highest proportion of Sentry-monitored impact candidates?
2. **Descriptive (Q2):** How are potential impact windows (Period Start to Period End) distributed across the coming decades for Sentry-monitored objects?
3. **Descriptive (Q3):** How do Asteroid Diameter, Asteroid Velocity, and Orbital Reference (observation confidence) vary across higher vs. lower Palermo Scale risk tiers?
4. **Predictive (Q4):** Can we accurately predict whether a newly cataloged Near-Earth Object will require Sentry collision monitoring (is_sentry_monitored) using only its baseline orbital geometry and brightness parameters?
5. **Predictive (Q5):** Which baseline orbital features most strongly drive an asteroid's probability of being flagged for Sentry monitoring?
6. **Prescriptive (Q6):** Given a fixed quarterly capacity of follow-up radar observation slots (top `10%–20%` of flagged candidates), which specific asteroids should leadership prioritize to maximize expected cumulative hazard reduction?

---

## 5. Interactive Dashboard
* **Live Public Dashboard (No Login Required):** [https://adindadjalins.github.io/uas-2802529506-nasa-asteroid-triage/dashboard/dashboard.html](https://adindadjalins.github.io/uas-2802529506-nasa-asteroid-triage/dashboard/dashboard.html)
* **Repository File Path:** `dashboard/dashboard.html` (standalone HTML + Plotly.js dashboard with interactive Orbit Class, Quarterly Radar Capacity, and Minimum Risk Gate filters, plus a secondary Appendix page).

---

## 6. Repository Structure & Instructions to Run the Notebook
```text
uas-2802529506-nasa-asteroid-triage/
├── README.md
├── requirements.txt
├── report/
│   └── Report_2802529506_AdindaRosyDjalins.pdf
├── notebook/
│   └── 2802529506_analysis.ipynb
├── dashboard/
│   ├── dashboard.html
│   └── screenshots/
├── data/
│   ├── raw/
│   └── processed/
└── pipeline/
    └── data_pipeline.png
```

---

## 7. Statement on Use of AI Tools
* **AI Tool Used:** Google Gemini
* **Purpose of Use:** Used to help structure Python data-cleaning and modeling scripts (`pandas`, `scikit-learn`, `scipy`, `matplotlib`), verify statistical test implementations, format summary tables, and build the standalone HTML/Plotly.js dashboard (`dashboard/dashboard.html`).
* **Example Prompts:**
  1. *"I have two NASA asteroid datasets (`orbits.csv` and `impacts.csv`). How can I combine them to frame a decision-support problem with descriptive, predictive, and prescriptive research questions for my Enterprise Analytics final project?"*
  2. *"What operational decision could a planetary defense team make using a Sentry monitoring prediction model, and how can we simulate limited telescope or radar observation capacity?"*
  3. *"Generate an HTML dashboard with KPI cards, charts, and filters using a unified color palette, plus a second Appendix page for supporting tables."*
* **What Was Changed in the Output:**
  * **Question 4 Chart:** Swapped multi-metric AUC bar charts for a simpler stacked bar chart showing exact counts of real Sentry candidates caught vs. missed.
  * **Question 6 Triage Rule & Chart:** Added a `3%` minimum risk filter (`Pred. Risk ≥ 3%`) before ranking by `Risk × Diameter³` so large, distant low-risk asteroids (`1036 Ganymed`) did not take radar slots from close-approaching candidates, and simplified the chart to display only the Top 10 priority targets.
  * **Dashboard Layout & KPIs:** Expanded the main view from four charts to all six research question charts (`Q1–Q6`) and changed the top KPI cards to show overarching catalog totals and baselines rather than repeating chart metrics.
