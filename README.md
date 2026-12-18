
# Places of worship: register to OpenStreetMap linkage

R code that links the register of places of worship registered for marriage in England and Wales (GRO) to OpenStreetMap (OSM) and estimates coverage by religious group with deterministic and probabilistic (Fellegi–Sunter) record linkage.

## How to run

1. Set your own working folder in `step00` (the `cands` / `base` lines).
2. Run `analysis_step00-26.R` from top to bottom. Missing packages are installed automatically.
3. Downloads and long computations are saved in the output folder and skipped when their files already exist.
4. To use the archived data instead of fresh downloads, copy the files in `data/` into the output folder before running.

## Data

| Source | Content | Archived file |
|---|---|---|
| GRO (gov.uk) | Places of worship registered for marriage | `data/raw_gro_places_of_worship.ods` |
| OpenStreetMap (Geofabrik extracts) | Places of worship in England and Wales | `data/raw_osm_pow_EW.tsv` |
| OpenStreetMap (Geofabrik extracts) | Named streets and settlements, used for placing register entries | `raw_osm_streets_places_EW.tsv` (release asset) |
| Zenodo record 24136748 | MSOA census tables, local authorities | `data/raw_zenodo_ew_msoa_2021.csv`, `data/raw_zenodo_uk_local_authorities.csv` |
| ONS | MSOA 2021 boundaries | `data/raw_msoa21_bgc.gpkg` |

The OSM extracts change daily; the archived files are the snapshot used in the analysis (2 December 2026). Copy them, together with the `*_complete.txt` files in `data/`, into the output folder so that the code uses them instead of downloading new extracts. One check in `step25` reads the full OSM extract, which is not archived and is downloaded at run time.

## Steps

| Step | Content | Status |
|---|---|---|
| 00 | Setup, packages, helper functions | used |
| 01 | Download sources (Zenodo, GRO register, OSM) | used |
| 02 | Boundaries, spatial join, religion groups | used |
| 03 | Registration areas; merging entries at the same address | used (03d–03e superseded) |
| 04 | Placing entries on the map; first spatial linkage; pilot sample | used |
| 05 | Deterministic linkage | used (05d earlier design) |
| 06 | Entry-level mixed-effects model | 06c used; rest earlier design |
| 07 | Descriptive table and model figure | used (07b earlier design) |
| 08 | Data flow and checks of the deterministic linkage | used (08c, 08h earlier design) |
| 09–10 | Label agreement and sensitivity | earlier design |
| 13 | Probabilistic linkage (Fellegi–Sunter model, EM) | used (13d superseded) |
| 14 | First comparison table | superseded |
| 16 | Assignment, model and chance-matching checks | used |
| 17 | Model selection, cluster bootstrap, main estimates | used |
| 18 | Sensitivity without the religion variable | used |
| 19 | Sensitivity analyses | used (19d superseded) |
| 20 | Diagnostics | used |
| 23 | Further checks of the probabilistic linkage | used |
| 24 | Shared buildings | used |
| 25 | Duplicate OSM objects, chance matching, merged entries | used |
| 26 | OSM objects with a different religion tag | used |

*Earlier design*: an earlier label-based correction that is not used in the reported results; kept for transparency. *Superseded*: replaced by a later step. Step numbers 11, 12, 15, 21 and 22 are not used.

## Citation

Zenodo: https://doi.org/xxx
