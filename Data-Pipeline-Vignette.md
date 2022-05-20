# Intro

The {gsm} package provides a standardized workflow that leverages Key Risk Indicators (KRIs) and thresholds to conduct study-level Risk Based Monitoring (RBM) for clinical trials. This vignette provides an overview of the {gsm} data model.  First, we provide an overview of standardized data pipeline used to calculate KRIs and evaluate thresholds to set site-level flags. We also discuss workflows and reports that allow users to run multiple KRIs concurrently on a study.
 
# KRI Data Pipeline

![image](https://user-images.githubusercontent.com/3680095/169086356-e31ab9a5-c709-46cf-9bd9-68b7bdbba72b.png)

< add overview describing KRI calculation work flow `Filter -> Map -> Assess` > 

## Assessment Data Pipeline

<img width="862" alt="image" src="https://user-images.githubusercontent.com/3680095/157536920-81fa77b1-2ded-4e5b-8915-07537c1fb8d5.png">

The image above provides an overview of the KRI assessment pipeline. The pipeline is a standardized 4 step process for **assessing** data issues by going from participant-level `input` data to a standardized site-level `summary` of model results. The functions used in each step of the data pipeline along with the inputs and outputs data sets are described in more detail below.

1. `input` data - Cross-domain participant-level input data with all needed data for KRI derivation.
2. `transformed` data - Site-level transformed data including KRI calculation. Created by `Transform` functions. 
3. `analyzed` data - Site-level analysis result data. Created by `Analyze` functions. 
4. `flagged` data - Site-level analysis results with flags added. Created by passing numeric `thresholds` to a `Flag` function.
5. `summary` data - Standardized subset the flagged data. This summary data has the same structure for all assessments and always includes both `KRI` and `Flag` values so that we can easily look at trends for any given site across multiple assessments. Created using a `Summarize` Function. 

Finally, each assessment has an `Assess` function that sequentially executes all 4 of the functions and returns a list containing all 5 data sets listed above. 

## Generating `input` data

Creating input data is outside the scope of the assessment pipeline. The specifications for `input` data are designed so that the data can easily be generated from multiple clinical data standards (e.g. Raw, ADaM or SDTM). Most assessments have `Map` functions that can be used to generate `input` data. For example, the Adverse Event assessment has 2 map functions, `AE_Map_Raw()` and `AE_Map_Adam()` which create `input` data from Raw and ADaM data respectively. 

These `map` functions are provided for convenience, but may not work for all clinical studies. When no `map` function is available for a given assessment, it is expected that the user will manually create `input` data following the specifications for that assessment. 

## Assessment Specification
<TODO>

# Study-Level Data Pipeline
<TODO>

# Appendix

## Metadata Technical Specifications

Running multiple assessments in {gsm} involves a number of YAML files that provide metadata to orchestrate the workflow that is triggered by `Study_Assess()`. The YAML file for any given assessment feeds expected values for the names of input data, required columns, column properties (e.g. unique values or non-missing values), and filtering steps. 

Below is an overview of each YAML specification for the Adverse Events assessment.

### Assessments Specification

Below is a sample Assessments YAML file for the Adverse Events assessment, as well as a table describing the required metadata that can be customized accordingly.

| YAML Tag                                 | Description                                                                                                                                                                  |
|------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| label: Treatment-Emergent Adverse Events | Label used to describe the assessment.                                                                                                                                       |
| tags:                                    | Labels to be appended as a column to summary data. The first value will   be the column name, and the second value will be the row value for all rows   in the summary data. |
| Assessment: Safety                       | Creates a column "Assessment" with the value "Safety"   in the summary data.                                                                                                 |
| Label: AEs                               | Creates a column "Label" with the value "AEs" in the   summary data.                                                                                                         |
| workflow:                                | The workflow specification begins the steps in a given assessment.                                                                                                           |
| -name: FilterDomain                      | Initiates the {gsm} function FilterDomain().                                                                                                                                 |
| inputs:                                  | Specifies the required input data for FilterDomain().                                                                                                                        |
| output:                                  | Specifies the required output data for FilterDomain() to be used as input   data in the next step in the workflow.                                                           |
| params:                                  | Specifies parameters to be passed to FilterDomain().                                                                                                                         |
| strDomain: dfAE                          | Specifies the domain that will be filtered.                                                                                                                                  |
| strColParam: strTreatmentEmergentCol     | Specifies that the strTreatmentEmergentCol will be used to filter dfAE.                                                                                                      |
| strValParam: strTreatmentEmergentVal     | Specifies the value that strTreatmentEmergentCol will be filtered on.                                                                                                        |
| -name: AE_Map_Raw                        | Initiates the {gsm} function AE_Map_Raw().                                                                                                                                   |
| inputs:                                  | Because AE_Map_Raw() requires two inputs, a colon is used to list   multiple inputs.                                                                                         |
| - dfAE                                   | Specifies event-level data to be used in AE_Map_Raw().                                                                                                                       |
| - dfSUBJ                                 | Specifies subject-level data to be used in AE_Map_Raw().                                                                                                                     |
| output: dfInput                          | Specifies the required output data for AE_Map_Raw() to be used as input   data in the next step in the workflow.                                                             |
| -name: AE_Assess                         | Initiates the {gsm} function AE_Assess().                                                                                                                                    |
| inputs: dfInput                          | Specifies the required input data for AE_Assess().                                                                                                                           |
| output:                                  | Specifies the required output data for AE_Assess().                                                                                                                          |
| params:                                  | Specifies parameters to be passed to AE_Assess().                                                                                                                            |
| strMethod: "poisson"                     | Specifies that a poisson model will be used in AE_Assess().                                                                                                                  |
```
label: Treatment-Emergent Adverse Events
tags:
  Assessment: Safety
  Label: AEs
workflow:
  - name: FilterDomain
    inputs: dfAE
    output: dfAE
    params:
      strDomain: dfAE
      strColParam: strTreatmentEmergentCol
      strValParam: strTreatmentEmergentVal
  - name: AE_Map_Raw
    inputs: 
      - dfAE
      - dfSUBJ
    output: dfInput
  - name: AE_Assess
    inputs: dfInput
    output: lResults
    params:
      strMethod: "poisson"
```

### Mappings Specification

Below is a sample Mappings YAML file for the Adverse Events assessment, as well as a table describing the required metadata that can be customized accordingly.

| YAML Tag                   | Description                                                                            |
|----------------------------|----------------------------------------------------------------------------------------|
| dfInput:                   | Top-level description that specifies the name of the required input for   AE_Assess(). |
| strIDCol: "SubjectID"      | Specifies that the ID column is named `SubjectID`.                                       |
| strSiteCol: "SiteID"       | Specifies that the Site ID column is named `SiteID`.                                     |
| strCountCol: "Count"       | Specifies that the Count column is named `Count`.                                        |
| strExposureCol: "Exposure" | Specifies that the Exposure column is named `Exposure`.                                  |
| strRateCol: "Rate"         | Specifies that the Rate column is named `Rate`.                                          |

```
dfInput:
  strIDCol: "SubjectID"
  strSiteCol: "SiteID"
  strCountCol: "Count"
  strExposureCol: "Exposure"
  strRateCol: "Rate"
```

### Specs Specification

Below is a sample Specs YAML file for the Adverse Events assessment, as well as a table describing the required metadata that can be customized accordingly.

| YAML Tag           | Description                                                                                                            |
|--------------------|------------------------------------------------------------------------------------------------------------------------|
| dfInput:           | Top-level description that specifies the name of the required input for   AE_Assess().                                 |
| vRequired:         | Specifies required columns for dfInput in the AE_Assess() function.                                                    |
| - "strIDCol"       | Notes that strIDCol is required. The column name for strIDCol is   specified in the Mappings YAML file.                |
| - "strSiteCol"     | Notes that strSiteCol is required. The column name for strSiteCol is   specified in the Mappings YAML file.            |
| - "strCountCol"    | Notes that strCountCol is required. The column name for strCountCol is   specified in the Mappings YAML file.          |
| - "strExposureCol" | Notes that strExposureCol is required. The column name for strExposureCol   is specified in the Mappings YAML file.    |
| - "strRateCol"     | Notes that strRateCol is required. The column name for strRateCol is   specified in the Mappings YAML file.            |
| vUniqueCols:       | Specifies columns that must contain unique values for dfInput in the   AE_Assess() function.                           |
| - "strIDCol"       | Notes that strIDCol must contain unique values. The column name for   strIDCol is specified in the Mappings YAML file. |

```
dfInput:
  vRequired:
    - "strIDCol"
    - "strSiteCol"
    - "strCountCol"
    - "strExposureCol"
    - "strRateCol"
  vUniqueCols:
    - "strIDCol"
```

