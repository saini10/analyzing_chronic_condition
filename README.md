#  Analyzing Chronic Health Conditions

This project analyzes **chronic health conditions** (high blood pressure, diabetes, heart disease, etc.) using the **Canadian Community Health Survey (CCHS 2019–2020)** dataset.  
The goal is to identify patterns in chronic diseases, understand the gap between *perceived* vs *actual* health, and evaluate predictive models for risk assessment.  

---

## 🚀 Key Highlights
- 📊 **Statistical Analysis** – Chi-square tests for associations between chronic conditions and lifestyle factors.  
- 🤖 **Machine Learning Models** – Logistic Regression, Decision Trees, and Generalized Additive Models (GAMs).  
- 📉 **Model Evaluation** – ROC curves, confusion matrices, and AUC comparisons.  
- 📑 **Reproducible Pipeline** – End-to-end analysis with R scripts + pipeline.  
- 📂 **Well-structured repo** – Data, plots, stats, reports, and vignettes separated for clarity.  

---

## 🛠️ Tech Stack
- **Language:** R  
- **Libraries:** `ggplot2`, `mgcv`, `caret`, `rpart`  
- **Methods:** Logistic Regression, Decision Trees, GAMs, Chi-square analysis  

---

## 📸 Sample Outputs
| ROC Curve | Perceived vs Actual Health |
|-----------|-----------------------------|
| ![ROC](images/roc_auc_all_models.png) | ![Health Perception](images/barplot_perceived_health_has_diabetes.png) |


---

## 📂 Project Structure

```
├── R/ 
├── data/ 
├── Statistics/ 
├── Plots/ 
├── model_results/ 
├── vignettes/ 
├── analysis_pipeline.R # Main pipeline script
└── Final_Report.pdf # Detailed analysis report
```

## Features

- Data decoding and cleaning for CCHS 2019–2020
- Categorical transformation and descriptive visualizations
- Bivariate analysis with chi-square tests
- Modeling pipelines:
  - Regularized Logistic Regression
  - Decision Trees
  - Generalized Additive Models (GAMs)
- Perceived health vs actual condition analysis
- Final ROC plots and confusion matrices

## How to Run

1. Install required packages (see `DESCRIPTION`).
2. Load the package: 
```
devtools::load_all()
```
3. Run the full pipeline:
```
source("analysis_pipeline.R")
```

## Final Report

[View the final PDF report](vignettes/final_report.pdf)

Render the report manually:
```
quarto::quarto_render("vignettes/final_report.qmd", output_format = "pdf")
```

## 📜 License

MIT License — free to use and adapt.