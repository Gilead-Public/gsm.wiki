# Overview
Qualification for this repository is done to ensure that the package is functioning as intended.  While unit tests should also be written to test the code, qualification testing is used to test that the expected behaviors are happening correctly.  Qualification is done using the valtools package framework which provides a strong documentation structure as well as a cohesive qualification report.  This qualification process will me modified to add new assessments and should be updated whenever there are updates that effect the workflows tested by qualification tests.  Qualification tests are designed to provide developers with a repeatable process that is easy to update and document.  To learn more about qualification/validation with the valtools framework [this whitepaper](https://phuse.s3.eu-central-1.amazonaws.com/Deliverables/Data+Visualisation+%26+Open+Source+Technology/WP059.pdf) has a ton of great information.

# Process
Below is an overview of the qualification process.  While not all steps in the process will be used every time they are laid out so both new and existing qualification testers. [This vignette](https://phuse-org.github.io/valtools/articles/starting-validated-package.html) lays out the process for validating a package using valtools and is the basis of the process used here.  

## Setup
Anyone doing qualification testing must be added to the qualification yml file.  A new user can be added the the yml file by using `valtools::vt_add_users_to_config()` and filling out the prompts.  This should be done for every developer that will be creating qualification tests.

### Qualifying a New Function


1. Use `valtools::vt_use_req(name = "Specifications_for_FUNCTION_NAME")` to create a markdown file containing broad specifications for qualification of the function. Make sure that **FUNCTION_NAME** is the exact function name used in the package. The markdown file will automatically be setup in the `./vignettes/requirements` folder.
2. Use `valtools::vt_use_test_case(name = "Test_Cases_for_FUNCTION_NAME")` to create a markdown file containing more specified test cases for qualification of the function. As above, make sure that **FUNCTION_NAME** is exact and consistent. The markdown file will automatically be setup in the `./vignettes/test_cases` folder.
3. Use `valtools::vt_use_test_code(name = "Tests_for_FUNCTION_NAME")` to create test code for qualification of the function. Similarly, make sure **FUNCTION_NAME** is correct. Code will automatically be setup in the `./vignettes/test_code` folder.


## Specifications
Specifications are the expected behaviors that are being tested.  These should be broad pieces of the assessment and will likely cover larger pieces of the qualification documentation whereas test cases will cover the specific pieces being tested.  

### Specification Document Creation
One specification document will be created per assessment.  This should be name with the assessment that is being qualified.  For example the qualification specification for the AE Assessment would be called "Specifications_for_AE_Assessment".  This should be done using `valtools::vt_use_req()` 

### Specification Risk Assessment
One of the main parts of each assessment is the risk assessment.  This is done in the header section when outlining the requirements. A risk assessment has 3 parts to it, the level, the risk severity, and the impact severity.  The level is made up of the other two pieces and is on a 1 to 5 scale with 5 being the highest risk level and 1 being the lowest.  The risk severity of the specification can be low, medium, or high and corresponds to the risk level that this specification would fail.  The impact severity can be can be low, medium, or high and corresponds to the impact that the specification failing would have.

### Example
```r
#' @title Specifications for AE Assessment  
#' @editor Nathan Kosiba  
#' @editDate 2022-02-08  
#' @riskAssessment  
#' 1.1: 5, High Risk, High Impact  
#' 1.2: 3, Low Risk, High Impact  

+ 1.1 Given correct input data an Adverse Event assessment can be done using the poisson method  
+ 1.2 Assessments are correctly grouped by the site variable  
```
 
## Test Cases
Test cases take specifications and turn them into the actual testable pieces that make up the larger specification.  The test cases are built to confirm that the package meets the requirements laid out for it.  Test cases should be representative of how a user may utilize the program since that will be the most helpful to uncovering defects and supporting test automation.

### Test Case Document Creation
One test case document will be created per assessment.  This should be name with the assessment that is being qualified.  For example the qualification specification for the AE Assessment would be called "Test_Cases_for_AE_Assessment".  This should be done using `valtools::vt_use_test_case()` 

## Test Code
Test code is the code that actually tests the test cases, these are directly linked using the test case id.  Test code should be written in a clear and concise manner making it quick to execute and easy to review and interpret. 

When writing a test case based on the `{valtools}` framework, be sure to take advantage of the `roxygen2` tags **for each individual test** as noted below:
```r
#' @editor Matt Roumaya
#' @editDate 2022-02-18
test_that("1.1",{
test_data <- mtcars
expect_true(is.data.frame(test_data))
}

#' @editor Matt Roumaya
#' @editDate 2022-02-18
test_that("1.2",{
test_data <- mtcars
expect_true(names(mtcars)[1] == "mpg")
}
```


TODO: add part about editing test code with a reminder to update editor/editDate above the test 

