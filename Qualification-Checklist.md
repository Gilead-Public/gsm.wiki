# Intro 

All code in {gsm} is written with an expectation that it will be used in qualified systems. This document summarizes our qualification framework and workflow

# Qualification Checklist

## Assess()

The Assess function wraps all components of an assessment in to a single function. QC is done via Qualification Testing, Standardized Documentation and Code Review. 

- [ ] User Requirements + Qualification tests are captured using {valtools} framework and all checks are passing. 
- [ ] Documentation - {assessment}_Assess should include a thorough description of the assessment using Roxygen, including:
    - [ ] Assessment Name - [Roxygen title](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html#the-description-block)
    - [ ] Assessment Purpose - [Roxygen description](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html#the-description-block)
    - [ ] Statistical Assumptions - List the statistical methods used and refer to detailed description in Analyze function in a the [Roxygen details](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html#the-description-block) under a Statistics section (`#' @details # Statistical Assumptions`).
    - [ ] Data Requirements - Briefly describe the data requirements and refer to details in related `map()` and `transform()` functions in the the [Roxygen details](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html#the-description-block) under a Data section (`#' @details # Statistical Requirements`).
    - [ ] Parameters - All functions should have detailed documentation of all parameters using standard Roxygen processes. Each parameter should include: parameter name, brief description, usage details, the default value (if any), is it required, list of valid options (if applicable)

## Data Manipulation - Transform() and Map()

Functions that manipulate clinical data such as Map() and Transform() undergo QC using Unit Tests, Standardized Documentation and Code Review.

- [ ] Documentation
    - [ ] Assessment Name - [Roxygen title](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html#the-description-block)
    - [ ] Assessment Purpose - [Roxygen description](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html#the-description-block)
    - [ ] Data Requirements - Provide a full data spec in the the [Roxygen details](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html#the-description-block) under a Data section (`#' @details # Statistical Requirements`).
    - [ ] Parameters - All functions should have detailed documentation of all parameters using standard Roxygen processes. Each parameter should include: parameter name, brief description, usage details, the default value (if any), is it required, list of valid options (if applicable)
- [ ] Unit tests
    - Confirm that informative errors are thrown when data standard is not met. 
    - Confirm that output specifications are met using standard test data. 
    - Confirm that tests confirm that missing data is handled appropriately

## Analyze()

Analyze() functions perform statistical analysis to create a site-level statistical results. Analyze functions can be shared across assessments or customized for use in a single assessment. 

- [ ] Documentation
    - [ ] Assessment Name - [Roxygen title](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html#the-description-block)
    - [ ] Assessment Purpose - [Roxygen description](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html#the-description-block)
    - [ ] Statistical Assumptions - Describe the statistical method used and list the  assumptions in a the [Roxygen details](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html#the-description-block) under a Statistics section (`#' @details # Statistical Assumptions`).
    - [ ] Data Requirements - Provide a full data spec in the the [Roxygen details](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html#the-description-block) under a Data section (`#' @details # Statistical Requirements`).
    - [ ] Parameters - All functions should have detailed documentation of all parameters using standard Roxygen processes. Each parameter should include: parameter name, brief description, usage details, the default value (if any), is it required, list of valid options (if applicable)
- [ ] Unit tests written
- [ ] PR written by statistician 
- [ ] PR reviewed by statisticians

## Flag()

Flag() adds flags to the analyzed data to indicate possible statistical outliers. The generic Flag() function should be used when possible. The generic Flag() function has unit tests included. Justification and custom Unit tests should be included for non-standard implementations. 

- [ ] Standard Flag() function is used or Well-documented custom function with unit tests is provided


## Summarize()

Summarize Selects key columns from flagged data to create a data set with standard columns that can be stacked with other assessments.  The generic Summarize() function should be used when possible. 

- [ ] Standard Summarize() function is used or Well-documented custom function with unit tests is provided

## Package Documentation 

- [ ] Package Checks pass - Generate devtools::check() report. Github Action passes. 
- [ ] Unit Test results - Generate testthat() report. Github action passes.
- [ ] Qualification (UAT) report -  Generate valtools() report with User Requirements and results. Github Action passes. 
- [ ] User Guide - Generate user guide by scraping Roxygen headers.
- [ ] Change log - Generate pdf summary of PRs using Github API
   


# Quality Control Checks

- [ ] devtools::check() passes with no errors/warnings/notes
- [ ] package docs up to date. devtools::document() doesn't change any files
- [ ] Using tidyverse best practices for data manipulation
- [ ] All new dependencies add significant value (start discussion thread)
- [ ] Standard test suite(e.g. enforcing naming conventions) passes for assessment.
- [ ] All functions have assessment-specific unit tests that are passing. 

# Process

- [ ] PR with code review ready to merge to dev
- [ ] This QC checklist copied to PR comment. Comments documenting all unchecked boxes included
- [ ] All relevant issues linked to PR. 
- [ ] Dependencies - All dependencies should be listed in function headers using @import or @importFrom, and function calls should generally include the package name (e.g. `purrr::map()`). 