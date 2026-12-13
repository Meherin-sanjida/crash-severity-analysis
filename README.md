# CMSE 802 Project: Crash Severity Analysis of Right-Turn Crashes at Roadway Intersections

The aim of this project is to develop a Python workflow to prepare and analyze right-turn crash data at roadway intersections. The workflow uses correlation screening and Principal Component Analysis (PCA) to reduce predictor redundancy and identify roadway geometric, traffic, and crash-related variables that contribute to variability in the dataset. It also automatically visualizes crash severity distributions for the highest-ranked variables to support subsequent crash severity modeling.

## Project Workflow

The current workflow focuses on data validation, dimensionality reduction, and descriptive crash severity analysis.

1. Set the analysis parameters and locate the crash dataset.
2. Run the automated validation tests and load the dataset.
3. Check the required variables, clean category labels, and remove incomplete observations and constant predictors for the dimensionality reduction analysis.
4. Screen independent variables using a correlation/association cutoff of 0.50 and visualize the association matrices before and after screening.
5. Examine crash severity distributions by right-turn lane type.
6. Encode and standardize the retained predictors and perform PCA to retain at least 80% of their variance.
7. Calculate variance-weighted PCA importance, rank the original independent variables, and select those accounting for at least 80% of the retained-component importance.
8. Automatically generate 100% stacked bar charts showing injury and no-injury crash distributions for the three highest-ranked variables.

The correlation and PCA thresholds can be adjusted in the first code cell of the notebook. The current workflow does not include a predictive crash severity model. 

## Repository Structure
- `data/` – CSV file of right-turn crashes
- `paper/` – project proposal, course paper, and course reflections
    - [JOSS-style paper](paper/paper.md) and [bibliography](paper/paper.bib)
    - [Original project proposal](paper/proposal.md)
    - [Course reflections](paper/Course_reflections.md)
- `crash_severity_analysis.ipynb` – final automated crash data analysis workflow
- `test_validation.py` – automated tests for data validation and processing
- `environment.yml` – software environment information
- `makefile` – commands for automated testing and validation

The notebook searches for `right_turn_crashes.csv` or `right_turn_crashes.xlsx` in the repository root or `data/` directory.

## **Installation and Setup**
The project environment is defined in environment.yml.

Create the Conda environment from the repository root:

```bash
conda env create -f environment.yml
```

Activate the environment:

```bash
conda activate cmse802
```

Then start JupyterLab:

```bash
jupyter lab
``` 

## **Testing and Validation**
Before running pytest, make sure the cmse802 environment is activated. Run this command from the repository root: 

conda activate cmse802

Run the tests using either command:

```bash
python -m pytest
```

or

```bash
make test
```

Expected result: 9 tests passed. 

## Run the Crash Severity Analysis Workflow

1. Place `right_turn_crashes.csv` or `right_turn_crashes.xlsx` in the repository root or `data/`, or set `input_file` in the first code cell to the dataset path.
2. Open `crash_severity_analysis.ipynb` in JupyterLab using the `cmse802` environment.
3. Review the analysis parameters. The default correlation cutoff is 0.50, and both the PCA explained variance threshold and the cumulative variable importance threshold are 0.80.
4. Run the notebook cells in order to perform automated validation, correlation screening, and PCA-based dimensionality reduction.
5. Review the association heatmaps, variance-weighted variable importance plot, and 100% stacked bar charts for the three highest-ranked variables.

The notebook uses bias-corrected Cramér's V for categorical variable pairs, the correlation ratio for categorical and continuous variable pairs, and absolute Pearson correlation for continuous variable pairs. Variables with associations above the specified cutoff are screened out according to the retention rules. `RightTurnType` is given priority by default.

The resulting importance table ranks original independent variables by aggregating the variance-weighted contributions of their encoded features across the retained principal components.

### Assumptions and Limitations

- The 0.50 association cutoff is a screening criterion and does not eliminate all multivariate redundancy. Variable retention depends on the specified priority and screening order.
- The 80% PCA threshold applies to the standardized, encoded predictors after correlation screening. The separate 80% variable importance threshold does not establish that the selected original variables alone explain 80% of total predictor variance.
- PCA does not use crash severity outcomes. Its importance scores describe predictor variability rather than the influence of individual variables on injury risk.
- Dummy encoding, standardization, and exclusion of incomplete observations may affect the results.

## Current Status

The project provides an automated notebook workflow for data validation, exploratory analysis, correlation screening, and PCA-based variable importance analysis. The notebook automatically identifies the three highest-ranked original variables and generates 100% stacked bar charts of crash severity for them.

The initial prototype and testing notebooks established the descriptive analysis and validation procedures. The final notebook extends these procedures to dimensionality reduction and automated visualization. The repository includes nine expected validation tests for required columns, valid observations, category cleaning, severity frequencies, cross-tabulations, and datasets with no valid observations. The final notebook also performs internal validation checks.

## Next Steps

Future work will develop statistical and machine learning models to investigate the association between roadway geometric, traffic, and crash characteristics and right-turn crash severity. Models developed with and without dimensionality reduction will be compared to evaluate the usefulness of the selected predictors.

Sensitivity analysis will examine how alternative correlation and PCA thresholds affect variable selection. The workflow can also be evaluated using crash datasets from other geographical regions and extended into a standalone scientific software package.

## Related Work

Principal Component Analysis (PCA) is a widely used approach to dimensionality reduction. The [scikit-learn PCA documentation](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html) describes the implementation used in this project.

The goal of this project is to apply correlation screening and PCA in a reproducible workflow tailored to right-turn crash data, rather than to develop a new dimensionality reduction algorithm. The selected variables and descriptive results provide a basis for future crash severity modeling.
