### For Josiane:

All the code for data preprocessing can be found here: 

`/data/jux/BBL/projects/brain_iron/scripts ` 

Processed data is here: 

`/data/jux/BBL/projects/brain_iron/t2starData`  

Code for the stats is here: 

`/data/jux/BBL/projects/brain_iron/scripts/PublicationScripts`  

Additional data (demographics, behavioral, QC, etc) is here:

 `/data/jux/BBL/projects/brain_iron/input_data`  


***


The steps required for preprocessing and analysis:
# Data preprocessing
## 0. Find out what data exists
* These scripts are not included here, but they accomplish the following goals:
* Query xnat to find all imaging sessions that include useable data for T2*
* Save a scan list
## 1. Structural data is needed for alignment
### `01_1_proc_structurals`
* `01_1_proc_structurals` goes through the scan list from xnat and determines what data exists and what still needs to be downloaded and/or processed.

* This script will download raw dicoms if they don't exist and will make prepare a list of scans that still need to be processed by the XCP structural module.

### `01_1_1_xcp_struct.sh`
* `01_1_1_xcp_struct.sh` takes the list created above and process the data using the XCP structural module.
* This should be done one project at a time.

## 2. Process T2* data
### `01_create_T2star.sh`
* `01_create_T2star.sh` aligns the B0 magnitude data to the structural data, calculates T2*, and then converts T2* (in ms) to R2* (in seconds).

### `01_2_normalize_to_template`
* `01_2_normalize_to_template` handles spatial normalization to the PNC group template.

## 3. Extract the basal ganglia ROIs
* ROIs were created using ANTs joint label fusion on the PNC group template. These ROIs are applied to each subject's data.  

### `02_extract_ROIs_TEMPLATE.sh`
* Average R2* signal is extracted for all ROIs in the JLF template using `02_extract_ROIs_TEMPLATE.sh`
### `03_combine_data_TEMPLATE.sh`
* Data for all subjects is combined into one csv file using `03_combine_data_TEMPLATE.sh` (which also uses `relabel_03_2_TEMPLATE.m`.

# Analysis
## 1. Compile all the data
### `compileData.R`
* `compileData.R` takes the csv generated for the R2* data and combines it with appropriate demographic and cognitive data. This script essentially merges different csv files together.

## 2. Conduct the analyses.
### `GAMM_Models.Rmd `
* `GAMM_Models.Rmd ` executes the GAMMs for `age` and `age*cognition` effects.
* There is detailed info contained within the script, but in brief, the script determines the best model to use and then confirms statistical significance using a parametric bootstrap likelihood ratio test.


