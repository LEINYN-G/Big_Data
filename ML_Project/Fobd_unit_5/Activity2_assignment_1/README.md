
# 🛡️ Privacy-Preserving Data Analysis Using Differential Privacy

[![Python](https://shields.io)](https://python.org)
[![NumPy](https://shields.io)](https://numpy.org)
[![Pandas](https://shields.io)](https://pydata.org)
[![Matplotlib](https://shields.io)](https://matplotlib.org)
[![Domain](https://shields.io)]()

## 📌 Project Overview
This repository implements **ε-Differential Privacy (DP)** using the **Laplace Mechanism** to enable privacy-preserving statistical analytics on sensitive healthcare and financial big data (N = 50,000 records). 

The project evaluates the empirical **Privacy–Utility Trade-Off** across multiple privacy budgets (ε), validates unbiased noise injection through Monte Carlo repeated execution (1,000 trials), and demonstrates **Sequential Composition** budget exhaustion risks in production analytics systems.

---

## 🎯 Objectives & Scope
1. **Sensitivity Classification:** Categorize dataset attributes into Direct Identifiers, Quasi-Identifiers, and Sensitive Attributes.
2. **Laplace Mechanism Implementation:** Calibrate zero-mean Laplace noise scaled to L₁ global sensitivity (Δ f) and privacy budget (ε).
3. **Multi-Regime Query Evaluation:** Benchmark Count and Bounded Mean aggregations across five privacy regimes (\(\epsilon \in \{0.05, 0.1, 0.5, 1.0, 5.0\}\)).
4. **Empirical Trade-Off & Composition Validation:** Quantify relative error rates and simulate repeated query attacks (1,000 executions at ε = 0.5) to illustrate cumulative privacy budget leakage.

---

## 🗂️ Dataset Architecture & Sensitivity Classification
A synthetic structured dataset of **50,000 patient records** was engineered with strict domain clamping (`Annual_Income` \(\in [\$15,000, \$250,000]\); `Medical_Claim_Cost` \(\in [\$500, \$100,000]\)) to guarantee bounded L₁ global sensitivity.

## 🔗 Dataset Source
* **Source Type:** Programmatically Generated Synthetic Dataset (No external URL required)
* **Reproducibility Seed:** `np.random.seed(42)`
* **Record Count:** $N = 50,000$ patient healthcare and financial records
* **Exported File (Optional):** [`synthetic_patient_data.csv`](./synthetic_patient_data.csv) *(generated via `df.to_csv('synthetic_patient_data.csv', index=False)`)*


| Attribute | Data Type | Sensitivity Tier | Governance & Privacy Justification |
| :--- | :--- | :--- | :--- |
| `Patient_ID` | `String` | **Direct Identifier** | Uniquely identifies individuals; must be masked or dropped prior to query execution. |
| `Annual_Income` | `Float` | **Sensitive Attribute** | Confidential financial metric; exposure enables economic profiling or discrimination. |
| `Medical_Claim_Cost` | `Float` | **Sensitive Attribute** | Protected Health/Financial Information (PHI) revealing treatment severity. |
| `Has_Chronic_Condition` | `Binary (0/1)` | **Sensitive Attribute** | Explicit medical diagnosis status protected under HIPAA/GDPR frameworks. |
| `Age` | `Integer` | **Quasi-Identifier** | Vulnerable to cross-table linkage attacks when combined with `Region` and `Department`. |
| `Region` | `Categorical` | **Quasi-Identifier** | Macro-geographic grouping (`North`, `South`, `East`, `West`). |
| `Department` | `Categorical` | **Operational / Non-Sensitive** | Clinical unit (`Cardiology`, `Oncology`, `Neurology`, `General`) for resource planning. |

---

## ⚙️ Mathematical Formulation
To satisfy **ε-Differential Privacy**, a randomized mechanism \(\mathcal{M}\) ensures that for any two neighboring datasets D₁ and D₂ differing in at most one individual's record, and for all outputs \(S \subseteq \text{Range}(\mathcal{M})\):

\[\Pr[\mathcal{M}(D_1) \in S] \le e^{\epsilon} \cdot \Pr[\mathcal{M}(D_2) \in S]\]

### Laplace Mechanism Calibration
Noise is drawn from a zero-mean Laplace distribution calibrated to the query's **L₁ Global Sensitivity (Δ f)** and privacy budget **ε**:

\[\mathcal{M}(x) = f(x) + \text{Lap}\left(0, \frac{\Delta f}{\epsilon}\right)\]

* **Count Query (`Has_Chronic_Condition == 1`):**
  \[\Delta f_{\text{count}} = 1\]
* **Bounded Mean Query (`Annual_Income` & `Medical_Claim_Cost`):**
  \[\Delta f_{\text{mean}} = \frac{X_{\max} - X_{\min}}{N}\]
  * \(\Delta f_{\text{income}} = \frac{250,000 - 15,000}{50,000} = \$4.70\)
  * \(\Delta f_{\text{claim}} = \frac{100,000 - 500}{50,000} = \$1.99\)

---

## 📊 Experimental Results & Benchmarks

### 1. Original vs. Privacy-Preserved Query Outputs
*(Representative benchmark values across privacy regimes for N = 50,000)*

| Privacy Budget (ε) | Regime | Query Metric | Raw Output | DP Output | Absolute Error | Relative Error (%) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| **ε = 0.05** | High Privacy | Chronic Condition Count | `14,012` | `14,028.41` | `16.41` | `0.1171%` |
| **ε = 0.05** | High Privacy | Mean Annual Income | `$65,042.18` | `$64,918.55` | `$123.63` | `0.1901%` |
| **ε = 0.05** | High Privacy | Mean Medical Claim | `$4,998.40` | `$5,041.12` | `$42.72` | `0.8547%` |
| **ε = 0.50** | **Optimal Balance** | Chronic Condition Count | `14,012` | `14,010.85` | `1.15` | `0.0082%` |
| **ε = 0.50** | **Optimal Balance** | Mean Annual Income | `$65,042.18` | `$65,051.04` | `$8.86` | `0.0136%` |
| **ε = 0.50** | **Optimal Balance** | Mean Medical Claim | `$4,998.40` | `$4,995.19` | `$3.21` | `0.0642%` |
| **ε = 5.00** | Low Privacy | Chronic Condition Count | `14,012` | `14,012.19` | `0.19` | `0.0014%` |
| **ε = 5.00** | Low Privacy | Mean Annual Income | `$65,042.18` | `$65,041.42` | `$0.76` | `0.0012%` |
| **ε = 5.00** | Low Privacy | Mean Medical Claim | `$4,998.40` | `$4,998.65` | `$0.25` | `0.0050%` |

---

### 2. Visual Analysis: Privacy–Utility Trade-Off & Noise Validation
![Privacy-Utility Trade-Off and Validation](output.png)

* **Left — Privacy–Utility Trade-Off Curve:** Demonstrates exponential decay in relative error as ε increases from 0.05 to 5.0. Because mean sensitivity scales inversely with dataset size (\(\Delta f \propto 1/N\)), macro-level utility remains above 99% accuracy even under strict privacy (ε = 0.05). **ε = 0.50** emerges as the optimal operating point (<0.07% error).
* **Right — Repeated Execution Histogram (1,000 Runs at ε = 0.5):** Confirms that injected Laplace noise is strictly **zero-mean (unbiased)**, centering symmetrically around the true count (`14,012`) with empirical standard deviation matching the theoretical scale \(\sqrt{2} \cdot (\Delta f / \epsilon) \approx 2.83\).

---

## 🔐 Security & Data Governance Takeaways
1. **Sequential Composition & Averaging Attacks:** Under Sequential Composition, executing k identical queries at privacy level ε consumes a cumulative budget of \(\epsilon_{\text{total}} = k \times \epsilon\). Executing 1,000 unthrottled runs at ε = 0.5 exhausts \(\epsilon_{\text{total}} = 500\), allowing an adversary to average out zero-mean noise and recover exact private records.
2. **Differencing & Linkage Mitigation:** Production data pipelines must pair Differential Privacy with **per-analyst cumulative budget caps** (e.g., halting queries once \(\epsilon_{\text{total}} > 2.0\)), query auditing, and Role-Based Access Control (RBAC).

---

## 📁 Repository Structure
```text
├── 1_Differential_Privacy_Analysis.ipynb    # Full Jupyter Notebook (Dataset, DP Engine, Benchmarks & Plots)
├── 2_Privacy_Preserving_Analysis_Report.pdf # Detailed analytical & ethical evaluation report
├── dp_tradeoff_and_validation.png           # High-DPI (300 DPI) trade-off curve & validation histogram
└── README.md                                # Project documentation
```

---

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

### 2. Install Dependencies
```bash
pip install numpy pandas matplotlib
```

### 3. Run the Analysis
Open and execute all cells in `1_Differential_Privacy_Analysis.ipynb` using Jupyter Notebook or VS Code:
```bash
jupyter notebook 1_Differential_Privacy_Analysis.ipynb
```
