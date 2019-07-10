The steps required for preprocessing and analysis:
# Data preprocessing
## 0. Find out what data exists
* Query xnat to find all imaging sessions that include useable data for T2*
* Save a scan list
## 1. Structural data is needed for alignment
### `01_1_proc_structurals`
* Use `01_1_proc_structurals` to go through the scan list from xnat.

* This script will download raw dicoms if they don't exist and will make prepare a list of scans that still need to be processed by the XCP structural module.

### `01_1_1_xcp_struct.sh`
* `01_1_1_xcp_struct.sh` takes the list created above and process the data using the XCP structural module.

## 2. Process T2* data
### `01_create_T2star.sh`
* `01_create_T2star.sh` aligns the B0 magnitude data to the structural data, calculates T2*, and then converts T2* (in ms) to R2* (in seconds).

### `01_2_normalize_to_template`
* `01_2_normalize_to_template` handles spatial normalization to the PNC group template.

## 3. Extract the basal ganglia ROIs
* ROIs are created using ANTs joint label fusion on the PNC group template.
###`02_extract_ROIs_TEMPLATE.sh`
* Average R2* signal is extracted for all ROIs using `02_extract_ROIs_TEMPLATE.sh`
### `03_combine_data_TEMPLATE.sh`
* Data for all subjects is combined into one csv file using `03_combine_data_TEMPLATE.sh` (which also uses `relabel_03_2_TEMPLATE.m`.

# Analysis
## 1. Compile all the data
### `compileData.R`
* `compileData.R` takes the csv generated for the R2* data and combines it with appropriate demographic and cognitive factor score data.

## 2. Conduct the analyses.
### `GAMM_Models.Rmd `
* `GAMM_Models.Rmd ` executes the GAMMs for `age` and `age*cognition` effects.
* There is detailed info contained within the script, but in brief, the script determines the best model to use and then confirms statistical significance using a parametric bootstrap likelihood ratio test.


