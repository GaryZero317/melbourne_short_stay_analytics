# Melbourne Short-Term Rental Market Analytics

An end-to-end business analytics project examining pricing, availability, host concentration and seasonal patterns in the Melbourne short-term rental market.

The project uses the public **Inside Airbnb Melbourne** snapshot dated **16 September 2026**. It is an independent analytical project and is not affiliated with or endorsed by Airbnb or Inside Airbnb.

## Business questions

1. How do listing prices differ across Melbourne neighbourhoods and room types?
2. How do availability patterns vary by month, day of week and neighbourhood?
3. How concentrated is supply among hosts and multi-listing operators?
4. What relationship exists between price, guest capacity, ratings and review activity?
5. Which market segments appear to offer better value or stronger seasonal demand?

These questions describe associations in the observed snapshot. They do not establish causal effects.

## Data source and licence

The analysis uses the Inside Airbnb Melbourne snapshot dated **16 September 2026**:

- Source page: <https://insideairbnb.com/get-the-data/>
- City page: <https://insideairbnb.com/melbourne/>
- Dataset files: <https://data.insideairbnb.com/australia/vic/melbourne/2026-09-16/>
- Licence: Creative Commons Attribution 4.0 International (CC BY 4.0)
- Licence text: <https://creativecommons.org/licenses/by/4.0/>

Inside Airbnb's public download page states that its publicly downloadable city data are made available under CC BY 4.0. Attribution must credit Inside Airbnb, link to the licence and indicate whether changes were made.

Recommended attribution for reports and visualisations:

> Data source: Inside Airbnb, Melbourne snapshot dated 16 September 2026, licensed under CC BY 4.0. Cleaned tables, metrics, charts and interpretations were created by the project author.

See [data/README.md](data/README.md) for the file inventory, data grain, attribution, limitations and local storage rules.

## Important interpretation limits

- Inside Airbnb data is collected from public listing pages; it is not an Airbnb transaction export.
- `available=false` means a listing-date cannot be booked in the observed data. It does not prove that a guest stayed overnight.
- Inside Airbnb occupancy and revenue fields are estimates rather than verified bookings or audited income.
- Prices are asking or quoted prices, not confirmed transaction values.
- Listings may be removed, duplicated, stale, host-blocked or operated across multiple platforms.
- Findings describe this snapshot and selected scope; they should not be generalised to all Melbourne housing or all short-term rental platforms.

## Planned analysis scope

- Data profiling and quality assessment
- Cleaning and typed data models
- Neighbourhood and room-type pricing comparisons
- Calendar-based availability and seasonality analysis
- Host concentration and multi-listing supply analysis
- Guest-rating, review-activity and capacity analysis
- Business-facing dashboard and evidence-based recommendations

Raw data and bulky intermediate files are intentionally excluded from version control. Reproducible code, SQL, documentation and selected visual outputs will be managed in this repository as the project develops.

## Repository layout

```text
.
├── README.md          Project scope, licence and usage boundaries
├── LICENSE            MIT licence for original project code and documentation
├── data/
│   ├── README.md      Provenance, grain, attribution and handling rules
│   └── ...            Local raw and processed files (ignored by Git)
└── docs/              Analysis documentation added during the project
```

## Data handling

- Keep downloaded raw files in `data/` locally.
- Do not commit raw CSV, compressed CSV or GeoJSON source files.
- Save cleaning rules and metric definitions in code or documentation so results can be reproduced.
- Keep generated figures separate from raw data and document the source table and metric behind each figure.

## Licence

Original project code and documentation are licensed under the [MIT License](LICENSE). The source data is separately licensed by Inside Airbnb under CC BY 4.0; the MIT licence does not replace or override the source dataset's attribution requirements.

## Project status

Week 1 documentation, source provenance and repository hygiene are complete. Data profiling, cleaning, analysis code, dashboards and business findings are being developed by the project author.
