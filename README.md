# Northern Colorado Remodeling Data (NoCo Index)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24655023.svg)](https://doi.org/10.5281/zenodo.24655023)

Open datasets on home remodeling costs, permits, housing stock, incentives, home values and building-material prices for **Fort Collins, Greeley, Loveland and Windsor, Colorado**, published by [NoCo Index](https://nocoindex.com/), an independent publisher of sourced remodeling data. NoCo Index is not a contractor.

Every figure comes from a public source (city fee schedules, county assessor sales, U.S. Census, Bureau of Labor Statistics, FHFA) or from a NoCo Index calculation described in the dataset card and on the [methodology page](https://nocoindex.com/methodology/).

## Datasets

| File | What it contains | Rows | Card |
|---|---|---|---|
| [`data/basement-finishing-costs.csv`](data/basement-finishing-costs.csv) | Basement finishing cost per sq ft by finish level and city, with local labor factor and City permit fee | 12 | [card](datasets/basement-finishing-costs.md) |
| [`data/remodel-costs.csv`](data/remodel-costs.csv) | Bathroom and kitchen remodel cost per sq ft by scope and city | 24 | [card](datasets/remodel-costs.md) |
| [`data/home-feature-values.csv`](data/home-feature-values.csv) | What a finished basement, a bathroom or a recorded remodel adds to sale prices: hedonic estimates from Weld County sales, 2022-2026 | 30 | [card](datasets/home-feature-values.md) |
| [`data/home-values.csv`](data/home-values.csv) | Home value history 1975-2026: FHFA indexes, Census medians and recorded sales for the four cities, their counties, ZIP codes, Colorado and the U.S. | 719 | [card](datasets/home-values.md) |
| [`data/remodel-price-history.csv`](data/remodel-price-history.csv) | U.S. remodeling price history 1913-2025: 33 BLS producer price indexes for materials, construction wages, CPI-U and project cost indexes | 2,477 | [card](datasets/remodel-price-history.md) |
| [`data/housing-stock.csv`](data/housing-stock.csv) | Single-family housing stock from county assessor records (about 104,000 homes): size, year built, basements and their finish, bathrooms, styles, by city | 4 | [card](datasets/housing-stock.md) |
| [`data/remodel-permits.csv`](data/remodel-permits.csv) | Remodel, basement and addition permit counts and declared values, 2018-2026: Loveland, Windsor, Greeley, Fort Collins, Larimer County | 265 | [card](datasets/remodel-permits.md) |
| [`data/remodeling-incentives-2026.csv`](data/remodeling-incentives-2026.csv) | 47 federal, state, utility and local rebates, tax credits and loans for remodeling, with amounts, eligibility, status and source, checked 2026-11-30 | 47 | [card](datasets/remodeling-incentives-2026.md) |
| [`data/store-prices-2026-11.csv`](data/store-prices-2026-11.csv) | Building material prices listed by Home Depot and Lowe's with the Fort Collins store selected (drywall, R-13 insulation, egress window wells, porcelain tile, vinyl plank, base cabinets), November 30, 2026 | 349 | [card](datasets/store-prices-2026-11.md) |

The same files are published on [nocoindex.com/data](https://nocoindex.com/data/), with the pages that explain and chart them.

## License

The NoCo Index compilation, estimates and analyses are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Series from U.S. federal agencies (BLS, Census, FHFA) are U.S. government works. Please credit **NoCo Index Research** and link to the source page.

## How to cite

> NoCo Index Research (2026). *Northern Colorado Remodeling Data* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24655023

Each dataset card has its own citation. GitHub also shows a "Cite this repository" button based on [`CITATION.cff`](CITATION.cff).

## Updates and corrections

Data are checked against official sources; each card lists the source and the date. To report an error or ask about the data: **data@nocoindex.com**. Corrections are noted on the relevant page's change log.
