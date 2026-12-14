<div align="center">

# 📉 SmartSpindle: Industrial Downtime & Cost Optimizer

### *Predicting industrial CNC milling machine failures to minimize operational downtime and maintenance costs.*

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Random_Forest-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![LightGBM](https://img.shields.io/badge/LightGBM-Benchmark-9ACD32?style=for-the-badge)](https://lightgbm.readthedocs.io/)
[![Optuna](https://img.shields.io/badge/Optuna-Bayesian_Tuning-4A90E2?style=for-the-badge)](https://optuna.org/)
[![SHAP](https://img.shields.io/badge/SHAP-Explainability-FF2B2B?style=for-the-badge)](https://shap.readthedocs.io/)

</div>

---

## Overview

**SmartSpindle** demonstrates an end-to-end industrial data science pipeline built for the **DS-Accelerator Bootcamp (WeCogno)**. Centered on telemetry from a CNC milling machine across **9,203 machined parts**, it frames predictive maintenance as a **cost-sensitive binary classification problem** under severe class imbalance (**3.41% failure rate**).

On the factory floor, an unplanned breakdown in the middle of a cycle destroys the part, halts the production line, and requires emergency repair — costing **10x more** than a scheduled preventive intervention ($10:1$ cost matrix). Because standard metrics like F1-Score assign equal weight to precision and recall, they fail to capture this financial asymmetry. Every architectural decision in this project — from physics-informed feature engineering and covariate shift auditing (PSI) to **4-Fold Cross-Validation (K-Fold)** with a strict **Out-Of-Time (OOT) blind test** and **lead-time forecasting ($t-1$)** — is designed to eliminate target leakage and maximize **Net Financial Savings (59.73%)**.

---

## Key Highlights

- **Financial Return Over Generic Metrics:** Replaced standard F1-Score optimization with direct industrial accounting. The champion model achieved **59.73% Net Financial Savings**, reducing operational failure costs from `370 u.m.` to **`149 u.m.`** alongside a **`0.7292` PR-AUC** in the blind OOT test.
- **Physics-Informed Feature Engineering & PSI Screening:** Raw temperature sensors suffered from severe seasonal covariate shift ($\text{PSI} > 0.80$). Replacing them with thermodynamic gradients ($\Delta T$) and cooling efficiency indices preserved physical failure signatures (`Modo C`) while achieving $\text{PSI} < 0.10$ and eliminating collinearity ($|r| < 0.85$).
- **Cost-Driven Bayesian Optimization (K-Fold OOF):** Instead of optimizing statistical log-loss on a single split, **Optuna** was configured over a **4-Fold Cross-Validation** scheme to directly minimize the **Out-Of-Fold (OOF) Industrial Cost Function**: $\text{Cost} = 1 \times (\text{TP} + \text{FP}) + 10 \times \text{FN}$.
- **Dynamic Reset & Zero Hysteresis:** Lead-lag event studies ($t-10$ to $t+10$) proved a **68.86% drop in predicted risk** immediately after a failure ($t+1$), confirming that historical memory features (`pecas_desde_ultima_parada`) act as an effective operational pressure-relief valve.
- **Physical Sensor Frontier Diagnosis:** Failure mode auditing via **SHAP** revealed **100% Recall** on mechanical overstrain (`Modo A`) and power collapse (`Modo D`), while proving that residual False Negatives stem from silent tool micro-fractures (`Modo B`), guiding concrete hardware recommendations (piezoelectric accelerometers and acoustic emission sensors).

---

## Pipeline Architecture

```mermaid
flowchart LR
    A[🏭 Raw CNC Telemetry] --> B[🔬 EDA & Baseline]
    B --> C[⚙️ Physics Feature Eng. & PSI]
    C --> D[📈 K-Fold CV & Optuna]
    D --> E[🔍 SHAP & Lead-Time V3]

    style A fill:#4B8BBE,color:#fff,stroke:none
    style B fill:#306998,color:#fff,stroke:none
    style C fill:#FFD43B,color:#333,stroke:none
    style D fill:#9ACD32,color:#333,stroke:none
    style E fill:#F2C811,color:#333,stroke:none
```

| Stage | Notebook | What happens |
|---|---|---|
| **1. EDA & Baseline** | `01_eda.ipynb` | Data integrity validation, bimodal sensor regimes, prior shift detection, and initial $10:1$ cost threshold sweep. |
| **2. Feature Engineering** | `02_feature_eng.ipynb` | Creation of kinematic, thermodynamic, and lagged inertia features (`shift(1)`). Strict pruning via Pearson ($|r| \ge 0.85$) and PSI ($< 0.10$), exporting the 12-feature ABT. |
| **3. Static Benchmark** | `03_modelagem.ipynb` | Chronological 60/20/20 split comparing Logistic Regression, Random Forest, and LightGBM. Diagnosis of single-window threshold overfitting. |
| **4. K-Fold Optimization V2** | `04_modelagem_2.ipynb` | Transition to 80/20 dev/OOT split with **4-Fold Cross-Validation**. Optuna tuning on Random Forest, OOF threshold calibration, SHAP audit, and *Spike-and-Reset* validation. |
| **5. Lead-Time Target V3** | `05_modelagem_3.ipynb` | Operational anticipation formulation ($y_{t-1} = \text{parada}_{t+1}$) to evaluate predictive power one full cycle **before** physical tool fracture occurs. |

---

## Challenges & How We Overcame Them

<table>
<tr>
<td width="33%" valign="top">

**🌡️ Seasonal Drift & Collinearity**

Raw temperature sensors (`temp_entrada_c` and `temp_processo_c`) exhibited critical temporal drift ($\text{PSI} = 3.24$ and $0.81$) due to external factory climate, alongside exact mathematical collinearity ($r = 1.00$) among power/speed transforms. We purged raw temperatures and redundant units, isolating thermal dissipation via $\Delta T$ and `indice_arrefecimento` while retaining a lean, orthogonal 12-feature ABT.

</td>
<td width="33%" valign="top">

**📉 Regime Shifts & Threshold Overfitting**

In Notebook 03, calibrating the decision threshold on a single static validation window (39 failures) caused threshold overfitting in the blind test. Furthermore, production exhibited a severe failure storm in Fold 2 (**9.17% breakdown rate** vs. 3.41% average). Implementing a **4-Fold Cross-Validation (K-Fold)** scheme exposed the threshold optimizer to multiple operational regimes, stabilizing the OOF cut-off at `0.64` and cutting False Positives by **77.2%**.

</td>
<td width="33%" valign="top">

**🛠️ The Tool Wear Blind Spot (Modo B)**

Models initially missed tool wear failures (`Modo B`) when worn inserts ($\ge 198\text{ min}$) operated under light torque and healthy cooling ($\Delta T \approx 11^\circ\text{C}$). We engineered `flag_desgaste_critico` and the inverse effort ratio `razao_desgaste_torque` ($\frac{\text{uso}}{\text{torque} + 1}$), boosting linear OOT PR-AUC from `0.42` to `0.59` and proving via SHAP the exact physical limits of current telemetry.

</td>
</tr>
</table>

---

## Tech Stack

<table>
  <tr>
    <td><b>Core & Data</b></td>
    <td>Python 3.11 · Pandas · NumPy · CSV/Parquet Pipelines</td>
  </tr>
  <tr>
    <td><b>Machine Learning</b></td>
    <td>Scikit-Learn (Random Forest, Logistic Regression, Pipelines, ColumnTransformer) · LightGBM</td>
  </tr>
  <tr>
    <td><b>Validation & Tuning</b></td>
    <td>4-Fold Cross-Validation (K-Fold) · Out-Of-Time (OOT) Blind Testing · Optuna (Bayesian TPE Sampler)</td>
  </tr>
  <tr>
    <td><b>Explainability & Audit</b></td>
    <td>SHAP (TreeExplainer) · Population Stability Index (PSI) · Failure Mode Decomposition</td>
  </tr>
  <tr>
    <td><b>Visualization</b></td>
    <td>Matplotlib · Seaborn</td>
  </tr>
</table>

---

## Project Structure

```bash
Preventive_maint/
│
├── data/
│   ├── raw/
│   │   └── dados_aula.csv                      # Raw CNC telemetry (9,203 parts x 14 cols)
│   └── processed/
│       └── abt_fresadora_modelagem.csv         # Homologated ABT (12 features + audit metadata)
│
├── docs/
│   ├── Images/                                 # Exported high-res plots (ROC, PR, SHAP)
│   ├── 02tcchoradapratica.pdf                  # Business case & problem framing
│   └── dicionario_dados.md                     # Telemetry data dictionary
│
├── notebooks/
│   ├── 01_eda.ipynb                            # Exploratory Data Analysis & Baseline
│   ├── 02_feature_eng.ipynb                    # Physics Feature Eng., PSI & Collinearity
│   ├── 03_modelagem.ipynb                      # Static 60/20/20 Benchmark (LogReg, RF, LGBM)
│   ├── 04_modelagem_2.ipynb                    # 4-Fold CV (80/20), Optuna RF & SHAP Audit
│   └── 05_modelagem_3.ipynb                    # Operational Lead-Time Modeling (Target t-1)
│
├── .gitignore
├── README.md
└── requirements.txt
```

---

## Key Results (Blind Out-Of-Time Test — 1,841 Parts)

| Model & Validation Strategy | Threshold (OOF) | ROC-AUC (OOT) | PR-AUC (OOT) | TP | FP | FN | Operational Cost (u.m.) | Net Savings (%) |
|---|---|---|---|---|---|---|---|---|
| **No Model (Status Quo)** | — | `0.5000` | `0.0201` | 0 | 0 | 37 | `370 u.m.` | `0.00%` |
| **Logistic Regression (Static 60/20/20)** | `0.93` | `0.9282` | `0.5859` | 13 | 5 | 24 | `258 u.m.` | `30.27%` |
| **Logistic Regression (4-Fold CV 80/20)** | `0.67` | `0.9524` | `0.6027` | 23 | 22 | 14 | `185 u.m.` | `50.00%` |
| **Random Forest Default (4-Fold CV 80/20)** | `0.11` | `0.9468` | `0.7538` | 29 | 57 | 8 | `166 u.m.` | `55.14%` |
| **🏆 Random Forest Optimized (4-Fold CV 80/20)** | **`0.64`** | **`0.9809`** | **`0.7292`** | **26** | **13** | **11** | **`149 u.m.`** | **`59.73%`** |

> **Champion Setup:** `RandomForestClassifier` (`n_estimators=150`, `max_depth=12`, `min_samples_leaf=9`, `max_features=0.4`, `class_weight="balanced"`) · **Validation:** 4-Fold Cross-Validation (K-Fold) on 80% Dev + 20% Blind OOT.

**Top Predictive Features (Global |SHAP| Impact on OOT):**
1. `desgaste_torque` *(Mechanical stress interaction: $\text{Usage} \times \text{Torque}$)*
2. `velocidade_rpm` *(Spindle rotational speed — kinematic collapse indicator)*
3. `torque_nm` *(Instantaneous cutting load)*
4. `desvio_potencia_quad` *(Quadratic deviation from nominal $6.28\text{ kW}$ power)*
5. `uso_ferramenta_min` & `flag_desgaste_critico` *(Cumulative tool horimeter & $\ge 198\text{ min}$ barrier)*

---

## About the Author

I'm a Data Scientist focused on building robust, explainable, and business-driven machine learning solutions. Rather than treating models as black boxes, I combine domain physics, strict anti-leakage validation protocols, and financial optimization to solve real operational bottlenecks. This repository reflects my commitment to software engineering best practices, critical data analysis, and transparent technical storytelling.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gabriel-chaves-veras)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Gabverz)

</div>
