---
title: 'Right-Turning Crash Severity Analysis'
authors:
  - name: Sanjida Meherin
    affiliation: '1'
affiliations:
  - name: Michigan State University
    index: 1
---

# Summary

Right-turn crashes at intersections occur under different roadway configurations, traffic conditions, and interactions between road users. Crash datasets can contain many independent variables describing these conditions. Preparing these variables for subsequent analysis requires checking the quality of the data and identifying variables that contain redundant information.

This project provides a Python workflow for preparing and analyzing right-turn crash data. The workflow uses automated validation, correlation screening, and principal component analysis (PCA) to reduce the dimensionality of the independent variables. Variance-weighted PCA importance is used to rank the original variables, and 100% stacked bar charts are automatically generated for the three highest-ranked variables. The workflow allows users to adjust the association and variance thresholds and repeat the analysis without manually selecting variables for visualization. The selected variables can provide a starting point for future crash severity modeling.

# Statement of need

Right-turn lane configurations are an important consideration in intersection design. Research on rural and suburban highways has examined the safety implications of right-turn lanes and their potential to affect drivers' visibility at intersections (National Academies of Sciences, Engineering, and Medicine, 2023). Studying crash severity across different configurations also requires consideration of other roadway, traffic, and crash-related characteristics.

Crash datasets often contain categorical variables, continuous variables, missing observations, and predictors that describe related characteristics. For example, vehicle crash type and the number of vehicles involved may contain overlapping information. Screening these variables before modeling can help reduce redundancy and make the dataset easier to examine. However, manually cleaning the dataset, selecting variables, and generating figures each time the dataset changes can be time-consuming and difficult to reproduce.

This workflow is intended for transportation researchers looking to prepare and explore right-turn crash datasets. It provides a consistent procedure for checking the data, identifying strongly associated variables, reducing dimensionality, and visualizing crash severity patterns. The current workflow focuses on exploratory analysis rather than predicting crash severity or estimating the safety effects of roadway treatments.

# State of the field

PCA is a widely used dimensionality reduction method that creates uncorrelated components from the original variables and orders them according to the amount of variance they capture (Jolliffe and Cadima, 2016). The scikit-learn library provides tools for standardizing data and conducting PCA (Pedregosa et al., 2011). However, the resulting principal components do not directly provide a ranked list of original roadway or crash characteristics.

Association analysis can also help identify redundant variables before dimensionality reduction. Pearson correlation measures linear relationships between numerical variables, while Cramér's V is suitable for assessing associations between nominal variables. Bergsma (2013) proposed a correction for the finite-sample bias in Cramér's V. Because the crash dataset contains mostly categorical variables, the workflow uses different association measures depending on the types of predictors being compared.

Rather than introducing a new statistical method, this project combines existing methods in a notebook designed for right-turn crash data. The main focus is on automatically screening predictors, aggregating PCA contributions to the original variables, and generating descriptive crash severity plots that are useful for transportation researchers.

# Software design

The workflow uses a Jupyter notebook, `crash_severity_analysis.ipynb`, to guide users through data validation, correlation screening, PCA, and visualization. The user can specify an input file or allow the notebook to locate the expected CSV or Excel dataset. The analysis thresholds and the variables given priority during correlation screening are defined at the beginning of the notebook. Repository tests are executed before analysis when the external test file is available.

The notebook checks that the required independent variables and crash severity column exist and uses recoded columns when available. It harmonizes inconsistent category labels, removes incomplete predictor observations, and excludes variables with zero variance. Association strengths are calculated using bias-corrected Cramér's V for categorical pairs, correlation ratio for categorical and continuous pairs, and absolute Pearson correlation for continuous pairs. Pairs exceeding the 0.50 cutoff are flagged. Right-turn lane type is given priority, followed by variables with lower average association with the other predictors. The notebook checks that no retained pair exceeds the cutoff and displays association matrices before and after screening.

The categorical predictors are dummy-encoded with one reference category omitted per variable, and the encoded columns are standardized. PCA is then performed using scikit-learn, retaining the minimum number of components that explain at least 80% of the standardized, encoded predictor variance. Crash severity is excluded from these calculations.

To rank the original variables, the squared coefficients of each encoded feature are weighted by the eigenvalues of the retained components and summed across those components. Contributions from dummy-encoded features belonging to the same original variable are combined. The resulting scores are normalized to percentages, ranked, and used to select the smallest set of original variables accounting for at least 80% of retained-component importance. This second threshold is different from the explained variance threshold used in PCA. The notebook displays a horizontal importance bar chart and automatically generates 100% stacked bar charts of injury and no-injury crashes for the three highest-ranked variables.

# Research impact

The workflow was evaluated using 1,918 right-turn crash observations and 25 independent variables. Seven incomplete predictor observations were excluded from correlation analysis and PCA, and motorcycle involvement was removed because it had zero variance. Of the remaining 24 variables, three pairs exceeded the association cutoff. Removing the number of vehicles involved left 23 independent variables, and no retained pair exceeded the specified threshold.

Dummy encoding produced 31 features, which were reduced to 18 principal components explaining 80.26% of their variance. Sixteen original variables accounted for 81.40% of the variance-weighted importance of the retained components. Right-turn lane type, crash time, and number of lanes on the crash approach were the three highest-ranked variables. The notebook automatically generated crash severity plots for these variables. Internal validation checks passed when the notebook was run with the Excel dataset; the external repository tests were not run because the test file was unavailable in the verification environment.

The stacked bar charts allow researchers to compare injury and no-injury percentages within different categories. These are descriptive comparisons among recorded crashes and do not account for traffic exposure or other confounding factors. Likewise, PCA importance reflects predictor variation rather than an effect on injury risk. The importance ranking can also depend on encoding choices, the association screening order, and the selected thresholds.

The next step is to develop crash severity models using the original and reduced predictor sets and compare their performance. Sensitivity analysis could be used to evaluate different association and variance thresholds, and datasets from other regions could be used to examine the transferability of the workflow. The notebook could also be developed into a standalone scientific software package.


# AI usage disclosure

I used OpenAI ChatGPT to help revise the Python notebook and troubleshoot errors.

# Acknowledgements

I thank Dr. Dirk Colbry for the course lectures and for reviewing the code and suggesting improvements in the repository.


# References

Bergsma, W. (2013). A bias-correction for Cramér's V and Tschuprow's T. *Journal of the Korean Statistical Society, 42*(3), 323–328. <https://doi.org/10.1016/j.jkss.2012.10.002>

Jolliffe, I. T., & Cadima, J. (2016). Principal component analysis: A review and recent developments. *Philosophical Transactions of the Royal Society A: Mathematical, Physical and Engineering Sciences, 374*(2065), 20150202. <https://doi.org/10.1098/rsta.2015.0202>

National Academies of Sciences, Engineering, and Medicine. (2023). *Assessing the impacts of right-turn lanes on rural and suburban highways* (NCHRP Research Report 1062). The National Academies Press. <https://www.nationalacademies.org/publications/27329>

Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., & Duchesnay, É. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830. <https://www.jmlr.org/papers/v12/pedregosa11a.html>
