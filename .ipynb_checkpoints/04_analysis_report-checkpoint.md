## Pakistan Price Data: Inflation Analysis
### Summary of the work in Data_Operations notebook (Jan 2024 to Oct 2026)

1. **Overview**
The notebook cleans a monthly price dataset for 51 essential items across 17 Pakistani cities (1,581 rows,
28 columns), then analyses how prices, especially fuel and food, changed from January 2024 to October
2026. Part 2 adds the Sensitive Price Indicator (SPI) files to compare inflation for poorer and richer
households.

2. **Part 1: Data cleaning**
• Dropped the Group column (a batch label: A = 2024, B = 2025, C = 2026) and built a proper Date
column from Year and Month.
• We also trimmed stray spaces in the description and unit columns.
• After that filled 31 missing city prices each for Gujranwala, Sialkot and Lahore, and the missing Khuzdar prices,
with the item's national average price for that month. Thus leaving no empty values remain.
• In the end, we sorted out the data by item and date, checked the row count, types and duplicates, and saved the result as
Data_set_clean.csv.

3. **Fuel prices**
• Petrol Super averaged out to be Rs 265.98 per litre in 2024, Rs 262.03 in 2025 and Rs 335.52 in 2026 (+28.05%
on 2025).
• Hi-Speed Diesel followed the same pattern: Rs 270.37, Rs 270.39 and Rs 352.92 (+30.52% on 2025).
• Prices were almost same across islamabad, Lahore, karachi, Peshawar and Quettta. In this notebook, we have provided
a comparision of the years and the two fuels with bar, line and pie charts.

4. **Peak price rises and city inflation**
• Among the items shown, tomatoes had the largest year-on-year rise (208.5% in July 2026), followed by
onions (131.9% in April 2024). Gas charges have been excluded from the chart because of their extreme
values.
• Median city inflation in 2026 was highest in Lahore (7.24%) and Peshawar (6.40%). Let this be known that these are
equal-weighted item medians, not Official rates.
• Observations turned out to be that the share of items costlier than a year earlier fell from 90.2% in January 2024 to a low of 56.9% in April
2025, and was 70.6% in October 2026.
• Conclusion was that over the whole period, ladies' sandals (about 25.7% a year) and LPG cylinders (20.3%) rose fastest,
while eggs (-15.6%) and garlic (-10.9%) fell most.

5. **Essentials basket and affordability**
A basket of wheat flour, milk, eggs, sugar, ghee and gram pulse (assumed monthly quantities) costs about
Rs 13,106 at October 2026 prices. That is 32.2% of the minimum wage (Rs 40,700) and 31.3% of the
poorest 20%'s average income, against 9.4% for the richest 20%. Milk is about half of the basket cost. The
quantities are assumptions, so this is an illustration only.

6. **Part 2: SPI analysis by income group**
Five SPI files (index levels, year-on-year changes, item changes, item weights and missing weeks) were
loaded. Q1 is the poorest 20% of households and Q5 the richest.
• All groups rose sharply from March 2026, peaking in May to June 2026 (Combined 15.0% in June).
• The poorest group had higher inflation than the richest in only 8 of 24 months. Average inflation was
4.33% for Q1 and 5.10% for Q5. In October 2026 it was 8.62% for Q1 and 12.28% for Q5.
• Fuel and energy added 11.8 points to the combined index in October 2026 (6.5 for Q1). For Q1,
electricity (4.8 points), wheat flour (2.1), onions (2.0) and milk (1.4) contributed most.
• Petrol and electricity weigh much more in the combined basket. Firewood, wheat flour and sugar weigh
more for Q1, and staples are 33.8% of Q1's basket against 22.9% overall.
• The cost of living rose about 17.5% from January 2024 to October 2026 (Q1 14.3%, Q5 17.7%).
• A weighted average of item inflation tracks the published combined index closely (correlation 0.97) but
runs about 1.8 points higher, so it is best used to rank drivers.
• 11 weeks have no report of their own; only 3 of them have an index level available, so some monthly
figures rest on fewer weeks.

7. **Main conclusions**
• Fuel prices jumped about 28% to 30% in 2026 and drove most of the price pressure that year.
• Price rises were widespread: about 70% of items were costlier than a year earlier in October 2026.
• The poor did not face faster price growth than the rich, but the same prices take a far larger share of a
low income (31% of the poorest group's income against 9% for the richest).
• Limitations: item-level figures are equal-weighted and not official inflation; the basket quantities are
assumed; 2026 covers months only up to October; and some weeks are missing from the source data

## "MEASURES TO OVERCOME INFLATION."

**Monetary and fiscal policy**

The central bank can keep interest rates tight enough to anchor inflation expectations, and avoid financing government deficits by printing money. The government can cut wasteful spending, widen the tax base, and reduce reliance on borrowing.

**Fuel and energy (the biggest 2026 driver)**

Diversify energy sources with solar, hydro and domestic gas, to reduce exposure to imported oil. Reduce LPG and gas shortages through better supply planning and reducing losses in the network. Maintain strategic fuel reserves and use price smoothing to soften sudden spikes.

**Food supply (tomatoes, onions, wheat, etc.)**

Improve storage, cold chains and transport to cut spoilage and seasonal spikes. Use strategic grain reserves and timely imports when domestic supply falls short. Crack down on hoarding and price manipulation, and give farmers better seeds, water and market access.

**Protecting low-income households**

Expand targeted cash transfers such as the Benazir Income Support Programme, and subsidies on staples like flour and milk. Index the minimum wage to inflation, since the basket already takes about a third of it. Run utility stores or subsidised food outlets in high-inflation cities.

**Boosting supply and productivity**

Support domestic manufacturing and exports to ease pressure on the currency and reduce dependence on imports. Stabilise the exchange rate, since a weaker rupee makes imported fuel and food costlier.

**For households**

Buy staples in bulk when prices are low, and use cheaper substitutes when items spike. In your data, eggs and garlic fell in price. Reduce fuel use through carpooling, public transport or efficient vehicles, and build an emergency savings buffer.
 