# Analysis Workflows

This vignette describes analysis workflows for gsm. 

# Setup and Installation

To install `gsm`  run the following code: 

```
# Install and load sample raw data
devtools::install_github("Gilead-BioStats/clindata", ref="main")
library(clindata)

# Install sample SDTM and AdAM data
install.packages('safetyData')
library(safetyData)

# Install and load gsm
devtools::install_github("Gilead-BioStats/gsm", ref="main")
library(gsm)

```

# Example 1 - Running a Single Assessment

All Assessments can be run as standalone processes that create several useful data summaries. The gsm data pipeline is described in detail in the data pipeline vignette (TODO add link), but running a single assessment is a 3-step process: . 

1. Map Domain-level data to the input data standard for the selected assessment (e.g. `ae_input <- AE_Map_Adam(ADAE)`)
2. Run the assessment (e.g. `ae_assess<-AE_Assess(ae_input)`)
3. (optional) Generate a visualization from the Assessment results

Putting this all together for the AE Assessment looks like this:

```
dfInput <- AE_Map_Adam( safetyData::adam_adsl, safetyData::adam_adae )
SafetyAE <- AE_Assess( dfInput )
dfBounds <- Analyze_Poisson_PredictBounds(SafetyAE$dfTransformed, c(-5,5))
Visualize_Scatter(SafetyAE$dfFlagged, dfBounds)
```

Each assessment has representative examples in the help files - the example above was adapted from the example in `?AE_Assess`.

# Example 2 - Running a Single Assessment on non-standard data

# Example 3 - Running Multiple Assessments using Raw+ data
 
# Example 4 - Running Multiple Assessments using Raw data