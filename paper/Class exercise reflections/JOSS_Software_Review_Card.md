# JOSS Software Review Card

## Project Information

- Reviewer: Sanjida Meherin
- JOSS paper title: fars_cleaner: A Python package for downloading and pre-processing vehicle fatality data in the US
- Paper URL or DOI: https://doi.org/10.21105/joss.04678
- Repository URL: https://github.com/mzabrams/fars-cleaner
- Release, tag, or commit reviewed: Publication-associated archive, https://doi.org/10.5281/zenodo.7249980 (linked in the paper; exact software version not inspected).

## Paper Snapshot

The FARS database contains crash fatality records spanning many years, but changes in numerical variable codes and file contents make it difficult to compare data across years. The `fars_cleaner` package helps transportation safety researchers download and preprocess FARS records through a Python interface. Its main contribution is to automate data preparation, convert numerical codes into categorical text, and provide combined pandas DataFrames for subsequent analysis.

## First-Use Evidence

- README or documentation path followed: The Usage section of the JOSS paper, specifically the Downloading FARS data and Processing FARS data subsections (pp. 2–3).
- Command(s), steps, or materials used: I reviewed the documented examples for initializing the downloader, specifying a year range, and preprocessing the downloaded records. The following is the documented download example:

  ```python
  from fars_cleaner import FARSFetcher

  fetcher = FARSFetcher()
  fetcher.fetch_subset(1999, 2007)
  ```

  The paper also describes the `load_pipeline()` function for preprocessing the requested years and returning vehicle, accident, and person DataFrames.

- Expected result: The download example should retrieve and extract FARS files for 1999–2007 (inclusive) into the default cache. The preprocessing workflow should return three prepared pandas DataFrames.
- Observed result: The paper provides code examples and describes the expected outputs. Actual software execution and downloaded files were not verified as part of this paper-based review.
- Outcome:
  - [ ] Completed as documented
  - [ ] Completed with minor inference

A documented installation procedure and a short example in the paper would help a first-time user verify that the software is working correctly. No runtime failure was observed because the commands were not executed.

## SPRRL Observations

The ratings below reflect evidence available in the paper rather than a full inspection of the repository or execution of its tests.

| Category | Strong | Partial | Gap observed | Evidence |
| --- | --- | --- | --- | --- |
| Safe | [ ] | [x] | [ ] | The download location can be configured, and temporary ZIP files are removed after extraction. The paper does not describe safeguards against overwriting files or handling untrusted archives (p. 2). |
| Portable | [ ] | [x] | [ ] | The downloader uses an operating-system cache by default and supports user-defined paths. Supported operating systems and dependency versions are not specified in the paper (p. 2). |
| Reproducible | [ ] | [x] | [ ] | Users can specify exact years and repeat the preprocessing workflow. The paper also links an archived software release, but does not provide a pinned environment or demonstrate identical results across runs (pp. 1–3). |
| Robust | [ ] | [x] | [ ] | The package addresses changes in variable coding across years and supports single-year and multi-year retrieval. Handling of missing files, failed downloads, and invalid inputs is not demonstrated in the paper (pp. 1–2). |
| Literate | [x] | [ ] | [ ] | The paper explains the purpose of the software, the available download methods, path configuration, and the preprocessing workflow through readable code examples (pp. 1–3). |

## Review Reflection

### Two practices worth learning from

1. Automating repetitive data preparation through reusable functions. Separating the downloading and preprocessing operations reduces manual effort and makes it easier to analyze crash records from different years.
2. Providing flexible input parameters and clear usage examples. Allowing users to specify a year range and storage directory makes the software adaptable to different research needs without requiring changes to its internal code.

### One improvement opportunity

The Usage section explains the main functions but does not show a complete first-use example with installation instructions and actual output. A new user may therefore have difficulty determining whether the software has been installed correctly and whether the returned data are complete. Including a small, single-year example with dependency installation instructions, expected DataFrame dimensions or column names, and a basic validation check would make the workflow easier to reproduce. This is an observation about the paper; the repository documentation may already address some of these points.

## Apply This to Your Project

- Practice: Develop a reusable and documented workflow that automates crash data preparation and allows users to modify analytical parameters without rewriting the code.
- Concrete next action: In my right-turn crash severity analysis project, document how users can specify the input dataset, the correlation cutoff of 0.50, and the PCA explained variance threshold of 0.80. Provide a complete notebook example that performs data validation, correlation screening, PCA-based variable importance analysis, and automated visualization of crash severity distributions. Include expected validation results and output files in the README so users can check their own runs.
- SPRRL dimension(s) strengthened: Reproducible.

## Day 23 Presentation Prompt

1. **Project and problem:** I reviewed `fars_cleaner`, a Python package that simplifies downloading and preprocessing US fatal crash data. It addresses the difficulty of comparing FARS records across years because variable codes and data structures change over time.
2. **Observed strength:** The software automates repetitive preprocessing and converts numerical codes into readable categories. Its functions allow researchers to specify the years of interest and obtain prepared pandas DataFrames without manually decoding each year's records.
3. **Improvement opportunity:** The paper could include a complete installation and single-year demonstration with expected outputs. This would help a new user verify that the workflow produces the intended results.
4. **Practice to transfer:** I will apply the same principle of reusable functions and configurable parameters to my right-turn crash severity analysis project. My workflow will automate data validation, correlation analysis, PCA-based dimensionality reduction, and visualization while providing clear instructions for reproducing the results.

