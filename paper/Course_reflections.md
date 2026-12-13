# Project evolution and lessons learned

The goal of my project was to analyze right-turn crash severity and identifying relevant roadway, traffic, and crash-related variables. My ultimate goal is to use CatBoost and SHAP for feature selection and develop a crash severity prediction model. However, for this project, I focused on an earlier step in the analysis: developing an automated workflow for preparing the data, screening correlated variables, reducing dimensionality, and visualizing crash severity distributions. This helped me separate the exploration of predictor variability from the prediction of crash severity.

## Modeling Intro

The Modeling Intro topic helped me understand how a notebook can be organized into a reproducible workflow rather than a collection of separate calculations. In my crash severity analysis project, I organized the notebook into sections with explanations before the code cells and defined the analysis parameters at the beginning. I included automatic dataset detection and data validation checks so the workflow could be repeated without manually changing the subsequent code. In future work, I would like to move the preprocessing and analysis functions into separate Python modules so they can be imported and tested independently.

## Analytical Modeling

The Analytical Modeling topic is related to how I selected variables for crash severity analysis. In my project, I used association analysis to screen redundant variables before Principal Component Analysis (PCA). I also learned to distinguish an independent variable's contribution to dataset variability from its association with the dependent variable. I can apply these ideas in future work by comparing crash severity models developed using the full and reduced predictor sets rather than assuming that dimensionality reduction improves model performance.

## Physical Modeling

Physical modeling approach can be used as an alternate way to study the roadway conditions represented in my crash dataset. Characteristics such as the number of lanes, right-turn lane configurations, and traffic volume describe aspects of the physical transportation system. Although my current project does not include a physical simulation, these characteristics could be used in future traffic simulation studies to investigate interactions between right-turning vehicles and other road users. Combining simulation results with observed crash data could help me better understand the mechanisms associated with different roadway configurations.

## Data-Driven Modeling

The Data-Driven Modeling topic was directly relevant to my project. The course material on PCA helped me understand how a dataset with many features can be represented using fewer principal components. I applied this method after screening correlated independent variables and standardizing the encoded predictors. The final notebook retained 18 principal components that explained 80.26% of the predictor variance. I also calculated variance-weighted importance to rank the original variables and automatically generate crash severity plots for the three highest-ranked variables. This exercise helped me understand why an unsupervised variable ranking should not be interpreted as a measure of predictive importance for crash severity.

I plan to continue developing this workflow by incorporating crash severity models and comparing their predictive performance with and without dimensionality reduction. I also want to evaluate how changing the association and explained variance thresholds affects the selected variables and examine whether the workflow can be used with crash datasets from other geographical regions. My longer-term goal is to develop a reusable scientific software package that supports my transportation safety research.

# AI usage disclosure

I used ChatGPT to help with Python code when I was stuck and to troubleshoot errors. I also used Grammarly to rephrase the writing in this document. 

# Acknowledgements

I thank Dr. Dirk Colbry for helping me improve the code and repository and for guiding me throughout the semester.