# Spatial Analysis of Ethnic Partition and Conflict in Africa

Testing whether pre-colonial ethnic partitioning across modern national borders, historical
conflict exposure, and pre-colonial political instability predict contemporary conflict —
using a ~2,500-cell geospatial panel of the African continent and spatially-corrected inference.

**Stack:** Python (`GeoPandas`, `rasterio`, `rasterstats`, `scikit-image`, `SciPy`) for spatial
data construction · Stata (`reghdfe`, `acreg`) for Conley spatially-corrected regressions

## TL;DR

Colonial borders famously split many African ethnic groups across two or more modern states.
I build a fine-grained spatial panel combining ethnic-boundary, conflict, terrain, climate,
and historical data to test whether that partitioning — and the deeper history of conflict
and political instability in a region — still predicts where conflict happens today. The
core results hold up even after country fixed effects and Conley spatial correction:
**partitioned ethnic groups, regions with more historical conflict exposure, and regions
with a more unstable pre-colonial political history all see significantly more conflict today.**

## Research Question

Does the colonial-era partitioning of ethnic homelands across modern borders, and the deeper
historical exposure to conflict and political instability in a region, help explain the
geographic distribution of conflict in Africa today? This combines themes from the ethnic
partition literature (e.g., Michalopoulos & Papaioannou) with a historical-persistence
approach to conflict.

## Data

| Dataset | What it provides |
|---|---|
| Murdock ethnic boundary map (`borders_tribes.shp`) | Pre-colonial ethnic homeland polygons |
| UCDP Georeferenced Event Dataset, v25.1 (`GEDEvent_v25_1.csv`) | Geolocated conflict events and civilian deaths, 1989–2024 |
| Extended Ethnographic Atlas (`Extended_Atlas.xlsx`) | Ethnic-group centroids and pre-colonial political centralization (jurisdictional hierarchy, variable `EA033`) |
| World administrative boundaries (`world-administrative-boundaries.geojson`) | Modern country borders, for classifying ethnic partition status |
| Terrain Ruggedness Index raster (`tri.txt`) | Terrain ruggedness by location |
| CHIRPS precipitation rasters (`chirps-v3.0.{year}.tif`) | Annual rainfall, 1989–2024 |
| Historical friction-cost surface (`HMISea.tif`) | Travel-cost raster used for least-cost-path routing |
| Historical battle locations (`HCED Master Data.xlsx`) | Pre-colonial/colonial-era conflict sites used to build the historical exposure measure |
| Pre-colonial polities (`cliopatria_polities_only.geojson`) | Territorial extent of African polities, 1500–1884, used to build the instability index |

Raw data is not included in this repository (size + licensing) — see
[`data/README.md`](data/README.md) for sourcing details.

## Methodology

1. **Spatial grid** — a 1°×1° grid (2,537 cells after clipping to the continent) is laid over
   Africa as the unit of analysis throughout.
2. **Ethnic fragmentation** — for each cell, a Herfindahl-Hirschman Index (HHI) of ethnic
   homeland area shares is computed (mean HHI = 0.296, i.e. moderate fragmentation on average).
3. **Modern conflict outcomes** — UCDP GED events are joined to cells and aggregated into
   civilian death counts (raw, IHS-transformed for skew, and winsorized at the 99th percentile).
4. **Ethnic partition status** — ethnic homelands are overlaid with modern country borders;
   an ethnicity is classified as "partitioned" if a meaningful share (≥10%) of its territory
   falls outside its main country. Partitioned ethnicities retain 70.2% of their homeland in
   their main country on average.
5. **Historical conflict exposure** — using a historical friction-cost raster and 614 historical
   battle locations, least-cost-path travel time from each grid cell to nearby battles
   (within 500km, 28,619 cell-battle pairs) is computed via cost-accumulation routing, then
   inverted and summed into a per-cell "historical exposure" measure.
6. **Pre-colonial political instability** — using a database of 1,618 pre-colonial African
   polities, each cell's frequency of changes in territorial control between 1500 and 1884
   is computed as an instability index.
7. **Inference** — all final regressions use country fixed effects and Conley spatially-corrected
   standard errors (500km cutoff, Bartlett kernel) to account for spatial autocorrelation across
   neighboring grid cells, since OLS/clustered SEs alone would understate uncertainty here.

## Key Results

All outcome variables are IHS-transformed civilian deaths; standard errors below are
Conley spatially-corrected (cell-level regressions) or clustered by ethnicity (ethnicity-level
regression), with country fixed effects throughout.

| Predictor | Level | Coefficient | Std. Err. | p-value | N |
|---|---|---|---|---|---|
| Ethnic fragmentation (HHI) | grid cell | 1.174 | 0.220 | <0.001 | 2,537 |
| Partitioned ethnicity (vs. not) | ethnicity | 0.994 | 0.199 | <0.001 | 832 |
| Historical conflict exposure (LCP-based) | grid cell | 1.180 | 0.222 | <0.001 | 2,537 |
| Pre-colonial political instability | grid cell | 93.49 | 21.42 | <0.001 | 2,537 |
| Pre-colonial political centralization (EA033) | ethnic homeland | 0.243 | 0.142 | 0.088 | 1,285 |

A separate cell-year rainfall panel (1989–2024, 91,332 observations, cell and year fixed
effects, clustered by cell) shows current-year rainfall is itself a significant predictor of
conflict (p = 0.002), and its effect is significantly *larger* in more ethnically fragmented
cells (rainfall × HHI interaction, p = 0.019) — consistent with climate shocks being more
destabilizing where ethnic competition for resources is already higher.

The headline takeaway: **ethnic partition, historical exposure to conflict, and historical
political instability are all robust, statistically significant predictors of where conflict
happens in Africa today** — even after accounting for country-level confounders and spatial
autocorrelation. Pre-colonial political centralization is, by contrast, only marginally
significant and loses precision once terrain ruggedness is controlled for — a useful negative
result that keeps the headline findings honest rather than overstating the story.

## Repository Structure

```
spatial-conflict-africa/
├── notebooks/
│   └── spatial_conflict_analysis.ipynb   # Grid construction → fragmentation → conflict
│                                           # outcomes → partition status → historical
│                                           # exposure (LCP) → instability index
└── data/
    └── README.md                          # Data sourcing instructions (raw data not included)
```

The final Conley/clustered-SE regressions (Stata) consume the CSV files exported at the end
of each notebook section; add a `stata/` folder with the `.do` file if you want the full
pipeline runnable end-to-end from this repository.

## Reproducing the Analysis

1. Obtain the data per [`data/README.md`](data/README.md) and place it alongside the notebook.
2. `pip install geopandas rasterio rasterstats scikit-image scipy shapely pandas numpy statsmodels pyproj`
3. Run `notebooks/spatial_conflict_analysis.ipynb` top to bottom (the least-cost-path step over
   ~2,300 cells is the slowest part, ≈1.5–2 hours on a laptop).
4. Run the exported CSVs through the Conley/clustered SE regressions in Stata (requires
   `reghdfe` and `acreg`).

## Skills Demonstrated

Raster and vector GIS in Python (spatial joins, zonal statistics, raster clipping and masking),
Voronoi/Thiessen tessellation, least-cost-path / cost-distance routing for a historical
exposure measure, construction of a fragmentation index (HHI) and a custom instability index
from territorial-control data, and spatial econometrics (Conley standard errors, country
fixed effects, clustered inference) to draw causally-cautious conclusions from spatial data.

## Limitations & Possible Extensions

- These are correlational results — partition status, historical exposure, and instability
  are not randomly assigned, so the results should be read as robust associations rather than
  causal estimates; an instrumental-variables or border-discontinuity design (as in the ethnic
  partition literature) would be a natural next step to sharpen identification.
- The sign and significance of the simple HHI–conflict relationship is sensitive to functional
  form (OLS vs. Poisson, winsorized vs. not) before country fixed effects are added — only the
  fixed-effects-and-Conley-corrected specification is treated here as the reliable estimate, and
  that sensitivity is worth flagging explicitly rather than cherry-picking the strongest result.
- The historical exposure measure depends on the choice of friction surface and search radius
  (500km); a sensitivity check across alternative radii and friction surfaces would strengthen
  the result.
