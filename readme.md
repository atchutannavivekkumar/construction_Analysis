# Construction Expense Analysis — Three-Site Ledger

Statistical analysis of construction expense ledgers across three project sites:
**Musarambagh**, **Silicon Meadows**, and **Uppal**. The project cleans three raw
expense exports, merges them into a single dataset, and analyzes where money is
spent — by category, by site, by partner, by payment mode, and over time.

## Background

Each site is run with the help of cost partners who pay for expenses on the
project's behalf, while the owner provides funding (money-in). The goal of this
analysis is to understand the cost structure of each project, compare the three
sites on a like-for-like basis, and surface where money goes so the business can
control spend and identify the highest-value categories to negotiate on.

### Cost partners per site

| Site         | Partner 1 | Partner 2 | Partner 3 |
|--------------|-----------|-----------|-----------|
| Musarambagh  | GK        | Manoj     | Durga     |
| Silicon      | GK        | Manoj     | Durga     |
| Uppal        | GK        | RK        | Durga     |

> Note: Manoj (Musarambagh, Silicon) and RK (Uppal) occupy the same "Partner 2"
> role. They are treated as the same slot when pooling across sites.

## Project Structure

```
.
├── dataset/
│   ├── musarambagh.csv                          # raw export
│   ├── silicon.csv                              # raw export
│   ├── uppal.csv                                # raw export
│   ├── musarambagh_Site_cleaned_dataset.csv     # cleaned
│   ├── silicon_Meadows_Site_cleaned_dataset.csv # cleaned
│   └── uppal_site_cleaned_dataset.csv           # cleaned
├── Sourcecode.ipynb                             # analysis notebook
└── README.md
```

## Data

### Raw files

The three raw CSVs are exports from a site-tracking app. They share most columns
but are not identical — Silicon has an extra leading `index` column, Uppal uses
`rk cost` where the others use `Manoj cost`, and each file carries many running-
total / calculated columns that are not raw transaction data. The **first data
row** of each raw file is an opening-balance summary row, not a real transaction.

### Cleaned files

After cleaning, each file is reduced to the columns actually needed for analysis:

| Column          | Meaning                                                     |
|-----------------|-------------------------------------------------------------|
| `Title`         | Expense category (e.g. steel, cement, hardware and tools)   |
| `Date and time` | Transaction timestamp (ISO format)                          |
| `gk_Entries`    | Amount paid by partner GK                                   |
| `manoj_Entries` / `rk_Entries` | Amount paid by Partner 2 (Manoj or RK)       |
| `durga_Entries` | Amount paid by partner Durga                                |
| `owners_Money` / `owner_Money` | Owner funding (money-in) — kept separate     |
| `Mode of payment` | Cash, Transfer, Phone pe, etc.                            |
| `Payment done to` | Vendor / person paid (where recorded)                     |
| `Entry done by` | Email of the person who logged the entry                    |

> The owner-payment column name differs between files (`owners_Money` in
> Musarambagh vs `owner_Money` in Uppal). Silicon's owner-funding column was not
> retained in its cleaned file.

## Key Data Rules

These rules are critical to getting correct results:

1. **A blank in a partner cost column means "that partner did not pay" — not
   missing data.** Blanks are treated as `0` when summing, never dropped.
2. **Owner payments are money-in (funding), not expenses.** They are kept in a
   separate column and never mixed into expenditure totals.
3. **The first data row of each raw file is an opening-balance summary** and is
   dropped during cleaning.
4. A single unified **`Amount`** column is built per transaction as the sum of
   the three partner cost columns (`gk_Entries + manoj/rk_Entries +
   durga_Entries`), treating blanks as 0. Almost all analysis runs off `Amount`.

## Cleaning Pipeline

For each site:

1. Load the raw CSV.
2. Drop running-total and calculated columns (`Gk's sum`, `total expenditure`,
   `new durga …`, `image`, edit-history columns, etc.).
3. Drop the `index` column (Silicon only) and any `Unnamed:` columns.
4. Drop the opening-balance first row.
5. Rename partner cost columns to consistent names (`gk_Entries`,
   `manoj_Entries` / `rk_Entries`, `durga_Entries`) and the owner column.
6. Check nulls and duplicates.
7. Save the cleaned CSV.

## Analysis

The notebook then merges the three cleaned files (`pd.concat`, a vertical stack
of transactions) and runs:

- **Spend by category** — total and percentage spend per `Title`, per site, via
  a pivot table; top-category comparison across the three sites.
- **Carry-over exclusion** — "old app" / "uppal old app" migration rows are
  filtered out of the category analysis (they are opening balances, not a
  spending category).
- **Monthly time series** — spend resampled by month (`resample('ME')`),
  overall and broken out per site, to show the cash-flow curve.
- **Money-in vs money-out** — owner funding compared against expenditure per
  site.
- **Descriptive statistics** — count, mean, median, quartiles, and spread of
  transaction amounts per site, plus a box plot of the distribution.

### Reading the results

Construction spend is heavily **right-skewed**: most transactions are small
(hardware, tiffins, minor labour) with a few very large material/labour
payments. For this reason the **median** is more representative of a typical
expense than the mean, and the large outliers in the box plots are the
high-value payments (steel, tiles, major labour) where rate negotiation and
double-payment checks have the most impact.

## Known Limitations

- **Silicon funding is missing** — the owner-funding column was dropped during
  Silicon's cleaning, so Silicon shows ₹0 money-in. This is a data gap, not a
  real absence of funding. To fix, retain Silicon's owner column during cleaning.
- **Owner funding may include opening balances** — some funding figures may
  carry an opening balance rather than only per-transaction amounts, which can
  inflate the apparent surplus. Verify before drawing conclusions about
  surplus/deficit per site.
- **No revenue / contract value** — this is cost-side analysis only. Profit per
  project cannot be computed without each site's contract or budget value.

## Requirements

- Python 3 (Anaconda `base` environment)
- pandas
- numpy
- matplotlib

```bash
pip install pandas numpy matplotlib
```

## Usage

1. Place the raw CSVs in `dataset/`.
2. Open `Sourcecode.ipynb` in Jupyter / VS Code.
3. Run the cells top to bottom. If state gets tangled (a common Jupyter pitfall
   when cells are run out of order), use **Kernel → Restart Kernel and Run All
   Cells** to re-run everything cleanly from the top.