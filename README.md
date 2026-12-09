# Adapt4Model database

National forest management regimes and climate adaptive management options for European forests, defined by national experts in the ForestNavigator project (Horizon Europe, grant agreement 101056875).

The database describes the current management (business as usual, BAU) of the main forest types in 25 European countries and up to four adaptive management (AM) options for the forest types that national experts consider vulnerable to climate change in 19 of them. It was compiled in ForestNavigator Work Package 3 (Deliverable D3.1). The tables served as input to the process based forest models PICUS, 3D-CMCC-FEM and PREBAS. They are also the basis of the carbon assessment of adaptive management in ForestNavigator Deliverable D3.5. The repository also holds the summary outputs of these simulations.

## Contents

```
data/
  bau_management_tables/     one workbook per country, one sheet per BAU management regime
  am_prescriptions/          one workbook per country, one sheet per adaptive option, forest type and elevation zone
  species_share_workbooks/   species composition per forest type, elevation zone and site, with the assigned BAU regimes and AM options
tables/
  am_prescriptions.csv       all adaptive options in one table, parsed from the AM workbooks
  species_codes.tsv          species codes and abbreviations used in all files
  d35/                       how the database was used in Deliverable D3.5
model_outputs/               carbon difference between AM and BAU simulated with PICUS, 3D-CMCC-FEM and PREBAS
```

Each country has one file per type, the latest version supplied by the national experts. File names follow `CC_type.xlsx`, where `CC` is the ISO 3166 country code, for example `AT_bau_management.xlsx`, `AT_am_prescriptions.xlsx` and `AT_species_share.xlsx`.

## Coverage

| Type | Countries |
|---|---|
| BAU management tables | AT, BE, BG, CY, CZ, DE, DK, EE, ES, FI, FR, GR, HR, HU, IE, IT, LT, LV, NL, PL, PT, RO, SE, SI, SK |
| Species share workbooks | the same 25 countries |
| AM prescriptions | AT, BE, BG, CZ, DE, DK, EE, ES, FR, HU, IT, LT, LV, NL, PL, PT, RO, SI, SK |

Finland, Sweden and Norway have no national AM workbooks. Their adaptive options follow the common Nordic template simulated with PREBAS, which shortens the clear cut rotation by 5 to 10 years with fertilisation (AM1), extends it by 25 to 30% with retention trees (AM3) and adds at least 20% broadleaves to each of these regimes (AM2, AM4).

## File types

**BAU management tables.** Each sheet describes one management regime of a forest type, for example `PicAb_CC` (Norway spruce, clear cut) or `QueSp-FagSy-CON_SCSW` (oak, beech and conifers, strip shelterwood). Rows give the parameters of the regime, including species or forest type, site and elevation, management system, the ages and basal area removed at the regeneration, secondary and final cuts, precommercial and commercial thinnings, and regeneration. Columns give the detailed and simplified modelling variants where both exist.

**AM prescriptions.** Each sheet describes one adaptive option for one forest type and elevation zone. The sheet name is `AMn_forestType_zone`, for example `AM1_PicAb-LarDe_2`. The four options combine two objectives with two species strategies.

| Option | Objective | Species |
|---|---|---|
| AM1 | timber production | current species |
| AM2 | timber production | new species or a changed target mixture |
| AM3 | multifunctional (timber, carbon, biodiversity) | current species |
| AM4 | multifunctional (timber, carbon, biodiversity) | new species or a changed target mixture |

Rows give the management system, the target species composition in tenths, the stand age at which the transition starts, regeneration and the intervention schedule.

**Species share workbooks.** Each row is a mapped forest type, coded `CCC_forestType_zones_site`, for example `AUT_BLS01_2-3_0` (Austria, broadleaved type 01, elevation zones 2 to 3, site class 0). Columns give the share of each species in percent, followed by up to three BAU regimes assigned to the row and, in the countries with AM prescriptions, the option assigned for each elevation zone. Elevation zones are 1 (below 800 m), 2 (800 to 1,400 m) and 3 (above 1,400 m). The Nordic countries use management regions instead, with Finland split at 64° N.

## Tables

`tables/am_prescriptions.csv` lists every adaptive option with its country, workbook and sheet, option number, elevation zone, silvicultural system, target composition (text and parsed shares), transformation start age, regeneration type and species, and the number of runs and stands simulated in D3.5.

`tables/d35/` documents how the database entered Deliverable D3.5.

| File | Content |
|---|---|
| `bau_recipes.csv` | BAU regime of every forest type, elevation zone and BAU slot, with its silvicultural system |
| `am_options.csv` | silvicultural systems, share of stands with a species change, start ages and target compositions of each option by country |
| `simulated_units.csv` | every simulated unit (forest type, stratum and BAU regime) with model, mapped area and the options shown |
| `unit_options.csv` | the options defined for each unit and their silvicultural system |

## Model outputs

`model_outputs/` holds the summary results of the simulations in which the BAU regimes and AM options of the database were run on the same stands. The raw outputs of all runs are stored on the IIASA Accelerator platform (https://accelerator.iiasa.ac.at), which needs a user account. PICUS covers 14 countries (AT, BE, BG, CZ, DE, DK, FR, IT, LT, NL, PL, RO, SI, SK), 3D-CMCC-FEM covers 5 (BG, ES, IT, PT, SI) and PREBAS covers 3 (FI, NO, SE).

The compared quantity is Δ. It is the carbon in living trees plus the carbon harvested since the first simulated year under an AM option, minus the same sum under BAU. Both runs share the 1 km stand, the climate and the year. Living tree carbon covers stems, foliage and roots. Harvested carbon is summed without decay. Deadwood and soil carbon are not part of Δ. Units are t C ha⁻¹. PICUS runs from 2000 to 2099, 3D-CMCC-FEM and PREBAS from 2010 to 2099. The runs use the reference climate (`detrended`) and the +2, +3 and +4 °C warming levels (`gwl2`, `gwl3`, `gwl4`). PICUS in Poland has no +2 °C BAU run.

A unit is one forest type, stratum and BAU regime. The stratum is the elevation zone for PICUS and 3D-CMCC-FEM. PREBAS pools the zones and splits Finland at 64° N. Units with fewer than 30 common stands are flagged in `small_set_below_30`. Rows with `folder` set to `IT_coppice_alternative` compare the Italian coppice options with the coppice BAU regime.

| File | Content |
|---|---|
| `delta_summary_all.csv` | one row per unit, option and climate, with Δ in the last year (mean, median, quartiles, share of stands above zero, living tree and harvested parts), Δ in 2060, Δ averaged over 2020 to 2099, the stand replacing cuts of the option and the climate change of the stands in 2070 to 2099 |
| `units_all.csv` | one row per unit, with its stands, the options shown and excluded, mapped area, starting carbon and age classes |
| `stands_all.csv` | every compared stand, with its 1 km cell, longitude, latitude, elevation, zone, forest type and age class |
| `ft_area.csv` | mapped forest area per country, forest type and elevation zone or region |
| `coverage.csv` | per model and country, the BAU regimes, the compared stands and forest types, and the choice of elevation variant |

## Citation

When using the database, please cite

Di Fulvio, F., Lexer, M., Lessa Derci Augustynczik, A., Cienciala, E., Black, K., Pilli, R., Minunno, F. and Matteucci, G. (2023) D3.1 Report and dataset of alternative forest management systems and their featuring in models. ForestNavigator Deliverable D3.1, grant agreement 101056875. 

When using the model outputs, please cite

Nakhavali, A., Lexer, M., Di Fulvio, F., Lessa Derci Augustynczik, A., Havlík, P., Minunno, F., Carter, S., Dalmonech, D., Collalti, A., Vangi, E., Hochhauer, C. and Pucher, C. (2026) D3.5 Spatially explicit mitigation potential from afforestation, restoration, and management in the EU. ForestNavigator Deliverable D3.5, grant agreement 101056875.

## Acknowledgement

This work received funding from the European Union's Horizon Europe research and innovation programme under grant agreement No 101056875 (ForestNavigator, https://doi.org/10.3030/101056875).
