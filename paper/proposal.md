# Right-Turning Crash Severity Analysis

By Sanjida Meherin


## Summary

Right-turn crashes at intersections can involve different roadway configurations, traffic conditions, and road users. Analyzing these crashes requires preparing a dataset that contains a large number of roadway, traffic, and crash-related variables. Some of these variables may contain overlapping information.

This project will develop a reproducible Python workflow for preparing and analyzing right-turn crash data. The workflow will use automated data validation, correlation analysis, and principal component analysis (PCA) to reduce the dimensionality of the dataset. The original independent variables will be ranked using variance-weighted PCA importance, and the crash severity distributions for the highest-ranked variables will be visualized.

Developing statistical or machine learning models for crash severity prediction and evaluating their performance on unseen data are planned as future work.


## Overview

Right-turn crash data contain information about roadway geometry, traffic conditions, crash characteristics, and the severity of injuries. Preparing these variables for analysis is important for studying how crash severity varies across different right-turn lane configurations and other characteristics. The main question is how correlation screening and PCA can be combined in an automated workflow to reduce predictor redundancy, identify variables that account for variation in the dataset, and visualize crash severity patterns.


## Software or Project Description

The project will use a Jupyter notebook to load, validate, and clean right-turn crash data from a CSV or Excel file. The notebook will check that the required variables are available, remove incomplete predictor observations and constant variables, and identify pairs of independent variables with an association strength greater than 0.50.

The retained variables will be encoded and standardized before PCA is performed. The notebook will retain the minimum number of principal components explaining at least 80% of the encoded predictor variance. It will then rank the original independent variables based on their variance-weighted contributions to the retained components. The three highest-ranked variables will be automatically selected to generate 100% stacked bar charts showing the distribution of injury and no-injury crashes.


## Project Goals and Timeline

The goal is to develop a reproducible workflow for preparing, reducing, and visualizing right-turn crash data.

September

- Define the research problem and identify the crash data and independent variables.
- Set up the GitHub repository and Python environment.

October

- Develop the data cleaning and descriptive analysis workflow.
- Develop automated tests and data validation checks.

November

- Refine the workflow for correlation analysis and dimensionality reduction.
- Improve the reproducibility of the notebook and explore variable importance methods.

December

- Finalize the PCA-based variable ranking and automated visualizations.
- Complete the project documentation, final report, and presentation.


## Methods and Workflow

The project will use a right-turn crash dataset containing 1,918 crash observations and 25 independent variables. Crash severity will be represented by injury and no-injury categories. The analysis will use bias-corrected Cramér's V, correlation ratio, and absolute Pearson correlation depending on the types of variables being compared.

The basic workflow will be:

(1) Crash data validation and cleaning, (2) correlation screening, (3) encoding and standardization, (4) PCA analysis, (5) variance-weighted variable importance, (6) crash severity visualization.

I will use Python to check that the retained variables satisfy the association cutoff, that the retained principal components meet the explained variance threshold, and that the percentages in each stacked bar add up to 100%.

GitHub will be used for version control, and the notebook will include instructions for running the workflow and information on the required Python packages.


## Anticipated Challenges

A major challenge is that most of the independent variables in the crash dataset are categorical. Assigning arbitrary numerical values to nominal categories can produce misleading correlations. The workflow will therefore use association measures appropriate for the variable types and dummy encoding before PCA.

Another challenge is interpreting the importance of the original variables after dimensionality reduction. PCA measures variation among independent variables rather than their influence on crash severity. The project will distinguish between explained variance and the variance-weighted importance of original variables.


## Expected Outcomes

By the end of the semester, I expect to have a working notebook for validating crash data, screening redundant predictors, reducing dimensionality, and visualizing crash severity distributions.

I will consider the workflow successful if a user can run the notebook with the example dataset, automatically obtain a ranked list of independent variables, and generate the corresponding crash severity plots without manually specifying the highest-ranked variables.
