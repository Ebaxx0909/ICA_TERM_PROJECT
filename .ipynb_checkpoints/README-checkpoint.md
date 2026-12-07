# ICA_TERM_PROJECT
# Pakistan's Inflation Trap: Which households feel it most?

Group 1 (Vibe-Coders): Ebaad Ahmed, Shees Zakarya, Zain ul Abideen, Safwan Salman
Course: Introduction to Computer Applications
Section: 101448

## What are we studying?
Research question: Between January 2024 and October 2026, did low-income households (SPI Q1) face higher inflation than high-income households (SPI Q5), and which items and periods drive the gap? 

Q1 is the lowest-income 20% of households. Q5 is the highest-income 20%.

## What did we find?
- Fuel jumped in 2026. Petrol averaged Rs 266 per litre in 2024 and Rs 262 in 2025, then Rs 336 in 2026 (+28%). Diesel went from Rs 270 to Rs 270 to Rs 353 (+31%). The 2026 average has 9 months.
- A few items rose very fast. Compared with the same month last year, tomatoes rose 208.5% (July 2026) and onions rose 131.9% (April 2024). Gas charges rose about 1,100%, so we left them out of the chart.
- However, we observed that not every price rose. From January 2024 to October 2026, ladies' sandals rose about 25.7% a year and LPG cylinders about 20.3%. Eggs fell about 15.6% a year and garlic about 10.9%.
- The share of items costlier than a year earlier was 90.2% in January 2024, 56.9% in April 2025 and 70.6% in October 2026.
- Cities are different. In 2026 Lahore had the highest median yearly price change (7.24%), then Peshawar (6.40%). Bahawalpur was lowest (2.32%) and the only city lower than in 2025.
- All five income groups saw a similar price rise. From January 2024 to October 2026 the price index rose 13.4% for Q1 and 14.0% for Q5. Q4 was highest (14.5%) and Q2 was lowest (12.9%).
- The same prices hurt poor households much more. Our essentials basket costs about Rs 13,106 in October 2026. That is 32.2% of the minimum wage (Rs 40,700) and 31.3% of the poorest 20%'s income. For the richest 20% it is only 9.4%.

 As a result, prices rise by almost the same amount for everyone, but the burden was not the same.

## What data did we use?
Data from the Pakistan Bureau of Statistics (PBS), January 2024 to October 2026.

- `Data_set.csv` has 1,581 rows. Each row is one item in one month. There are 51 essential items, prices for 17 cities, and the average price this month, last month and the same month last year. The cleaned file is `Data_set_clean.csv`.
- `item_price_change_jan2024_oct2026.csv` has each item's price for Q1 to Q5 in January 2024 and October 2026.
- `category_inflation_index_by_quintile.csv` has a price index for Q1 to Q5, with January 2024 = 100.
- The income numbers in the basket part (minimum wage and the five income groups) were typed into the notebook by hand.

How we cleaned `Data_set.csv` is in `03_data_quality_log.md`. We dropped the Group column, made a real Date column, removed extra spaces, and filled 109 missing city prices with that item's average price for the month.

## What is in this folder?
| File | What it is |
|---|---|
| `Data_Operations.ipynb` | All the code: cleaning, analysis and charts |
| `RAW_DATA/` | The original data files |
| `Data_set_clean.csv` | The cleaned data, made by the notebook |
| `01_project_charter.md` | Question, roles and Success criteria |
| `02_data_source_&_dictionary.md` | Where the data came from |
| `03_data_quality_log.md` | What we cleaned, step by step |
| `04_analysis_report.md` | What we found and what could be done |
| `AI_use_log.md` | How we used GenAI |
| Final poster (PDF) | Our poster for the Code for Change event |

## What does the notebook do?
- Cleans the data: checks the types and missing values, then fixes them.
- Tracks fuel: petrol and diesel by month and by year.
- Finds the extremes: the biggest price jumps, and each item's average yearly change.
- Compares cities: the median yearly price change for 17 cities, and a heatmap by month.
- Checks how widespread the rises were: the share of items costlier, cheaper or unchanged.
- Compares income groups: the price index for Q1 to Q5.
- Prices an essentials basket (wheat flour, milk, eggs, sugar, ghee, gram) and compares it with income.

## What are the limits?
- These are not official inflation rates. The city numbers are the median of each item's yearly change, and every item counts the same.
- Three months are missing: February 2024, June 2025 and September 2026. The 2026 numbers have only 9 months, and the 2024 and 2025 fuel averages have 11.
- The basket is only an example. We assumed the quantities (for example 30 litres of milk). It leaves out rent, bills, transport, school and health. We typed in the income numbers ourselves. 
- We could not confirm the Q1 to Q5 index against PBS. We compared `category_inflation_index_by_quintile.csv` with the PBS weekly SPI reports and they did not match. In about half of the months they disagreed on whether Q1 or Q5 had higher inflation. So the finding that the groups were similar is not confirmed. Read it with care.
- We show links, not causes. The data only has prices. It has nothing on spending or income, and it is national and city level, not household level.
- The notebook is descriptive only. We did not build a prediction model.

## How did we use GenAI?
We used Claude as a helping tool to review our project, check our data, advise on our code. The full list is in `AI_use_log.md`.
