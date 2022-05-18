# Analysis Workflows

This vignette describes analysis workflows for `{gsm}`. 

## Setup and Installation

### Create a Personal Access Token
Before installing `{gsm}`, you must create a personal access token (PAT) on GitHub, because both `{gsm}` and `{clindata}` live in the **Gilead-BioStats** private repository. Be sure to follow Gilead best practices for single sign-on and multi-factor authorization. 

* Use [this guide](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) to set up a PAT. **Make sure to save your PAT in a secure location, following best practices to keep your PAT safe.**
* Once your PAT is set up, follow [these steps](https://docs.github.com/en/enterprise-cloud@latest/authentication/authenticating-with-saml-single-sign-on/authorizing-a-personal-access-token-for-use-with-saml-single-sign-on) to authorize your token.   

### Install `{gsm}`, `{clindata}`, and `{safetyData}`

First, you must register your PAT to gain access to the private repositories. Do this by running:
```
credentials::set_github_pat()
```
This will prompt a pop-up window to provide your secure PAT.

Next, run the following to install `{clindata}`, `{safetyData}`, and `{gsm}`. 

```
## Install and load sample raw data
devtools::install_github("Gilead-BioStats/clindata", ref = "main")
library(clindata)

## Install and load sample SDTM and AdAM data
install.packages('safetyData')
library(safetyData)

## Install and load gsm
devtools::install_github("Gilead-BioStats/gsm", ref = "main")
library(gsm)
```

## Example 1 - Running a Single Assessment

All assessments can be run as standalone processes that create several useful data summaries and a visualization. The `{gsm}` data pipeline is described in detail in the [data pipeline vignette](https://github.com/Gilead-BioStats/gsm/wiki/Data-Pipeline-Vignette). 

Running a single assessment is a 2-step process: 

1. Map Domain-level data to the input data standard for the selected assessment (e.g. `dfInput <- AE_Map_Raw()`)
2. Run the assessment (e.g. `ae_assess <- AE_Assess(dfInput)`)

Putting this all together for the AE Assessment looks like this:
```
library(clindata)
library(safetyData)
library(gsm)

# Map Domain-level data to the input data standard for the selected assessment
dfInput <- AE_Map_Raw()

# Run the assessment
ae_assess <- AE_Assess(dfInput)
```

Each assessment has representative examples in the help files - the example above was adapted from the example in `?AE_Assess`.

## Example 2 - Running a Single Assessment on non-standard data

## Example 3 - Running Multiple Assessments using Raw+ data
 
## Example 4 - Running Multiple Assessments using Raw data