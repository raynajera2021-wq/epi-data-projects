# NHIS 2025

National Health Interview Survey, CDC. In-person and phone interviews. This folder uses the Sample Adult file.

## Links

- Documentation (2024 page, 2025 follows the same layout): https://www.cdc.gov/nchs/nhis/documentation/2024-nhis.html
- Data folder: https://ftp.cdc.gov/pub/Health_Statistics/NCHS/Datasets/NHIS/2025/
- Sample Adult file (CSV, zipped): https://ftp.cdc.gov/pub/Health_Statistics/NCHS/Datasets/NHIS/2025/adult25csv.zip
- Codebooks: https://ftp.cdc.gov/pub/Health_Statistics/NCHS/Dataset_Documentation/NHIS/2025/

## Survey design variables

- Weight: `WTFA_A`
- Strata: `PSTRAT`
- Cluster: `PPSU`

## Notebooks

- [01_load_explore.ipynb](notebooks/01_load_explore.ipynb): loads the Sample Adult file into memory and lists every column.
