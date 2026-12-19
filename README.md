# epi-data-projects

Public health and epidemiology research practice. Each project runs the full research cycle: question, study design, data, analysis, findings, write-up.

## Datasets

Each dataset has its own folder. Datasets stay separate.

| Folder | Dataset | Year | Unit |
|---|---|---|---|
| [brfss/](brfss/) | Behavioral Risk Factor Surveillance System (CDC) | 2025 | US adults 18+ |
| [nhanes/](nhanes/) | National Health and Nutrition Examination Survey (CDC) | Aug 2021 to Aug 2023 | US residents, all ages |
| [nhis/](nhis/) | National Health Interview Survey (CDC) | 2025 | US adults |

## How data is handled

- Code runs in GitHub Codespaces. Open the repo, click Code, then Codespaces, then Create codespace.
- Notebooks read each file from the CDC link straight into memory. No file is saved to disk.
- Raw data never goes to GitHub. See `.gitignore`.

## Tools

Python, R, Jupyter, SQL, SAS (SAS OnDemand).
