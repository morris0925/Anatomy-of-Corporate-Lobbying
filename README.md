# Anatomy-of-Corporate-Lobbying

# FASB Comment Letter Textual Analysis & Regression Research (RQ2_company)

This project focuses on analyzing the paragraph-level content of FASB (Financial Accounting Standards Board) comment letters. By integrating affiliation categories and accounting topics, it investigates the "Attention Score" of different stakeholders toward specific accounting issues.

## File Descriptions

* `RQ2_company.ipynb`: The main analysis script containing data cleaning, merging, categorical statistics, and regression modeling.
* `outputs/`: A directory storing detailed regression summaries (.txt) and coefficient analysis results (.csv).

## Key Features

### 1. Data Merging & Preprocessing (Merge 2.0)

The script processes and merges two core datasets:

* **Left Table (`df_paragraph`)**: Contains paragraph-level text, predicted topics (English/Chinese), and Attention Scores.
* **Right Table (`df_affiliation`)**: Contains comment letter IDs, titles, submitter names, affiliation categories, and verification tags.
* **Mechanism**: Performs a many-to-one merge using `Id` and `Letter` keys, with standardized string cleaning to ensure a high match rate.

### 2. Accounting Issue Attention Analysis

The merged data is analyzed across multiple dimensions:

* **Affiliation Category (`Affil_check`)**: Includes Trade Associations, Public Companies, Law/Consulting Firms, Individuals, Academic Institutions, etc.
* **Topic Classification**: Includes `predicted_topic_zh` (GPT-predicted topics), `Lv2_Subtopic` (Secondary accounting subtopics), and `Lv1_Topic` (Primary accounting categories).

### 3. Econometric Regression Analysis

Using the `statsmodels` library, the project runs OLS regressions to explore the impact of variables on the `attention_score`:

* **Model Setup**:
* **Independent Variables**: Accounting topic classifications (Lv1, Lv2, or GPT-predicted).
* **Control Variables**: Project fixed effects (`safe_project_name`) and affiliation fixed effects (`Affil_check`).
* **Standard Errors**: Clustered by `document_id` to account for intra-document correlation.


* **Preliminary Findings**:
* Significant positive coefficients observed in topics like "Liquidity," "Corporate Governance," and "Financial Position."
* High attention levels detected in specific subtopics such as "Related Party Disclosures" and "Income Taxes."



### 4. Interaction & Concentration Analysis

The script includes advanced analysis of "Affiliation Category × Predicted Topic" interactions to identify whether specific stakeholders show disproportionately high interest in certain accounting areas. It also calculates a **Topic Concentration Index** (using  and ) to visualize focus areas via heatmaps.

## Prerequisites

The following Python libraries are required:

* `pandas`: Data manipulation and analysis.
* `numpy`: Numerical computing.
* `statsmodels`: Econometric modeling and statistical testing.
* `seaborn` / `matplotlib`: Visualization (e.g., Topic Share and Concentration heatmaps).

## Execution Workflow

1. Ensure the raw CSV data files are placed in the correct directory.
2. Run the merging blocks to generate the `..._merged.csv` file.
3. Execute the regression models; results will be automatically saved to the `outputs/` folder and displayed as coefficient tables.
