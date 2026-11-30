# Data Cleaning Explanation

Dataset: "Data_set.csv"

**df** is the original data.
**raw** is the copy.

---
## Cell 1: Imports pandas, numpy, matplotlib.pyplot & seaborn
- Importing these libraries helps us conduct cleaning and analyzing operations

---

## Cell 2: Loading the dataframe
- Loads the Dataframe into the notebook and assigns the variable 'df'

---

## Cell 3-8: Making the copy and inspecting at the original data.

- `raw = df.copy()` Makes a copy of the data. I clean `raw` and `df` stays untouched.
- `df.shape` Shows rows and columns: 1581 rows, 28 columns.
- `df.info()` Shows each column's data type and how many values are not empty.
- `df.isnull().sum()` Counts the missing values in each column.

---

## Cell 9: Removing the Group column

- `raw.groupby('Group')['Year'].agg(['mean', 'count'])` Sums the rows by Group and shows the average year and the row count. A is always 2024, B is 2025 and C is 2026, so Group is just the year again.
- `raw.drop('Group', axis=1)` This deletes the Group column. `axis=1` means column. Without it, pandas thinks you want to delete a row.

---

## Cell 10: Making a Date column

- `raw['Year'].astype(str)` This turns the year numbers into text, so I can join them with `-`.
- `+ '-' + raw['Month'].astype(str) + '-01'` Joins year, month and the 1st day into text. E.g: `2024-1-01`.
- `pd.to_datetime(date_text, format='%Y-%m-%d')` Changing that text into a real date. `format` tells pandas the order is year, month, day.
- `raw.insert(0, 'Date', ...)` This puts the new date column at position 0, so it is the first column.

---

## Cell 11: Removing extra spaces

- `.str.strip()` This removes spaces at the start and end of the text in description and unit. 

---

## Cell 12: Looking at the missing values

- `raw[raw['Gujranwala'].isnull()]` Shows the rows where Gujranwala is empty.
- `.head()` shows the first 5 of those rows. It shows Rice IRRI-6/9 is always empty for Gujranwala, Sialkot and Lahore, and the Khuzdar line shows gas charges.

---

## Cell 13: Filling the missing values

- `raw['Gujranwala']` This picks the Gujranwala column. It is the column with empty cells.
- `.fillna(...)` This code fill the empty cells with a value, it only touches the empty cells. Cells that already have a price remain same.
- `raw['Avg_Price_Current_Month']` This is the value used to fill. For each row, it is the average price of that item for that month.
- `raw['Gujranwala'] = ...` Saves the filled column back into `raw`.
- The same line is repeated for Sialkot, Lahore and Khuzdar, because those are the 4 columns with empty cells.
- `raw.isnull().sum().sum()` counts every empty cell left in the whole data. It should print 0.

### Why `Avg_Price_Current_Month`

Pandas fills each empty cell with the average price from the same row. It works row by row, so the item and the month always match.

For example, Rice IRRI-6/9 in January 2024 has an empty Gujranwala price. Its row average is 167.66, so Gujranwala becomes 167.66. The same happens for Sialkot and Lahore in that row.

### Why not the mean of the column

`raw['Gujranwala'].mean()` This would average Gujranwala for all 51 items together. Flour (about 2800) and rice (about 167) would get mixed, and the filled price will not be the best representation of average value. The row average keeps each fill close to the real price of that item.

---

## Cell 15: Sort

- `raw.sort_values(['S_No', 'Date'])` Sorts by item number first, then by date. Each item's prices are together in time order.

---

## Cell 19-21: Final checks

- `print(df.shape, raw.shape)` Comparing the original and the cleaned copy. Both should be (1581, 28).
- `raw.dtypes` Checks that Date is a datetime(datatype) and the prices are numbers(datatype).
- `raw.isnull().sum()` Checks that only the 4 expected columns still have missing values.
- `raw.duplicated().sum()` counts the duplicate rows, which should be 0.

---

## Cell 22 & 23: Save and Final Inspection

- `raw.to_csv('Data_set_clean.csv', index=False)` saves the cleaned data as a new file. `index=False` stops pandas from adding an extra column of row numbers.
- `raw` displays the updated dataframe 

---
