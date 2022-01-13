# Intro 

All code in {gsm} is written with an expectation that it will be used in qualified systems. This document summarizes our qualification framework, and describes 

# Qualification Checklist

## Assess()

- [ ] A {assessment}_Assess() function uses the Roxygen template provided below and runs the standard GSM workflow.
- [ ] User Requirements + Qualification tests are captured using {valtools} framework and all checks are passing. 
- [ ] Documentation - {assessment}_Assess should include a thorough description of the assessment including:
    - [ ] Assessment Name - Use Roxygen title
    - [ ] Assessment Purpose - Use Roxygen description
    - [ ] Statistical Assumptions - Refer to detailed description in Analyze function 
    - [ ] Input Data requirements - Use custom Roxygen header? 
    - [ ] Parameters - All functions should have detailed documentation of all parameters using standard Roxygen processes. Each parameter should include: parameter name, brief description, usage details, the default value (if any), is it required, list of valid options (if applicable)


## Map()

- [ ] map_raw function taking raw form data as input is provided as {assessment}_Map_Raw.R 
- [ ] Optional function taking adam data as input 

## Transform() 

## Analyze()

## Flag()

## Summarize()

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