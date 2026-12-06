# Remote Work Trends, Employee Experience and Productivity Dashboard

AnalystLab Africa, Experience Lab Internship Programme, Week 7, Track A (Data Analytics)
Author: Keabetsoe Lesia 

## 1. Purpose

This project analyses two remote-working survey datasets (2020 and 2021) to help HR professionals and workplace strategy teams understand remote-working participation, employee preferences, self-reported productivity, organisational support, barriers, time use and, for 2021, employer policy and hybrid working.

The data are self-reported survey responses. They are not measured productivity or organisational performance, and results describe associations, not causes.

## 2. Tools and one deliberate deviation

| Tool | Use |
|---|---|
| Python 3, pandas, numpy | Data preparation and analysis |
| Streamlit, Plotly | Interactive dashboard |
| VS Code | Development environment |

**Deviation from the recommended tools:** the assignment recommends Power BI Desktop. It was not available on my setup (macOS, and sign-up required an organisational account that my university email did not satisfy). The dashboard was therefore built with Streamlit and Plotly. The five dashboard pages, filters and KPI definitions follow the assignment brief. The `.pbix` deliverable is replaced by the Streamlit source code (`app.py`) and screenshots, and DAX measures are replaced by equivalent pandas calculations documented in the KPI definition sheet.

**AI assistance:** I used Claude (Anthropic) as an AI assistant for guidance, code drafting and checking. I ran and tested all code myself and independently checked key results against separate counts. [Edit this paragraph so it accurately describes your own use.]

## 3. Project structure

```
week7_remote_work/
├── data/                  # raw survey files (not included in this repository)
│   ├── 2020_rws.csv
│   └── 2021_rws.csv
├── output/                # cleaned files written by prep.py
│   ├── clean_2020.csv
│   └── clean_2021.csv
├── prep.py                # data preparation and cleaning
├── analysis.py            # analysis tables (Tasks 2 to 6)
├── app.py                 # Streamlit dashboard
├── requirements.txt
├── notes.md               # running log of decisions
├── docs/                  # Data-Quality Assessment, KPI sheet, executive summary
└── screenshots/           # dashboard screenshots and validation evidence
```

The raw data and cleaned files are not committed to GitHub. Place `2020_rws.csv` and `2021_rws.csv` in `data/` before running.

## 4. Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## 5. How to run

Run the scripts in this order from the project folder:

```bash
python prep.py            # cleans both files and writes output/clean_2020.csv and clean_2021.csv
python analysis.py        # prints the analysis tables
streamlit run app.py      # opens the dashboard in the browser
```

## 6. Methodology

1. **Import and inspect.** Both files were loaded and their shapes checked against the assignment sheet (2020: 1,507 rows, 73 columns; 2021: 1,512 rows, 109 columns).
2. **Compare structure.** Only one column name matched exactly. Removing stray spaces raised that to 11, and matching reworded questions raised it further. No columns were combined because their names looked similar, and each pair was checked for wording, reference period and answer categories.
3. **Quality checks.** Duplicate Response IDs (none in either file), missing values, inconsistent categories and impossible values were investigated. Details are in the Data-Quality Assessment.
4. **Standardise.** Whitespace, gender, industry, occupation, organisation size and productivity labels were standardised. Agreement and likelihood scales were mapped to 1 to 5 scores in new columns. A `survey_year` column was added to each file.
5. **Analyse.** Tables were produced for remote time (reported and preferred), preferences by group, productivity, organisational support, barriers, time allocation and (2021) employer policy and hybrid working.
6. **Dashboard.** A Streamlit app with sidebar filters (survey year, Metro/Regional, industry) and the five pages from the brief.
7. **Validate.** Key calculations were checked against independent counts (see section 9).

## 7. Key assumptions and decisions

- 2020 and 2021 are separate samples. Response IDs are not linked across years and no claim is made that individuals changed their views.
- Percentages use respondents who were asked and answered. Blank answers are never counted as negative responses.
- "Remote-working participation" means any answer other than "Rarely or never". The reference periods differ (2020: last 3 months; 2021: this year).
- Preference groups (little or none, under half, about half, majority) were created for the analysis and are not source categories.
- "Only employee" and "sole trader" organisation sizes were merged (assumption).
- Time-allocation rows were kept only if all four activities were answered, every value was between 0 and 24, and the four activities added to more than 0 and at most 24 hours. Sleep is excluded because it exists only in 2021.
- 2020 barrier results exclude "Lack of motivation", whose label appears twice in the survey export and cannot be separated.
- Groups with fewer than 30 respondents are not used for headline findings.

## 8. Limitations

- Self-reported perceptions only. No independent measure of productivity or performance.
- The samples are not assumed to be nationally representative.
- Year-to-year comparisons are descriptive. Questions differ in wording, reference period and answer options.
- 2021 time-allocation answers add to 24 hours including sleep, and 2020 answers do not, so the years are not like-for-like.
- Associations only. Remote working is not claimed to cause changes in productivity, wellbeing or satisfaction.

## 9. Validation

[Update with your final evidence and screenshots.]

- Row and column counts match the assignment sheet.
- Common plus year-specific columns add up to 73 and 109.
- No duplicate Response IDs in either file.
- 2021 "caring responsibilities" barrier row matched an independent count (n = 1,108).
- Headline 2021 policy figures matched independent counts.
- Time-allocation block sizes matched independent counts.
- Regional respondents in 2021 (353) matched across the analysis table and an independent count.
- Year filters tested in the dashboard (2020, 2021, both; Regional filter).

## 10. Dashboard status

| Page | Status |
|---|---|
| 1. Remote Work Overview | Complete |
| 2. Remote Work Preferences | [UPDATE] |
| 3. Productivity and Employee Experience | [UPDATE] |
| 4. Remote Work Barriers | [UPDATE] |
| 5. Employer Policies and Hybrid Work | [UPDATE] |

## 11. Privacy

The data contains no names or contact details. Response IDs are not used to link people across years. The gender category "Other" has one respondent and should be grouped with "Rather not say" in any chart or filter. The raw and cleaned data are excluded from version control.

## 12. Deliverables checklist

-  Streamlit app source (`app.py`) in place of the Power BI `.pbix` (see section 2)
-  Python data preparation script (`prep.py`) and analysis script (`analysis.py`)
-  Data-Quality Assessment
-  KPI definition sheet
-  Dashboard screenshots
-  Executive summary of findings and recommendations
-  README
