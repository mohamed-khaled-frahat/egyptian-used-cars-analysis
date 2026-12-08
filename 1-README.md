# Egyptian Used-Car Market Analysis

One dataset, four stages: clean it in Excel, load it into PostgreSQL, build a dashboard,
then write what it actually says.

14,117 used-car listings from Egypt after cleaning (16,093 raw). Prices are asking prices in EGP.

| Stage | What it covers | Deliverable |
| ----- | -------------- | ----------- |
| 1 | Excel & Power Query: cleaning, derived fields, PivotTables | clean table, 5 PivotTables |
| 2 | PostgreSQL: schema design, loading, 10 business questions | `sql/queries.sql` |
| 3 | Excel dashboard: KPI cards, charts, slicers | `dashboard.png` |
| 4 | One-page insight report | `insights.md` |

Tick the boxes as you finish each stage, before you publish:

- [ ] Stage 1 - Excel & Power Query
- [ ] Stage 2 - PostgreSQL
- [ ] Stage 3 - Dashboard
- [ ] Stage 4 - Written report

## About the data

Source: a public snapshot of [hatla2ee.com](https://www.hatla2ee.com) used-car listings taken on
24 August 2026, published in an open repository
([Used_Car_Egypt_ODC](https://github.com/MohammedAhmed-01/Used_Car_Egypt_ODC)).

The listings belong to the marketplace and to the people who posted them. So this repo does not
contain the raw data, and it publishes no listing URLs. The CSV and the workbook stay on my
machine. What is here instead:

- the cleaning steps, written so they can be repeated in about 40 minutes
- the aggregate results, and the dashboard screenshot
- a 50-row synthetic sample (`sample_synthetic.csv`) with the same columns as the cleaned table,
  invented values, to show the schema. It is not real market data.

## Repo contents

```
README.md
dashboard.png
insights.md
sample_synthetic.csv
sql/queries.sql
screenshots/          # Power Query steps, pivots, ERD, query results
```

## Stage 1 - Excel & Power Query

Raw file: 16,093 listings, 12 columns: `id, brand, model, title, year, km, transmission,
fuel_type, body_type, price, city, listing_url`.

Cleaning, in this order:

1. Imported as text, then typed `id`, `year`, `km` and `price` as whole numbers.
2. Removed type errors - 1 row had text in `year`. 16,092 rows left.
3. Kept year 1990-2026 (-1,022 rows).
4. Kept price between 50,000 and 10,000,000 EGP (-148). The file contained a 3.2 billion EGP listing.
5. Kept `km` <= 500,000 (-86). The file contained a 999,999,999 km listing.
6. Removed rows with no brand (-56).
7. Removed duplicates on brand + model + year + km + price (-663).

Result: **14,117 rows**.

Columns added in Power Query:

- `car_age` = 2026 - year
- `price_band` = Under 500k / 500k-1M / 1M-2M / 2M+
- `area` and `governorate`, split from a single "area, governorate" text column. 1,343 listings
  had no city at all and are kept with `governorate = Unknown` rather than dropped.

Output: one clean table plus five PivotTables (brand, year, governorate, body type, transmission).

## Stage 2 - PostgreSQL

Schema: three lookup tables and one fact table.

| Table | Columns |
| ----- | ------- |
| `brands` | `brand_id` PK, `brand_name` |
| `governorates` | `governorate_id` PK, `governorate_name` |
| `body_types` | `body_type_id` PK, `body_type_name` |
| `cars` | `car_id` PK, `brand_id` FK, `model`, `year`, `km`, `transmission`, `fuel_type`, `body_type_id` FK, `price_egp`, `governorate_id` FK, `area`, `car_age`, `price_band` |

The CSV is loaded into a staging table as text, then `INSERT ... SELECT DISTINCT` fills the three
lookups and one JOIN-based `INSERT` fills `cars`. Ten questions in `sql/queries.sql`:

1. Listings and average price per brand (top 10 by listings)
2. Average price per governorate, minimum 200 listings (HAVING)
3. Body-type share of listings (SUM() OVER ())
4. Automatic vs manual: count, average price, gap
5. Average price by car-age band (CASE)
6. Depreciation curve with LAG()
7. Brand ranking inside each body type (RANK() OVER (PARTITION BY))
8. Brands priced above the market average (CTE)
9. Electric/hybrid vs petrol in the five biggest governorates
10. Most expensive listing per governorate (ROW_NUMBER())

## Stage 3 - Dashboard

One page: four KPI cards (listings, median price, average price, automatic share), four charts
(listings by brand, average price by car age, listings by governorate, body-type share) and two
slicers (governorate, transmission) connected to all four PivotTables.

Field names match the SQL schema, so the page can be rebuilt in Power BI without redoing the logic.

## Stage 4 - What the data says

One-page summary: `insights.md` (added when stage 4 is done)

_(TODO: replace each line below with your own finding, with the number in it.)_

- The median asking price is `[X]` EGP against an average of `[Y]` EGP, so the average is pulled
  up by a small number of expensive listings.
- `[P]%` of listings are `[brand / body type]`, at an average of `[X]` EGP.
- Average price falls from `[X]` EGP at age `[a]` to `[Y]` EGP at age `[b]`.
- `[Cairo / Giza]` holds `[P]%` of all listings.

## Limitations

- Asking prices, not sold prices. A listing is not evidence that a car sold at that price.
- One snapshot (24 August 2026). There is no time series here, so nothing in this repo says
  whether prices are rising or falling.
- 1,343 listings (9.5%) had no city and are kept as `Unknown`.
- 148 listings above 10M EGP and 110 above 500,000 km were removed as implausible.
- The odometer is self-reported by the seller.
- Listings are what sellers chose to post, not a random sample of all cars in Egypt.

## What I would do next

- Take a second snapshot in three months and compare the same models.
- Find a source with actual sold prices.
- Try a simple model that predicts price from age, km and brand.

## Tools

Excel 2019+ (Power Query, PivotTables), PostgreSQL 17 with pgAdmin.
