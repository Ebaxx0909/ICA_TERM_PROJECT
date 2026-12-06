# ICA_TERM_PROJECT
# Do low-income households face higher inflation? (PBS SPI, 2024 to 2026)

Group 1 (Vibe-Coders): Ebaad Ahmed, Shees Zakarya
Course: Introduction to Computer Applications, IBA

## What are we studying?
Our main question: between January 2024 and October 2026, did low-income households (SPI Q1) face higher inflation than high-income households (SPI Q5), in which periods was each group hit harder, and which item prices are linked to the gap?

Q1 is the lowest-income 20% of households. Q5 is the highest-income 20%. The gap is Q1 yearly inflation minus Q5 yearly inflation, in percentage points. A positive gap means Q1 had higher inflation that month. The exact formulas are in `docs/metric_definitions.md`.

## What did we find?
- Overall, Q5 faced more inflation. Prices rose 14.3% for Q1 and 17.7% for Q5 from January 2024 to October 2026.
- Q1 inflation was higher than Q5 in only 8 of 24 months.
- The gap follows wheat flour prices compared with petrol prices (correlation +0.64). Q1 was hit harder when wheat flour rose much faster than petrol. Q5 was hit harder when staple prices were falling, and when wheat flour and petrol both rose fast.
- Q1 households spend 34% of their budget on staples and 18% on fuel and energy. For all households it is 23% and 25%.
- Our simple model is not reliable enough to forecast. We use it only as extra evidence.

More detail is in `key_findings.md`.

## What data did we use?
Two sets of data from the Pakistan Bureau of Statistics (PBS): the weekly Sensitive Price Indicator (SPI) reports, and the Consumer Price Index (CPI) data from 2024 to 2026.

For the SPI we read 105 report files (60 Excel, 45 PDF) covering 103 weeks from November 2024 to November 2026. Each report gives the index for Q1 to Q5 for the week and for the same week last year, so we could build index levels from January 2024. It also gives the 51 items with prices and budget weights.

The CPI tables and the raw reports are not in this folder. You can download both from www.pbs.gov.pk (the SPI and CPI sections). How we cleaned them, and what we did about the missing weeks, is in `docs/ETL_documentation.md`.

## What is in this folder?
| File or folder | What it is |
|---|---|
| `01_descriptive_analysis.ipynb` | What does the data show? |
| `02_diagnostic_analysis.ipynb` | Where is the gap and what is it linked to? |
| `03_predictive_analysis.ipynb` | Can wheat flour and petrol prices estimate the gap? |
| `04_prescriptive_analysis.ipynb` | What should be done? |
| `prepare_data.py` | Makes the clean tables from the raw tables |
| `etl/parse_pbs_reports.py` | Reads the PBS report files into tables |
| `data/raw`, `data/clean` | Raw tables and clean tables |
| `outputs/` | The 8 charts and the model check table |
| `key_findings.md` | The main results |
| `AI_use_log.md` | How we used GenAI |

## How do I run it?
Open the folder in VS Code or Jupyter. Run notebooks 01 to 04 in order, using Run All. You only need pandas, numpy, matplotlib, seaborn and scikit-learn. All paths are relative, so the folder can be moved. Running `prepare_data.py` is optional because the clean tables are already there.

## What are the limits?
- Yearly inflation needs a year of history, so it starts in November 2024. Index levels start in January 2024.
- We only have 24 monthly yearly-inflation numbers, and they overlap, so we say "is linked to", not "causes".
- Five weeks have no report of their own. Three were recovered from the next year's report, and two (28 May and 25 June 2026) could not be. Those months use 3 weeks.
- PBS does not publish Q5 item weights, so item comparisons are Q1 against all households.
- The data is national only. We cannot compare cities or provinces.
- The model's test score changes a lot with the train and test split. No action in the notebook depends on it.

## How did we use GenAI?
We used Claude to help with planning, reading the PBS files, writing and simplifying the Python code, checking our work, and wording the documents. We also had to catch and fix some of its mistakes. The full list is in `AI_use_log.md`.
