# GOG Weather Data

Processed Gogerddan meteorological observations derived from the [Met Office UK Land Surface Observations dataset](https://registry.opendata.aws/met-office-uk-land-observations/).

**Attribution:** British Crown copyright 2024-2025, the Met Office, licensed under CC BY-SA. Derived datasets are distributed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Modifications: minute observations are quality-filtered and aggregated into hourly and daily summaries, including calculated thermal time and frost indices. Timestamps are UTC. Incomplete periods represent observed contributions only; missing observations are not zero. This is an independent derived product, not an official Met Office product.

## Data endpoints

- `stations/gogerddan/weather_hourly.csv`
- `stations/gogerddan/weather_daily.csv`

Only approved open AWS Met Office observations are included. Restricted historical data and private field sensors must not be added to the publication inputs. The endpoints become available after the first successful publication.
