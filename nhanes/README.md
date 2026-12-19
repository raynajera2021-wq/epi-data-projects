# NHANES August 2021 to August 2023

National Health and Nutrition Examination Survey, CDC. Interviews, physical exams, and lab tests. Data comes as many small files, one per topic. Files join on the person ID `SEQN`.

## Links

- Cycle home: https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/default.aspx?Cycle=2021-2023
- Variable search: https://wwwn.cdc.gov/nchs/nhanes/search/default.aspx
- Demographics codebook: https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/DEMO_L.htm

## File pattern

Every file in this cycle ends in `_L` and lives at:

`https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/<NAME>_L.xpt`

Codebook for each file: same link with `.htm` in place of `.xpt`.

## Survey design variables

- Interview weight: `WTINT2YR`
- Exam weight: `WTMEC2YR`
- Strata: `SDMVSTRA`
- Cluster: `SDMVPSU`

## Notebooks

- [01_load_explore.ipynb](notebooks/01_load_explore.ipynb): loads demographics into memory and lists every column. Add more file names to load other topics.
