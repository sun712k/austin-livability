# Austin Apartment Livability: Geospatial Scoring

A livability score from 0 to 100 for 4,369 apartment buildings in Austin, Texas, built from open data to help home seekers compare locations that suit their lifestyle.

![Livability score of each apartment building in Austin](images/score_map.png)

## Key findings

- Scores run from 28 to 86, with a median of 53.
- **Rosewood (71.4), West Austin (70.7) and Bouldin Creek (70.2)** have the highest average scores among the 43 neighborhoods with at least 20 apartment buildings.
- The ranking is fairly robust to the weights: with all six themes weighted equally, the building order still correlates 0.91 (Spearman) with the original.

![Top 10 Austin neighborhoods by mean livability score](images/top_neighborhoods.png)

## How the score works

Ten factors are grouped into six weighted themes. Each factor is converted to a 0–1 sub-score, and distances and drive times follow the road network.

| Theme | Weight | What it measures |
|---|---|---|
| Safety | 0.29 | Weighted crimes per km² in the building's census block group (violent ×2, property ×1) |
| Groceries | 0.20 | Big-chain supermarkets within 3 miles; drive time to H Mart |
| Food and coffee | 0.17 | Cafes within 1.5 miles; restaurants within 3 miles (Thai and Korean count as 5) |
| Shopping and hobbies | 0.14 | Drive time to the nearest mall, shopping street or discount store, and to the Asmbly makerspace |
| Health and fitness | 0.10 | Clinics, hospitals, gyms and public pools within 3 miles |
| Getting around | 0.10 | Drive time to the airport and to downtown |

## Limitations

- **No ratings or prices.** OpenStreetMap has neither, so all cafes and restaurants are counted. The notebook includes an optional Google Places filter that was not applied to these results.
- **No construction year.** Only 22 of the 4,369 buildings record one, so building age is not scored.
- **Crime is known only by area.** Buildings in the same census block group share one safety value.
- **Drive times ignore traffic**, and OpenStreetMap may miss some buildings and amenities.
- **Weights reflect one set of priorities**, such as H Mart and makerspace access. Other home seekers may weigh these differently.

## Files

| File | Contents |
|---|---|
| [`livability.ipynb`](livability.ipynb) | Full analysis, from data download to scoring and validation |
| [`output/austin_livability_report.docx`](output/austin_livability_report.docx) | Short report on the method and results |
| [`output/austin_apartments_livability.gpkg`](output/austin_apartments_livability.gpkg) | Scored buildings, amenities and city boundary |
| [`output/austin_top_neighborhoods.gpkg`](output/austin_top_neighborhoods.gpkg) | Top 10 neighborhoods |

To run the notebook, install the packages with `pip install -r requirements.txt`. The first run downloads the source data. OpenStreetMap changes over time, so a new run may give slightly different results.

## Data sources

- [OpenStreetMap](https://www.openstreetmap.org/copyright): buildings, amenities and roads, © OpenStreetMap contributors, available under the [Open Database License](https://opendatacommons.org/licenses/odbl/)
- [City of Austin Open Data](https://data.austintexas.gov/): APD Crime Reports (November 2024 – October 2026) and Neighborhood Reporting Areas
- [US Census Bureau](https://www.census.gov/): TIGER 2020 block groups
