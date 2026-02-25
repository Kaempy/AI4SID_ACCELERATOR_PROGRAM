# Assignment 1: Currency Converter

Converts between **five major currencies**: USD, EUR, GBP, JPY, CHF.

---

Open and run **`currency_converter.ipynb`** in order:

1. **Step 1** — Define the five currencies and their rates (list and dictionary).
2. **Step 2** — A simple `convert()` function (amount → USD → target currency).
3. **Step 3** — Get input from the user, validate it, and print the result with an f-string.

---

## Running the notebook

```bash
jupyter notebook AI4SID_ACCELERATOR_PROGRAM/assignments_solutions/week_01/assignment_1/currency_converter.ipynb
```

---

## Notes

- **Currencies:** USD, EUR, GBP, JPY, CHF.
- **Validation:** Amount must be a number (try/except) and not negative; currency codes must be in the list (after `.upper()`).
- **Rates:** Stored in `rate_to_usd`; update for real rates or use an API.
