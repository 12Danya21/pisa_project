# PISA 2022: School Resources, Socioeconomic Status and Mathematics Performance

Team project for F26_MDE-CO-02 Data Analytics (Constructor University).
Authors: Dario Shandro, Danylo Redko, Alex Coronel, Danylo Baran.

The study takes the perspective of an education ministry choosing between three investments: educational equipment, smaller classes and better-qualified teachers. Using the public OECD PISA 2022 student and school files (613,744 students, 21,629 schools, 80 education systems), it asks:

- **RQ1** Which school factors correlate with mathematics performance: equipment, class size, teacher qualification?
- **RQ2** What happens to those coefficients after controlling for family background (ESCS)?
- **RQ3** Do a regression and a random forest agree on what matters? If not, why not?
- **RQ4** Do education systems cluster into recognisable types?

The results are observational associations, not causal effects of investment.

## Repository contents

| Path | Contents |
|---|---|
| `notebooks/PISA_2022_Data_Analytics.ipynb` | Full analysis with outputs: data understanding and EDA, preprocessing, survey-weighted regression, predictive modelling, clustering, integrated findings |
| `report/PISA_2022_Report.docx` | Final written report |
| `requirements.txt` | Python packages used |

## Reproducing the analysis

1. Download the PISA 2022 student and school questionnaire data (SAS format) from the [official OECD PISA 2022 database](https://www.oecd.org/en/data/datasets/pisa-2022-database.html).
2. Place `CY08MSP_SCH_QQQ.SAS7BDAT` and `CY08MSP_STU_QQQ.SAS7BDAT` in a `data/raw/` folder.
3. In the first code cell of the notebook, set `project_folder` to the folder that contains `data/raw/` (it currently points to the author's local path).
4. Install the packages (`pip install -r requirements.txt`) and run the notebook from top to bottom.

The raw OECD files are not stored in this repository because of their size.

Earlier versions of the analysis (seven-system pipeline, scripts and intermediate results) remain available in the Git history.
