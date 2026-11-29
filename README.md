# PERCYMAT v2.4 🧬

**PERCYMAT** is an interactive web application developed in R (Shiny) designed for predictive modeling and Artificial Intelligence (AI) assisted diagnosis in the context of **Chronic Lymphocytic Leukemia (CLL)**.

The computational pipeline is engineered to align with **TRIPOD-AI** guidelines, mitigating optimism bias (overfitting) and preventing scaling data leakage in clinical cohorts.

---

## ⚖️ Citation & Attribution Clause

If you use this application, its source code, the underlying algorithmic architecture, or any generated results for clinical practice, research, academic publications, or commercial purposes, **you must explicitly cite and credit the author:**

> **Dr. Quentin AMIOT**
> *Author and Principal Developer of PERCYMAT v2.4*

**Recommended Citation Format for Publications:**
> *Amiot, Q. (2026). PERCYMAT v2.4: Advanced AI-driven pipeline for Chronic Lymphocytic Leukemia cytometric modeling and diagnosis. GitHub Repository.*

---

## 📑 Table of Contents
1. [Core Features](#-core-features)
2. [Step-by-Step Installation & Launch (from GitHub)](#%EF%B8%8F-step-by-step-installation--launch-from-github)
3. [Required Data Format (CSV / Excel)](#-required-data-format-csv--excel)
4. [Step-by-Step User Guide](#-step-by-step-user-guide)
5. [Algorithmic Architecture](#-algorithmic-architecture)

---

## 🚀 Core Features

The application is built on a modular Shiny architecture (`global.R`, `mod_modeling.R`, `mod_diagnosis.R`, `mod_methodology.R`, `app.R`) and is organized into 3 tabs:

| Tab | Description |
| :--- | :--- |
| **1. MODELING** | Import training and optional external validation cohorts (`.csv`, `.xls`, `.xlsx`). Automatically generate pairwise combinatorial ratios from base markers and run an Elastic-Net Grid Search within 5-Fold Cross-Validation. Evaluate performances via interactive curves (ROC, PR-AUC, Calibration, DCA) and explore atypical profiles with UMAP, HDBSCAN, and Isolation Forest. |
| **2. DIAGNOSIS** | Input a new patient's raw cytometric markers (MFI). Compute the real-time calibrated CLL probability, a **95% Conformal Prediction** certainty set, and a local Explainable AI (XAI) contribution chart (Log-Odds breakdown). |
| **3. METHODOLOGY** | Built-in technical documentation detailing the mathematical equations and validation workflow (Ratio Engineering, 5-Fold Cross-Validation, In-Fold Z-score Scaling, Out-Of-Fold Bayesian Platt Scaling, HDBSCAN, Isolation Forest, Local Log-Odds XAI, and Conformal Prediction). |

---

## ⚙️ Step-by-Step Installation & Launch (from GitHub)

### Step 1: Install R and RStudio
1. Download and install **R** from [CRAN](https://cran.r-project.org/).
2. Download and install **RStudio Desktop** (recommended) from [Posit](https://posit.co/download/rstudio-desktop/).

### Step 2: Download PERCYMAT from GitHub
* **Option A — Direct Download (No Git required):**
  1. On this GitHub repository page, click the green **`<> Code`** button.
  2. Click **`Download ZIP`**.
  3. Extract the `.zip` archive to a folder on your computer.
* **Option B — Using Git (Command Line):**
  ```bash
  git clone [https://github.com/YOUR_USERNAME/PERCYMAT.git](https://github.com/YOUR_USERNAME/PERCYMAT.git)
  cd PERCYMAT
  ```

### Step 3: Install Required R Packages
Open **RStudio**, paste the following command into the **Console**, and press `Enter` (only required once):

```r
required_packages <- c(
  "shiny", "pROC", "shinythemes", "glmnet", "DT",
  "ggplot2", "arm", "dplyr", "PRROC", "readxl",
  "scales", "umap", "pheatmap", "dbscan", "isotree", "caret"
)

missing_packages <- setdiff(required_packages, rownames(installed.packages()))
if (length(missing_packages) > 0) {
  install.packages(missing_packages)
}
```
*(Base R packages `stats` and `tools` are included natively with R.)*

### Step 4: Launch the Application
1. In RStudio, open **`app.R`** (`File > Open File...`).
2. Click the **`Run App`** button at the top-right corner of the script editor.
   * *Alternatively, run this command in the RStudio Console from the project folder:*
     ```r
     shiny::runApp("app.R")
     ```
3. The **PERCYMAT v2.4** interface will open automatically in your default web browser (or the RStudio Viewer).

---

## 📊 Required Data Format (CSV / Excel)

PERCYMAT accepts **CSV** (`.csv`, comma- or semicolon-separated) and **Excel** (`.xls`, `.xlsx`) files. Rows containing missing values (`NA`) are automatically removed upon import.

Your dataset must follow this exact column nomenclature:

* **`LLC` (or `LLC_1`) — Required**: Binary target column representing the final diagnosis (`1` = CLL, `0` = Other / Non-CLL).
* **Biomarker Columns (MFI) — Required**: All numeric columns corresponding to biological markers expressed as raw MFI (Mean Fluorescence Intensity). The pipeline automatically detects these base markers and generates all pairwise combinatorial features (`A/B`, `A/(A+B)`, `log(A/B)`, `(A-B)/(A+B)`).
* **`Matutes` — Optional**: Numeric column containing the human Matutes score (`0` to `5`). If present, PERCYMAT excludes it from model predictors and automatically generates Matutes vs. AI reclassification tables, NRI / DeLong statistical comparisons, and a hierarchical clustering Heatmap for `Matutes = 3` cases.
* **`ID_Interne` — Optional**: Patient identifier column. If omitted, identifiers are automatically generated as `Patient_1`, `Patient_2`, etc. (and `Ext_1`, `Ext_2`, etc. for the external cohort).

---

## 📖 Step-by-Step User Guide

### 1. Import Data & Train the Model (`1. MODELING` tab)
1. Under **Training Cohort**, click **`Browse...`** and select your training `.csv` or `.xlsx` file. Wait for the *"Training Cohort Imported"* confirmation popup.
2. *(Optional)* Under **External Validation Cohort**, click **`Browse...`** and select an independent validation `.csv` or `.xlsx` file containing the same marker columns and target column (`LLC` or `LLC_1`).
3. Click the green **`RUN MODELING`** button. A progress bar tracks data cleaning, combinatorial variable generation, 5-Fold Cross-Validation, and calibration until the *"Modeling Complete"* popup appears.

### 2. Analyze Performances & Atypical Cases (`1. MODELING` sub-tabs)
* **Performances**: Inspect cohort properties, Out-Of-Fold metrics (AUC with 95% CI, Sensitivity/Specificity, Brier Score, PR-AUC, Calibration Intercept/Slope, Emax, ICI), external validation metrics, cohort AUC gap comparison, and interactive plots (ROC, Calibration, PR-AUC, Decision Curve Analysis).
* **Model Coefficients**: View the top positive and negative predictive markers and search/sort the full table of non-zero Elastic-Net coefficients.
* **Clusters & Atypia**:
  * Review the **PERCYMAT vs. Matutes** reclassification chart, NRI/DeLong statistics, confidence zone table, and `Matutes = 3` Heatmap (if the `Matutes` column is provided).
  * Click any point on the **UMAP / HDBSCAN** or **Matutes** plots—or click any row in the **Atypical Patients (Summary)** / **Details of all Patients** tables—to highlight that patient across charts and display their top intra-group Z-score deviations.

### 3. Predict a New Patient (`2. DIAGNOSIS` tab)
1. Switch to the **`2. DIAGNOSIS`** tab (available once a model has been trained).
2. Enter the patient's raw MFI values into the dynamically generated marker fields.
3. Click **`CALCULATE CLL PROBABILITY`** to display:
   * The calibrated **CLL Probability** (color-coded by Red / Yellow / Green confidence zone).
   * The **95% Conformal Prediction** certainty set (`{ CLL }`, `{ Other }`, or `{ CLL OR Other }`).
   * The **Local Log-Odds Explanation (XAI)** bar chart detailing the exact mathematical contribution ($\beta_i \times Z_{x_i}$) of the top variables for that patient.

---

## 🧠 Algorithmic Architecture

PERCYMAT v2.4 implements the following statistical learning pipeline:

1. **Pairwise Ratio Engineering**: Systematically generates 4 transformations per marker pair (`A/B`, `A/(A+B)`, `log(A/B)`, `(A-B)/(A+B)`) via a unified feature builder (`build_feature_matrix`) shared across training, external validation, and single-patient diagnosis.
2. **5-Fold Cross-Validation & In-Fold Z-Score Scaling**: Performs `center`/`scale` standardization and Elastic-Net hyperparameter tuning ($\alpha \in [0, 1]$ by steps of 0.05; 100-point $\lambda$ grid) strictly inside the training folds.
3. **Elastic-Net Regularization**: Combines L1 (Lasso) and L2 (Ridge) penalties with inverse-frequency class weights to select discriminative markers while handling collinearity.
4. **Out-Of-Fold Bayesian Platt Scaling**: Calibrates raw log-odds predictions using a Bayesian logistic regression model (`arm::bayesglm`) fitted on Out-Of-Fold (OOF) cross-validated probabilities.
5. **Conformal Prediction & Adaptive Confidence Zones**: Wraps individual predictions with a 95% conformal quantile derived from OOF non-conformity scores, alongside adaptive Red/Yellow/Green clinical thresholds.
6. **Topographical Anomaly Detection & Local XAI**: Combines UMAP projection, HDBSCAN density-based clustering, an Isolation Forest (500 trees, threshold calibrated at the 95th percentile of the training cohort), and exact linear Log-Odds contributions ($\beta_i \times Z_{x_i}$) for transparent patient-level explanations.

---

*Developed for clinical research and cytometric diagnostic optimization. Distributed under academic attribution guidelines.*
