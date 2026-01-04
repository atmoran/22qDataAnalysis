# 22qDataAnalysis

## Description

Data analysis pipeline for a 22q11.2 deletion syndrome cohort, integrating clinical,
demographic, and longitudinal data to characterize developmental, medical, and
psychiatric outcomes. The project focuses on data cleaning, cohort harmonization,
statistical analysis, and reproducible workflows to support translational research.

## Languages and Utilities Used

- **R**: Data cleaning, transformation, statistical analysis, and visualization
  - tidyverse: data wrangling and manipulation
  - ggplot2: exploratory and publication-quality visualizations
- **R Markdown**: reproducible reporting and documentation
- **XQuartz**: compatibility support for graphical applications
- **Git/GitHub**: version control and collaboration

## Environments Used

- **RStudio**
- **macOS / Linux**


## Program Walk-through

- **Data ingestion**
  - Import clinical, demographic, and longitudinal datasets from multiple sources
  - Validate file formats and variable types

- **Data cleaning and preprocessing**
  - Standardize variable names and coding schemes
  - Handle missing, duplicate, and out-of-range values
  - Derive clinically meaningful variables

- **Cohort harmonization**
  - Align measures across visits and protocols
  - Merge datasets using unique subject identifiers
  - Create analysis-ready longitudinal tables

- **Exploratory data analysis**
  - Summarize cohort characteristics and distributions
  - Visualize developmental trajectories and clinical outcomes
  - Identify potential outliers and data quality issues

- **Statistical analysis**
  - Perform cross-sectional and longitudinal analyses
  - Evaluate associations between clinical, demographic, and psychiatric variables
  - Support hypothesis-driven and exploratory modeling

- **Reporting and reproducibility**
  - Generate reproducible reports using R Markdown
  - Track changes and analyses via Git/GitHub
  - Structure code for transparency and reuse
