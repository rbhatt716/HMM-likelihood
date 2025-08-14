# 🧮 HMM Likelihood Function – Python Implementation

This repository implements the likelihood function for a Hidden Markov Model (HMM), including support for left truncation and misclassification. It provides modular functions to compute hazard functions, probability and intensity matrices, and the overall log-likelihood for individual subjects.

---

## 📁 File Overview

| File Name                   | Description |
|----------------------------|-------------|
| `hazardfunction.py`        | Defines the hazard function. |
| `Ematrix.py`               | Creates the misclassification matrix. |
| `L_i.py`                   | Calculates the left truncation contribution to the (log)likelihood for subject *i*. |
| `L_i_lt.py`                | Calculates the (log)likelihood for subject *i*. |
| `L_i_lt_mats.py`           | Calculates the left truncation probability matrices for subject *i*. |
| `L_i_mats.py`              | Calculates the probability matrices for subject *i*. |
| `mat.py`                   | Calculates all probability matrices based on the observed state. |
| `likelihood.py`            | Computes the full likelihood function. Inputs must be defined by the user. |
| `likelihood-R’s MacBook Pro.py` | *Possibly a temporary or auto-named file — consider renaming or removing this.* |
| `P_matrix.py`              | Calculates the probability matrix. |
| `Q_matrix.py`              | Calculates the intensity matrix. |

---

## 🚀 Getting Started

### ✅ Requirements

- Pandas
- NumPy
- SciPy
- functools
- math


