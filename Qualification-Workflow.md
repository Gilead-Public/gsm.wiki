# Overview
Qualification for this repository is done to ensure that the package is functioning as intended.  While unit tests should also be written to test the code, qualification testing is used to test that the expected behaviors are happening correctly.  Qualification is done using a set of machine-readable documents and associated functions to create a strong documentation structure as well as a cohesive qualification report.  This qualification process will be modified to add new assessments and should be updated whenever there are updates that affect the workflows tested by qualification tests.  Qualification tests are designed to provide developers with a repeatable process that is easy to update and document.

# Process
Below is an overview of the qualification process.  While not all steps in the process will be used every time they are laid out so both new and existing qualification testers have a point of reference.

## Setup
Anyone doing qualification testing must be added to the qualification YAML file.  A new user can be added the the YAML file by using `valtools::vt_add_users_to_config()` and filling out the prompts.  This should be done for every developer that will be creating qualification tests.

### Qualifying a New Assessment

Qualification of any piece of code should begin by outlining the use cases for the code.  This should include the different ways the assessment would be run while in use.

## Specifications
Specifications are the expected behaviors that are being tested.  These should be broad pieces of the assessment and will likely cover larger pieces of the qualification documentation whereas test cases will cover the specific pieces being tested.  Specification should be created with the aforementioned use cases in mind.

### Specification Document Creation
One specification document will be created per assessment.  This should be named with the assessment that is being qualified.  For example the qualification specification for the AE Assessment would be called "spec_AE_Assess.yaml".  For `{gsm}` this will live in the inst/qualification folder of the repository.

### Specification Risk Assessment
One of the main parts of each assessment is the risk assessment.  This is done in the header section when outlining the requirements. A risk assessment has 2 parts to it, the risk severity and the impact severity.  The risk severity of the specification can be low, medium, or high and corresponds to the risk level that this specification would fail.  The impact severity can be can be low, medium, or high and corresponds to the impact that the specification failing would have.

### Example
```
- ID: S1_1
  Description: Given correct input data an Adverse Event assessment can be done using the Poisson method
  Risk: High
  Impact: High
  Tests:
    - T1_1
    - T1_2
``` 

## Test Cases
Test cases take specifications and turn them into the actual testable pieces that make up the larger specification.  The test cases are built to confirm that the package meets the requirements laid out for it.  Test cases should be representative of how a user may utilize the program since that will be the most helpful to uncovering defects and supporting test automation.  Test cases are linked to the assessment as shown above.

### Test Case Document Creation
Each test case created will have it's own document which will hold the test and any code for that test.  Test code should be written in a clear and concise manner making it quick to execute and easy to review and interpret.  Test cases should also have an informative description to outline what is being tested.

An example test case is shown below.  For this test case the file would be called `test_qual_T1_1.R` and would correspond to T1_1 in the specifications:

```r
test_that("the object mtcars is a dataframe", {
   test_data <- mtcars
   expect_true(is.data.frame(test_data))
}
```

## Qualification Report

The Qualification Report is generated to document and display the code and the qualification that code has been through.  The report lives as a Qualification vignette in `{gsm}` and rendered during other workflows.  The Qualification Report is also attached to each release and included in the `{pkgdown}` site to display the qualification status of `{gsm}`.  The sections of the Qualification Report are outlined below

### Session Info

The `sessionInfo()` of the qualification environment is included to show what environment the tests were run in.  This is called after all necessary packages have been loaded and all setup is done. The environment should not change after this part of the report is created.

### Assessment Qualification

Using the specifications, test cases, and test code outlined above the qualification status of all assessments currently qualified within `{gsm}` is shown.  This will be made up of smaller sections for each assessment.  These smaller sections will include the Assessment that is being qualified, this should correspond to the function that is used for that assessment.  An overview of the Specifications is also included that has the ID, description, risk, impact, and associated test cases corresponding to each Specification.  This information is pulled from each Specification YAML file outlined above.  A Traceability Matrix is also included to show what Specifications are covered by what Test Cases.  The last part is an overview of the test cases that correspond to the Assessment.  A table is displayed to show the test case ID, description, and the pass/fail status of the test case.  

### Unit Tests

A summary of the unit test coverage is included in the Qualification Report to show how well the package functions are unit tested.  This is created by using `covr::package_coverage()` and then listing it out by function.

### Pull Requests

The final section of the Qualification Report is an overview of all Pull Requests since last release.  This includes the title, compare and base branches, a link to the GitHub page, requester, reviewers, date requested, and the status of the Pull Request.  While this is meant to be a comprehensive overview of the Pull Requests the release documentation should also include links to all Pull Requests included in the release.