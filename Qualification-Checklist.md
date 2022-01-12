# Intro 

All code in {gsm} is written with an expectation that it will be used in qualified systems.

# Assessment Qualification Checklist

## File Structure

- [ ] Mapping function taking raw form data as input is provided in {assessment}_Map_Raw.R 
- [ ] The assessment uses the standard GSM workflow. Any deviations are explained in the _Assess.R documentation. 
    - [ ] {assessment}_Transform.R
    - [ ] {assessment}_Analyze.R
    - [ ] {assessment}_Threshold.R
    - [ ] {assessment}_Flag.R
    - [ ] {assessment}_Summarize.R
    - [ ] {assessment}_Assess.R

## Documentation 

- [ ] User Requirements + Qualification tests - Captured using {valtools} framework. 
- [ ] User Guide Components - autogenerate a user-guide? Or standard R docs ok?  
    - [ ] Utility Documentation - {assessment}_Assess should have a thorough description of the assessment including:
        - [ ] Assessment Name
        - [ ] Assessment Purpose
        - [ ] Statistical Assumptions 
        - [ ] Input Data requirements
        - [ ] Mapping Data requirements - Separate Data requirements should be included in any _map functions
    - [ ] Parameters - All functions should have detailed documentation of all parameters using standard Roxygen processes. Each parameter should include: parameter name, brief description, usage details, the default value (if any), is it required, list of valid options (if applicable)
    - [ ] Dependencies - All dependencies should be listed in function headers using @import or @importFrom, and function calls should generally include the package name (e.g. `purrr::map()`). 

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
