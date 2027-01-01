# Northern Colorado Remodeling Data (NoCo Index)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24655023.svg)](https://doi.org/10.5281/zenodo.24655023)

Open datasets on home remodeling costs, permits, housing stock, incentives, home values and building-material prices for **Fort Collins, Greeley, Loveland and Windsor, Colorado**, published by [NoCo Index](https://nocoindex.com/), an independent publisher of sourced remodeling data. NoCo Index is not a contractor.

Every figure comes from a public source (city fee schedules, county assessor sales, U.S. Census, Bureau of Labor Statistics, FHFA) or from a NoCo Index calculation described in the dataset card and on the [methodology page](https://nocoindex.com/methodology/).

## Datasets

| File | What it contains | Rows | Card | Page on nocoindex.com |
|---|---|---|---|---|
| [`data/basement-finishing-costs.csv`](data/basement-finishing-costs.csv) | Basement finishing cost per sq ft by finish level and city, with local labor factor and City permit fee | 12 | [card](datasets/basement-finishing-costs.md) | [Fort Collins](https://nocoindex.com/fort-collins/basement-finishing/cost/), [Greeley](https://nocoindex.com/greeley/basement-finishing/cost/), [Loveland](https://nocoindex.com/loveland/basement-finishing/cost/), [Windsor](https://nocoindex.com/windsor/basement-finishing/cost/) |
| [`data/remodel-costs.csv`](data/remodel-costs.csv) | Bathroom and kitchen remodel cost per sq ft by scope and city | 24 | [card](datasets/remodel-costs.md) | [Fort Collins bathroom](https://nocoindex.com/fort-collins/bathroom-remodel-cost/), [Fort Collins kitchen](https://nocoindex.com/fort-collins/kitchen-remodel-cost/), [Greeley bathroom](https://nocoindex.com/greeley/bathroom-remodel-cost/), [Greeley kitchen](https://nocoindex.com/greeley/kitchen-remodel-cost/) |
| [`data/home-feature-values.csv`](data/home-feature-values.csv) | What a finished basement, a bathroom or a recorded remodel adds to sale prices: hedonic estimates from Weld County sales, 2022-2026 | 30 | [card](datasets/home-feature-values.md) | [finished basement value](https://nocoindex.com/guides/finished-basement-value/), [home value calculator](https://nocoindex.com/home-value-calculator/) |
| [`data/home-values.csv`](data/home-values.csv) | Home value history 1975-2026: FHFA indexes, Census medians and recorded sales for the four cities, their counties, ZIP codes, Colorado and the U.S. | 781 | [card](datasets/home-values.md) | [home values since 1975](https://nocoindex.com/home-values/) |
| [`data/remodel-price-history.csv`](data/remodel-price-history.csv) | U.S. remodeling price history 1913-2025: 33 BLS producer price indexes for materials, construction wages, CPI-U and project cost indexes | 2,477 | [card](datasets/remodel-price-history.md) | [remodeling cost history](https://nocoindex.com/remodeling-cost-history/) |
| [`data/housing-stock.csv`](data/housing-stock.csv) | Single-family housing stock from county assessor records (about 104,000 homes): size, year built, basements and their finish, bathrooms, styles, by city | 4 | [card](datasets/housing-stock.md) | [home age by town](https://nocoindex.com/home-age/), [2026 data report](https://nocoindex.com/reports/northern-colorado-remodeling-2026/) |
| [`data/remodel-permits.csv`](data/remodel-permits.csv) | Remodel, basement and addition permit counts and declared values, 2018-2026: Loveland, Windsor, Greeley, Fort Collins, Larimer County | 265 | [card](datasets/remodel-permits.md) | [Larimer County permits](https://nocoindex.com/guides/larimer-county-building-permits/), [Fort Collins permits](https://nocoindex.com/fort-collins/building-permits/) |
| [`data/remodeling-incentives-2026.csv`](data/remodeling-incentives-2026.csv) | 47 federal, state, utility and local rebates, tax credits and loans for remodeling, with amounts, eligibility, status and source, checked 2026-11-30 | 47 | [card](datasets/remodeling-incentives-2026.md) | [rebates and credits](https://nocoindex.com/guides/remodeling-rebates-colorado/) |
| [`data/store-prices-2026-11.csv`](data/store-prices-2026-11.csv) | Building material prices listed by Home Depot and Lowe's with the Fort Collins store selected (drywall, R-13 insulation, egress window wells, porcelain tile, vinyl plank, base cabinets), November 30, 2026 | 349 | [card](datasets/store-prices-2026-11.md) | [material costs](https://nocoindex.com/costs/) |
| [`data/fc-contractor-licenses.csv`](data/fc-contractor-licenses.csv) | Active City of Fort Collins contractor licenses by type on December 31, 2026, companies, where the license holders are based and how many expire in 2027, from the City's full roster (public records request PRR-1052-2026; counts only) | 12 | [card](datasets/fc-contractor-licenses.md) | [Colorado contractor license guide](https://nocoindex.com/guides/colorado-contractor-license/#fort-collins-roster) |
| [`data/fc-current-permits.csv`](data/fc-current-permits.csv) | Current Fort Collins residential remodel and addition permits by type of work (bathroom, kitchen, windows and doors, basement, roof, solar and more), status and homeowner affidavits, from the City's public permit layer (counts only) | 36 | [card](datasets/fc-current-permits.md) | [Fort Collins building permits](https://nocoindex.com/fort-collins/building-permits/#what-people-permit) |

The same files are published on [nocoindex.com/data](https://nocoindex.com/data/), with the pages that explain and chart them.

## License

The NoCo Index compilation, estimates and analyses are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Series from U.S. federal agencies (BLS, Census, FHFA) are U.S. government works. Please credit **NoCo Index Research** and link to the source page.

## How to cite

> NoCo Index Research (2026). *Northern Colorado Remodeling Data* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24655023

Each dataset card has its own citation. GitHub also shows a "Cite this repository" button based on [`CITATION.cff`](CITATION.cff).

## Updates and corrections

Data are checked against official sources; each card lists the source and the date. To report an error or ask about the data: **data@nocoindex.com**. Corrections are noted on the relevant page's change log.
