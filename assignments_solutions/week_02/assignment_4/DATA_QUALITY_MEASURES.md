# Question 6: What data quality measures did you observe while cleaning the dataset(s)?

While cleaning the Nigerian market prices - `./data/nigerian_market_prices_assignment.csv` and transactions - `./data/nigerian_market_transactions_assignment.csv` datasets, I observed the following data quality measures:

1. **Missing values**  
   In the prices dataset, the `price` and `date` columns had missing values. In transactions, there were no major missing fields in the sample used. I measured missingness as counts and as a percentage of rows, then handled price by parsing and dropping invalid rows, and date by parsing with `errors='coerce'` and dropping rows that could not be parsed.

2. **Incorrect or inconsistent formats**  
   The `price` column contained mixed formats: currency symbols (₦), commas (e.g. "₦5,770"), empty strings, and sometimes negative numbers. I cleaned by stripping symbols and commas, converting to numeric with `pd.to_numeric(..., errors='coerce')`, and dropping or correcting invalid values (e.g. excluding negative prices for forecasting).

3. **Inconsistent date formats**  
   Dates appeared in multiple formats (e.g. `01-02-2024`, `2024/01/31`, `22/02/2024`). I standardised them using `pd.to_datetime(..., errors='coerce')` and dropped rows where the date could not be parsed.

4. **Invalid or out-of-range numeric values**  
   I checked for negative revenue and negative prices. I clipped negative revenue to zero (or dropped negative prices where they are not meaningful) so that the cleaned data is suitable for forecasting.

5. **Duplicates**  
   I checked for duplicate rows with `.duplicated().sum()` and removed them using `.drop_duplicates()` so that each record is counted once in the merged dataset.

6. **Key consistency for merging**  
   I standardised string keys (e.g. `product` names) with `.str.strip()` and ensured that merge keys (`market_id`, `product`) were aligned between the two datasets before merging, so the join would not create spurious or missing matches.

Overall, the measures I used were: missing value checks, format and type checks, range checks (non-negative where appropriate), duplicate checks, and key standardisation before merge.
