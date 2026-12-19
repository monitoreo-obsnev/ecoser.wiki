# Recipes

A recipe is a YAML file with the model, the study area, the grid and the source of each input. Local files are
relative to the folder of the recipe.

```yaml
model: annual_water_yield          # annual_water_yield, seasonal_water_yield, carbon or crop_production
name: andalucia
area: watersheds.gpkg              # a vector file, or a region of MonitorEO, e.g. {wdpa_id: 389011}
area_source: {basin_id: [2080703400], upstream: true}  # optional: where the area file came from
project: my-project                # Earth Engine project (optional: EE_PROJECT, or the shared account)
crs: EPSG:25830                    # one CRS for every input: InVEST does not mix projections
resolution: 100                    # pixel size in metres
period: ['1991-01-01', '2020-12-31']
inputs:
  precipitation: {collection: IDAHO_EPSCOR/TERRACLIMATE, band: pr, metric: sum, temporal: annual,
                  interannual: mean, unit: mm}
  eto: {collection: IDAHO_EPSCOR/TERRACLIMATE, band: pet, scale: 0.1, metric: sum, temporal: annual,
        interannual: mean, unit: mm}
  lulc: {image: ESA/WorldCover/v200, band: Map, categorical: true}
  pawc: {file: pawc.tif}
  depth_to_root_rest_layer: {file: dtb_mm.tif}
  watersheds: {file: watersheds.gpkg}
tables:
  biophysical: awy_biophysical_worldcover.csv
parameters:
  seasonality_constant: 5
```

| Key | What it is |
|---|---|
| `model` | The model to run (see [Models](Models)). |
| `area` | The study area: a vector file or a region of MonitorEO. The grid covers its rectangle; with a vector file, ecoser sets NoData outside its outline, so the totals of InVEST count only the area. |
| `area_source` | Optional: where the area file came from (a region of MonitorEO, `{file: ...}` or `{bbox: [...]}`), as the app writes it with the study area, to make the file again. ecoser does not read it. |
| `project` | The Earth Engine project. Without it, `EE_PROJECT`, and without both, the shared account of MonitorEO. |
| `crs`, `resolution` | The grid of every input (metres). All rasters are downloaded or resampled to it. |
| `period`, `season` | The default period of the Earth Engine inputs with dates. |
| `inputs` | Each input of the model: `{file: ...}` for a local file, or a variable of a recipe of MonitorEO (a variable of its catalog, or any collection or image by its ID, with `band`, `metric`, `temporal`, `interannual`, `scale`, `unit`...). |
| `tables` | The parameter tables of the model: a file of `src/ecoser/tablas/` or a path. |
| `parameters` | The scalar parameters of the model, each with its unit. |
| `validation` | The observations to check the results against (in progress). |

## From the parameters of InVEST Workbench

A parameter set saved by InVEST Workbench (*File > Save as > Parameters only*, `.invest.json`, or the `.invs.json` of
older versions) of Carbon, Annual Water Yield, Seasonal Water Yield or Crop Production (percentile) becomes a recipe:
in the app, *Projects > Or import the parameters of InVEST Workbench* (a new project); on the command line,
`ecoser import parameters.invest.json recipe.yaml` (it does not overwrite a file).

- Each file, table and parameter of the parameter set goes to its input, table or parameter of the recipe (`{file:
  ...}` for the files, with their paths as the parameter set gives them, made absolute against its folder).
- The study area (`area`) is the vector of the model: the watersheds of Annual Water Yield, the AOI of Seasonal Water
  Yield or the polygons of Crop Production. Carbon has none: set it in the step *Study area and period*.
- `crs` and `resolution` are those of the land cover, if it is projected in metres with an EPSG code; otherwise set
  them in that step.
- What ecoser does not compute is left out: valuation (Carbon, Annual Water Yield), water demand, a local recharge,
  climate zones or a monthly alpha of your own (Seasonal Water Yield). The args of older versions of InVEST are read
  where they map to the current ones (`lulc_cur_path`, `lulc_fut_path`, the model `hydropower_water_yield`); folders
  of monthly rasters (`precip_dir`, `et0_dir`) and `model_data_path` are left out with a note of what to give instead.

The notes of the import (what was left out, the files that are not on the computer) are at the top of the recipe.
Then complete it, or change any input to the data of MonitorEO, in the step *Recipe*. A parameter set saved by the
Workbench on another computer has the paths of that one: upload the files in the step *Recipe*.

## Land cover and other maps of classes

An input that holds class codes (land cover, crops, soil groups) needs `categorical: true`. MonitorEO then never
interpolates nor averages its codes: nearest neighbour, and on pixels more than twice as big as those of the map the
majority class (mode). Without it, `ecoser check` reports the input. ecoser writes these inputs as integer GeoTIFFs,
which InVEST requires.

## Units

Every input has its unit in [UDUNITS](https://docs.unidata.ucar.edu/udunits/current/) (`mm`, `1`...), the one the
model expects: for instance, the precipitation and the reference evapotranspiration of Annual Water Yield are mean
annual totals in mm (`metric: sum, temporal: annual, interannual: mean`).

## Monthly inputs

Seasonal Water Yield reads twelve rasters of precipitation and twelve of ET0. Give each as one input, with
`metric: sum, temporal: annual, interannual: mean` and no `season`: ecoser asks monitoreo for the mean total of each
calendar month over the `period` (see [Models](Models#seasonal-water-yield) and `src/ecoser/recipes/andalucia_swy.yaml`).

