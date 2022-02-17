# Intro 

This QC checklist is used as part of the development and release workflows described [here](https://github.com/Gilead-BioStats/gsm/wiki). When applied to an Assessment, confirm that each function meets the requirements described. 

# Qualification Checklist

- [ ] Documentation
    - [ ] Function name captured in [Roxygen title](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html#the-description-block)(e.g. "Adverse Event Assessment")
    - [ ] Assessment Purpose captured in [Roxygen description](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html#the-description-block) (e.g. "Evaluates site-level level Adverse Event Rates and flags rates that are abnormally high or low."
    - [ ] Input Data Requirements are described in the the [Roxygen details](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html#the-description-block) under a Data section (`#' @details # Data Requirements`).
    - [ ] Parameters have detailed documentation using `@param`. Each parameter should include: parameter name, brief description, usage details, the default value (if any), is it required, list of valid options (if applicable)
    - [ ] All external dependencies are captured. Use `@importFrom` when importing 3 or fewer functions, and use `@import` otherwise. 
    - [ ] Output Data Standards are described under `@returns`
    - [ ] At least 1 example is provided under `@examples`
- [ ] Error Checking
    - [ ]  Basic checks for all all parameters should be included using `stopifnot()` or similar logic. (e.g. `stopifnot("dfInput is not a dataframe"=is.data.frame(dfInput))`)
    - [ ] Tests confirm that `stopifnot()` parameter checks are working as expected. 
    - [ ] Tests confirm that the input data has required columns (if any)
    - [ ] Tests confirm that the output data has the expected columns
    - [ ] Tests confirm intended functionality for each parameter
    - [ ] Tests confirm that missing data in required columns is handled appropriately and errors/warnings are produced if needed. 
- [ ] Basic QC
    - [ ] Code is well commented and easy to read
    - [ ] No file paths or other company-specific data is present
    - [ ] Function calls from non-tidyverse dependencies are called via `::`
    - [ ] devtools::check() passes with no errors/warnings/notes
    - [ ] package docs up to date. devtools::document() doesn't change any files
    - [ ] Uses tidyverse best practices for standard data manipulation (start discussion thread if unclear)
    - [ ] All new dependencies add significant value (start discussion thread)
    - [ ] All GitHub Actions run with no errors

## Additional Checklist items for specific files

## Assess()

The Assess function wraps all components of an assessment in to a single function. QC is done via Qualification Testing, Standardized Documentation and Code Review. 

- [ ] User Requirements + Qualification tests are captured using {valtools} framework and all checks are passing. 
- [ ] Documentation - {assessment}_Assess should include a thorough description of the assessment using Roxygen, including:
    - [ ] Statistical Assumptions - List the statistical methods used and refer to detailed description in Analyze function in a the [Roxygen details](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html#the-description-block) under a Statistics section (`#' @details # Statistical Assumptions`).

## Data Manipulation - Transform() and Map()

Functions that manipulate clinical data such as Map() and Transform() undergo QC using Unit Tests, Standardized Documentation and Code Review.
- [ ] Coding Guidelines
    - util-functions are being used if appropriate (e.g. for exposure/time on study calculations)
- [ ] Unit tests
    - Confirm that Map() functions produce output with SubjectID and SiteID columns. When appropriate columns named Count, Exposure and Rate should be included. 
    - Confirm that Transform() functions produce output with SiteID and N columns. When appropriate columns named TotalCount, TotalExposure and Rate should be included. 


## Analyze()

Analyze() functions perform statistical analysis to create a site-level statistical results. Analyze functions can be shared across assessments or customized for use in a single assessment. 

- [ ] Documentation
    - [ ] Statistical Assumptions - Describe the statistical method used and list the  assumptions in a the [Roxygen details](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html#the-description-block) under a Statistics section (`#' @details # Statistical Assumptions`).
- [ ] Unit Tests
    - Confirm that output has SiteID, N and PValue columns

## Flag()

Flag() adds flags to the analyzed data to indicate possible statistical outliers. The generic Flag() function should be used when possible. The generic Flag() function has unit tests included. Justification and custom Unit tests should be included for non-standard implementations. 

- [ ] Standard Flag() function is used or well-documented custom function with unit tests is provided
- [ ] Unit Tests
    - Confirm that output has SiteID, N, PValue, ThresholdLow, ThresholdHigh, ThresholdCol and Flag columns

## Summarize()

Summarize Selects key columns from flagged data to create a data set with standard columns that can be stacked with other assessments.  The generic Summarize() function should be used when possible. 

- [ ] Standard Summarize() function is used or Well-documented custom function with unit tests is provided
- [ ] Unit Tests
    - Confirm that output has SiteID, N, PValue, Flag, Assessment, Label columns

# Package Documentation 

- [ ] Package Checks pass - Generate devtools::check() report. Github Action passes. 
- [ ] Unit Test results - Generate testthat() report. Github action passes.
- [ ] Qualification (UAT) report -  Generate valtools() report with User Requirements and results. Github Action passes. 
- [ ] User Guide - Generate user guide by scraping Roxygen headers.
- [ ] Change log - Generate pdf summary of PRs using Github API
# Package Documentation 

- [ ] Package Checks pass - Generate devtools::check() report. Github Action passes. 
- [ ] Unit Test results - Generate testthat() report. Github action passes.
- [ ] Qualification (UAT) report -  Generate valtools() report with User Requirements and results. Github Action passes. 
- [ ] User Guide - Generate user guide by scraping Roxygen headers.
- [ ] Change log - Generate pdf summary of PRs using Github API
   

   


