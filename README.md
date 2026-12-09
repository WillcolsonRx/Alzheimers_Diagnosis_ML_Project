<div align="center">

<img src="assets/hero.svg" alt="Alzheimer's Disease Diagnosis - Explainable Clinical ML" width="920"/>

<br/><br/>

[![Python](https://img.shields.io/badge/Python-3.12-38bdf8?style=for-the-badge&logo=python&logoColor=white)](Prediction___Alzheimer's_Disease.ipynb)
[![Models](https://img.shields.io/badge/Models-7%20Evaluated-a78bfa?style=for-the-badge&logo=scikitlearn&logoColor=white)](#model-benchmark)
[![Best ROC-AUC](https://img.shields.io/badge/XGBoost%20AUC-0.943-34d399?style=for-the-badge)](#model-benchmark)
[![Explainability](https://img.shields.io/badge/XAI-SHAP%20%2B%20Permutation-f59e0b?style=for-the-badge)](#explainability--clinical-predictors)

<h3>Clinical Alzheimer's disease classification across 2,149 patients.<br/>Benchmarking 7 supervised models with transparent SHAP &amp; Permutation attribution.</h3>

<p>
  <a href="#30-second-demo">Live Demo</a> &bull;
  <a href="#pipeline--methodology">Pipeline</a> &bull;
  <a href="#model-benchmark">Model Benchmark</a> &bull;
  <a href="#explainability--clinical-predictors">Clinical Predictors</a> &bull;
  <a href="#quick-start">Quick Start</a> &bull;
  <a href="#dataset--scope">Dataset &amp; Scope</a>
</p>

</div>

---

This project trains and compares seven supervised machine learning classifiers on [Project_AI_ML.csv](Project_AI_ML.csv) (`2,149` patients, `32` clinical features) inside [Prediction___Alzheimer's_Disease.ipynb](Prediction___Alzheimer's_Disease.ipynb) to distinguish Alzheimer's disease (`Diagnosis = 1`, `35.37%`) from non-AD cases (`Diagnosis = 0`, `64.63%`) while explaining both **global** and **patient-level** predictions.

<div align="center">
  <table>
    <tr>
      <td width="50%" valign="top">
        <h4>&#129504; 7-Model Supervised Benchmark</h4>
        Evaluates <code>XGBoost</code>, <code>Random Forest</code>, <code>Neural Network (MLP)</code>, <code>SVM (RBF)</code>, <code>Decision Tree</code>, <code>Logistic Regression</code>, and <code>Gaussian NB</code> on a unified 80/20 split (<code>1,719</code> train / <code>430</code> test).
      </td>
      <td width="50%" valign="top">
        <h4>&#127919; High Recall &amp; Discrimination</h4>
        <code>XGBoost</code> achieves <strong>0.943 ROC-AUC</strong>, <strong>94.9% accuracy</strong>, and <strong>91.4% recall</strong>, closely followed by <code>Random Forest</code> (<strong>0.940 ROC-AUC</strong>, <strong>94.9% accuracy</strong>).
      </td>
    </tr>
    <tr>
      <td width="50%" valign="top">
        <h4>&#128269; Dual Explainability (SHAP + Perm)</h4>
        Cross-checks <strong>SHAP</strong> (mean <code>|SHAP|</code> + directional risk) against model-agnostic <strong>Permutation Importance</strong> so top clinical signals aren't artifacts of a single metric.
      </td>
      <td width="50%" valign="top">
        <h4>&#129658; Clinically Grounded Predictors</h4>
        Both attribution methods independently rank <code>FunctionalAssessment</code>, <code>ADL</code>, <code>MemoryComplaints</code>, <code>MMSE</code>, and <code>BehavioralProblems</code> as the dominant diagnostic signals.
      </td>
    </tr>
  </table>
</div>

---

## 30-Second Demo

Watch the held-out test leaderboard (`n = 430`) and the top clinical predictors ranked by mean `|SHAP|` and permutation drop:

<p align="center">
  <img src="assets/demo.gif" alt="Animated benchmark of 7 ML models and top SHAP clinical predictors for Alzheimer's diagnosis" width="880"/>
</p>

---

## Pipeline &amp; Methodology

Clinical risk models need both strong discrimination and transparent justification. Every classifier consumes the exact same preprocessed cohort (`PatientID` dropped, `32` clinical features standardized via `StandardScaler` where appropriate) before explainability attribution isolates why predictions happen:

<p align="center">
  <img src="assets/architecture.svg" alt="Animated clinical ML preprocessing, 7-model training, and SHAP + Permutation explainability pipeline" width="900"/>
</p>

---

## Model Benchmark

Observed held-out test set metrics (`n = 430`, sorted by `ROC-AUC` from cell 16 of [Prediction___Alzheimer's_Disease.ipynb](Prediction___Alzheimer's_Disease.ipynb)):

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| --- | :---: | :---: | :---: | :---: | :---: |
| **XGBoost** | **0.949** | 0.939 | **0.914** | **0.927** | **0.943** |
| **Random Forest** | **0.949** | **0.945** | 0.908 | 0.926 | 0.940 |
| **Neural Network (MLP)** | 0.849 | 0.800 | 0.763 | 0.781 | 0.899 |
| **SVM (RBF)** | 0.835 | 0.791 | 0.724 | 0.756 | 0.896 |
| **Decision Tree** | 0.900 | 0.847 | 0.875 | 0.861 | 0.894 |
| **Logistic Regression** | 0.816 | 0.742 | 0.737 | 0.739 | 0.885 |
| **Gaussian Naive Bayes** | 0.772 | 0.671 | 0.697 | 0.684 | 0.850 |

---

## Explainability &amp; Clinical Predictors

Combined **SHAP** and **Permutation Importance** rankings consistently separate core cognitive/functional assessments from weaker metabolic and demographic variables:

| Rank | Feature | Mean \|SHAP\| | Permutation Importance | Clinical Domain |
| :---: | --- | :---: | :---: | --- |
| **1** | `FunctionalAssessment` | **1.690** | **0.173** | Cognitive &amp; functional capacity |
| **2** | `ADL` | **1.587** | **0.148** | Activities of Daily Living |
| **3** | `MemoryComplaints` | **1.191** | 0.092 | Subjective memory symptom |
| **4** | `MMSE` | **1.039** | **0.137** | Mini-Mental State Examination |
| **5** | `BehavioralProblems` | **0.981** | 0.080 | Behavioral symptom |
| **6** | `CholesterolHDL` | 0.185 | 0.002 | Lipid profile (secondary) |
| **7** | `CholesterolLDL` | 0.184 | -0.003 | Lipid profile (secondary) |
| **8** | `CholesterolTotal` | 0.183 | -0.001 | Lipid profile (secondary) |

<details>
<summary><b>All 32 clinical feature groups in <code>Project_AI_ML.csv</code></b></summary>

- **Cognitive &amp; Functional Scores:** `MMSE`, `FunctionalAssessment`, `ADL`
- **Symptoms &amp; Behavioral:** `MemoryComplaints`, `BehavioralProblems`, `Confusion`, `Disorientation`, `PersonalityChanges`, `DifficultyCompletingTasks`, `Forgetfulness`
- **Demographics &amp; Lifestyle:** `Age`, `Gender`, `Ethnicity`, `EducationLevel`, `BMI`, `Smoking`, `AlcoholConsumption`, `PhysicalActivity`, `DietQuality`, `SleepQuality`
- **Medical History &amp; Vitals/Labs:** `FamilyHistoryAlzheimers`, `CardiovascularDisease`, `Diabetes`, `Depression`, `HeadInjury`, `Hypertension`, `SystolicBP`, `DiastolicBP`, `CholesterolTotal`, `CholesterolLDL`, `CholesterolHDL`, `CholesterolTriglycerides`

</details>

---

## Quick Start

```bash
git clone https://github.com/WillcolsonRx/Alzheimers_Diagnosis_ML_Project.git
cd Alzheimers_Diagnosis_ML_Project

pip install pandas numpy scikit-learn xgboost tensorflow shap matplotlib seaborn jupyter
jupyter notebook Prediction___Alzheimer's_Disease.ipynb
```

Or run directly in **Google Colab** by uploading `Prediction___Alzheimer's_Disease.ipynb` alongside `Project_AI_ML.csv`.

---

## Dataset &amp; Scope

- **Cohort size:** `2,149` rows &times; `34` columns (`PatientID`, `32` clinical features, `Diagnosis` binary target: `1,389` negative / `760` positive), with zero missing values across all columns.
- **Repository contents:** [Prediction___Alzheimer's_Disease.ipynb](Prediction___Alzheimer's_Disease.ipynb) (19 notebook cells with saved training &amp; SHAP outputs) and [Project_AI_ML.csv](Project_AI_ML.csv).
- **Research disclaimer:** Models were evaluated on a single static tabular split (`430` test rows) for educational and exploratory ML research &mdash; not validated for clinical deployment or medical diagnosis.
