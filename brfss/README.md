# BRFSS 2025

Behavioral Risk Factor Surveillance System, CDC. Phone survey of US adults 18+, all states and territories.

## Links

- Data and documentation: https://www.cdc.gov/brfss/annual_data/annual_2025.html
- Data file (SAS XPT, zipped, 64 MB): https://www.cdc.gov/brfss/annual_data/2025/files/LLCP2025XPT.zip
- Codebook: https://www.cdc.gov/brfss/annual_data/2025/zip/codebook25_llcp-v2-508.zip
- All years: https://www.cdc.gov/brfss/annual_data/annual_data.htm

## Survey design variables

Use these in every weighted estimate.

- Weight: `_LLCPWT`
- Strata: `_STSTR`
- Cluster: `_PSU`
- State: `_STATE` (Texas = 48)

## Notebooks

- [01_load_explore.ipynb](notebooks/01_load_explore.ipynb): loads the file into memory and lists every column.
