# 🛡️ Big Data Privacy Risk Governance & Linkage Attack Mitigation Engine

[![Python 3.11+](https://shields.io)](https://python.org)
[![Privacy Engineering](https://shields.io)](#layered-mitigation-pipeline)
[![Governance](https://shields.io)](#regulatory--ethical-alignment)

An end-to-end **Privacy Risk Assessment & Mitigation Framework** for multi-site **Public Health & Genomic Big Data**. Built to demonstrate why naive de-identification fails against quasi-identifier linkage attacks and how combining **$k$-Anonymity**, **$\ell$-Diversity**, **Differential Privacy ($\epsilon$-DP)**, and **Keyed Pseudonymization** eliminates re-identification risk while preserving analytical fairness across vulnerable populations.

---

## 🔬 Key Capabilities

1. **Automated Quasi-Identifier Linkage Audit:** Quantifies uniqueness ($k=1$) and high-risk exposure ($k < 5$) when direct identifiers (`Name`, `Health ID`) are dropped without generalizing demographic quasi-identifiers (`Age`, `Sex`, `PIN Code`).
2. **Defense-in-Depth Anonymization Pipeline:**
   * **$k$-Anonymity ($k \ge 10$):** Epidemiological age bracketing + regional PIN masking.
   * **$\ell$-Diversity ($\ell \ge 3$):** Prevents attribute disclosure / homogeneity attacks across clinical diagnoses.
   * **Differential Privacy ($\epsilon = 0.5$):** Calibrated Laplace noise on sensitive financial claims.
   * **Salted `BLAKE2b` Tokenization:** Enables privacy-preserving longitudinal cohort joins without exposing national health IDs.
3. **Vulnerable Cohort Fairness Verification:** Benchmarks statistical utility parity across `Rural_Tribal_Cohort` and `Elderly_Dependent` subgroups to prevent algorithmic neglect or discriminatory profiling.

---

## 🚀 Quickstart

```bash
pip install numpy pandas matplotlib
python activity4_risk_mitigation.py
