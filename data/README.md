# Data Sources

Raw data is not included in this repository (size + licensing). To reproduce the analysis,
place the following files in this folder:

| File | Source |
|---|---|
| `borders_tribes.shp` (+ associated `.dbf`/`.shx`/`.prj`) | Murdock (1959) ethnic boundary map for Africa, digitized version (e.g. via Nathan Nunn's data page or GREG/Murdock shapefile distributions) |
| `GEDEvent_v25_1.csv` | UCDP Georeferenced Event Dataset, version 25.1 — https://ucdp.uu.se/downloads/ |
| `Extended_Atlas.xlsx` | Extended Ethnographic Atlas (Murdock), with `EA033` (jurisdictional hierarchy beyond local community), `Lat`/`Long`, and `pref_name_for_society` columns |
| `world-administrative-boundaries.geojson` | Modern country boundaries (e.g. Natural Earth or UN OCHA administrative boundaries) |
| `tri.txt` | Terrain Ruggedness Index raster, global coverage |
| `chirps-v3.0.{YYYY}.tif` (1989–2024) | CHIRPS annual precipitation rasters — https://www.chc.ucsb.edu/data/chirps |
| `HMISea.tif` | Historical friction/travel-cost raster used for least-cost-path routing |
| `HCED Master Data.xlsx` | Historical Conflict Event Database — pre-colonial/colonial battle locations with `Latitude`/`Longitude` |
| `cliopatria_polities_only.geojson` | Cliopatria pre-colonial polities dataset, with polity `Name` and start/end year fields |

Several of these are large (the CHIRPS raster stack in particular) — consider a `data/` entry
in `.gitignore` and downloading them locally rather than committing them to the repository.
