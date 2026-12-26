# Data Provenance and Handling

## Dataset identity

| Field | Value |
| --- | --- |
| Dataset | Inside Airbnb — Melbourne, Victoria, Australia |
| Snapshot date | 16 September 2026 |
| Local retrieval date | 27 December 2026 (Asia/Shanghai) |
| Provider | Inside Airbnb |
| Source page | <https://insideairbnb.com/get-the-data/> |
| City page | <https://insideairbnb.com/melbourne/> |
| Snapshot base URL | <https://data.insideairbnb.com/australia/vic/melbourne/2026-09-16/> |
| Licence | Creative Commons Attribution 4.0 International (CC BY 4.0) |
| Licence URL | <https://creativecommons.org/licenses/by/4.0/> |

Inside Airbnb describes its public city datasets as quarterly snapshots covering approximately the last 12 months and states that the publicly downloadable datasets are available under CC BY 4.0. The official source page and its data-policy page remain the authoritative reference if terms or files change.

## Downloaded source files

The local `data/` directory contains the following source files. They are kept locally for analysis and are excluded from Git.

| File | Data grain (one row represents) | Intended use |
| --- | --- | --- |
| `listings.csv.gz` | One current listing | Detailed listing, host, price, room type, capacity, rating, availability summary and platform-estimate attributes |
| `calendar.csv.gz` | One listing on one date | Daily availability and minimum/maximum-night constraints |
| `reviews.csv.gz` | One review | Review history, reviewer identifiers and comment text |
| `listings-summary.csv` | One listing, reduced field set | Quick visual checks and comparison with Inside Airbnb city visualisations; not a substitute for the detailed listing table |
| `neighbourhoods.csv` | One neighbourhood | Neighbourhood name lookup |
| `neighbourhoods.geojson` | One neighbourhood polygon feature | Geographic boundary mapping |

The `.csv.gz` files are standard CSV files compressed with gzip. Uncompressed local `.csv` copies may exist for analysis but do not change the source provenance. If a decompressed file is edited, it must be saved separately as a processed dataset rather than modifying the raw source.

## Collection method and scope

The files are public snapshot data published by Inside Airbnb. They are not provided through an official Airbnb API or an Airbnb transaction export.

The data is assembled from publicly visible listing information and calendars at the snapshot time. Listings may be inactive, removed, duplicated, stale, restricted by minimum-stay rules, blocked by hosts or operated across other channels. Calendar, review and listing coverage therefore require explicit validation before joins.

## Attribution and modifications

When sharing analysis, dashboards, screenshots or written findings, include:

> Data source: Inside Airbnb, Melbourne snapshot dated 16 September 2026, licensed under CC BY 4.0. Cleaned tables, metrics, charts and interpretations were created by the project author.

If a figure or result uses modified data, state the modification in the accompanying caption or methodology, for example:

> Based on Inside Airbnb Melbourne data (16 September 2026), CC BY 4.0. Prices were parsed to numeric values; invalid and missing values were excluded according to the documented cleaning rules.

CC BY 4.0 permits sharing and adaptation, including commercial use, provided appropriate credit is given, a link to the licence is included and changes are indicated. Attribution does not imply that Inside Airbnb endorses this project.

## Metric interpretation rules

- `available=false` means the listing-date was not bookable in the observed platform data. It is not proof of a completed booking or overnight stay.
- Calendar unavailable days may reflect reservations, host-blocked dates, maintenance, owner use, minimum-stay settings, other sales channels or unpublished future inventory.
- Inside Airbnb `estimated_occupancy_l365d` and `estimated_revenue_l365d` fields are model estimates. They must be labelled as estimates and must not be described as actual bookings, audited occupancy, confirmed guest counts or verified income.
- Listing prices are advertised or quoted prices, not confirmed transaction prices. Price definitions, currency parsing, outliers and late fees require documented cleaning decisions.
- Review counts measure review activity, not total guests or completed bookings. Not every stay produces a review.
- Relationships observed in this snapshot are associations and should not be presented as causal effects.
- Missing data must not be silently converted to zero.

## Local storage and version-control policy

- Raw source files remain unchanged in `data/`.
- Cleaned outputs, if created, belong in a separate processed-data location and must be reproducible from code and documented rules.
- Raw and decompressed CSV/GeoJSON data are ignored by `.gitignore` because they are large and can be re-downloaded from the versioned source.
- Small code, SQL, notebooks, documentation and selected figure outputs may be committed.
- Do not commit credentials, private API keys or personal information unrelated to the public dataset.

## Reproducibility checklist

1. Record the snapshot date and official source URL in reports and code.
2. Record the local retrieval date when files are downloaded.
3. Keep raw files immutable; save cleaning transformations as code and processed outputs.
4. Validate row counts, field definitions, missingness, duplicates and table relationships before analysis.
5. Document metric definitions, filters and exclusions next to the code that creates each result.
6. Cite Inside Airbnb and CC BY 4.0 wherever data-derived results are published.
