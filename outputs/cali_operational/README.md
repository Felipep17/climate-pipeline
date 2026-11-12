# Evidencias — ejercicio en tiempo real de Cali (fuentes diarias seleccionadas, tres resoluciones)

Periodo: **2015-01-01 → 2026-11-11** (de `run.start_date` a hoy). Generado por `examples/cali_operational/run_pipeline.sh` (o `.ps1`). Las fuentes se descargan en su grilla nativa y Gold se genera en cada resolución pedida (**1 km, 2 km y 5 km**) directamente desde esos datos. Cada partición diaria y semanal trae **todas** las variables seleccionadas: NA donde la fuente aún no publicó.

## Tablas Gold por grilla

| grid | resolution_m | shape (h×w) | cells_in_aoi | daily_rows | epiweekly_rows | first_day | last_day | daily_columns | static_columns |
|---|---|---|---|---|---|---|---|---|---|
| 1km | 1000.0 | 20×15 | 160 | 693280 | 99200 | 2015-01-01 | 2026-11-11 | 69 | 24 |
| 2km | 2000.0 | 10×8 | 50 | 216650 | 31000 | 2015-01-01 | 2026-11-11 | 69 | 24 |
| 5km | 5000.0 | 5×4 | 13 | 56329 | 8060 | 2015-01-01 | 2026-11-11 | 69 | 24 |

Rutas: `data/gold/<grilla>/parquet/{daily,epiweekly,static}/` (y las mismas tablas en PostgreSQL con `climate-pipeline db import-lake` o `sync`).

## Consistencia entre escalas

Cada grilla se calcula directamente desde los datos nativos a su resolución. Para comprobar que las escalas coinciden se compara cada celda gruesa con el promedio de sus celdas de la grilla más fina (`parent_cell_ids`):

| fine | grid | date | column | cells | mean_abs_diff | correlation |
|---|---|---|---|---|---|---|
| 1km | 2km | 2015-01-01 | imerg_precip | 50 | 0.0054 | 0.9676 |
| 1km | 2km | 2015-01-01 | agera5_temp_max | 50 | 0.0384 | 0.9975 |
| 1km | 2km | 2015-01-01 | goes_cold_cloud_frac_235 | 0 |  |  |
| 1km | 2km | 2015-01-01 | modis_cloud_frac | 35 | 0.0171 | 0.9879 |
| 1km | 5km | 2015-01-01 | imerg_precip | 13 | 0.0215 | 0.9504 |
| 1km | 5km | 2015-01-01 | agera5_temp_max | 13 | 0.1307 | 0.9835 |
| 1km | 5km | 2015-01-01 | goes_cold_cloud_frac_235 | 0 |  |  |
| 1km | 5km | 2015-01-01 | modis_cloud_frac | 10 | 0.0301 | 0.9937 |

## Cobertura por fuente (grilla 1km)

`mean_coverage_pct` = porcentaje de valores diarios no nulos (las fuentes ópticas bajan por nubes; los días aún no publicados quedan como NA).

| source | columns | mean_coverage_pct | last_date |
|---|---|---|---|
| agera5 | 21 | 99.8 | 2026-11-04 |
| era5land | 13 | 99.8 | 2026-11-03 |
| gee | 10 | 11.0 | 2026-11-08 |
| goes | 14 | 77.4 | 2026-11-11 |
| imerg | 1 | 99.9 | 2026-11-08 |
| modis | 7 | 15.0 | 2026-11-09 |
| smap | 2 | 97.9 | 2026-11-07 |
| viirs | 1 | 97.5 | 2026-11-01 |

Detalle por columna: [`tables/column_inventory.csv`](tables/column_inventory.csv).

## Figuras

Generadas con `examples/cali_operational/make_figures.py`.

**Variables clave de la última semana completa en 100 m, 500 m, 1 km y 5 km**

![Variables clave de la última semana completa en 100 m, 500 m, 1 km y 5 km](maps/resoluciones_semana.png)

**Terreno y forma urbana en las cuatro resoluciones**

![Terreno y forma urbana en las cuatro resoluciones](maps/estaticas_resoluciones.png)

**Precipitación IMERG y Tmáx AgERA5 semana a semana, cuatro resoluciones**

![Precipitación IMERG y Tmáx AgERA5 semana a semana, cuatro resoluciones](animations/semanal_resoluciones.gif)

**Una variable por familia en la última semana completa, 1 km**

![Una variable por familia en la última semana completa, 1 km](maps/variables_1km.png)


## Cobertura del periodo 2015-01-01 → 2026-11-12 (grilla 1km)

`climate-pipeline coverage`: días con dato (`in_gold`), días sin píxel válido (nubes / sin pasada), días que el proveedor no publicó, huecos (`not_built`, `not_requested`) y cuántos días va atrás cada fuente respecto de lo que ya podría estar publicado (`behind_days`).

| source | expected_until | days | in_gold | no_valid_pixels | upstream_missing | not_built | not_requested | last_valid | behind_days | stale |
|---|---|---|---|---|---|---|---|---|---|---|
| imerg | 2026-11-10 | 4332 | 4328 | 0 | 4 | 0 | 0 | 2026-11-08 | 0 | False |
| agera5 | 2026-11-04 | 4326 | 4326 | 0 | 0 | 0 | 0 | 2026-11-04 | 0 | False |
| gee | 2026-11-08 | 4330 | 2061 | 2269 | 0 | 0 | 0 | 2026-11-08 | 0 | False |
| era5land | 2026-11-05 | 4327 | 4325 | 0 | 2 | 0 | 0 | 2026-11-03 | 0 | False |
| modis | 2026-11-09 | 4331 | 4094 | 237 | 0 | 0 | 0 | 2026-11-09 | 0 | False |
| viirs | 2026-11-06 | 4328 | 4223 | 0 | 105 | 0 | 0 | 2026-11-01 | 0 | False |
| smap | 2026-11-09 | 4331 | 4240 | 0 | 91 | 0 | 0 | 2026-11-07 | 0 | False |
| goes | 2026-11-11 | 4333 | 3360 | 0 | 973 | 0 | 0 | 2026-11-11 | 0 | False |

## Disponibilidad operativa al 2026-11-11

| source | latest_day | lag_days | last_complete_epiweek | status | method |
|---|---|---|---|---|---|
| imerg | 2026-11-09 | 2 | 2026-W44 | prelim | probe |
| agera5 | 2026-11-03 | 8 | 2026-W43 | final | config |
| gee | 2026-11-08 | 3 | 2026-W44 | final | probe |
| era5land | 2026-11-03 | 8 | 2026-W43 | final | probe |
| modis | 2026-11-08 | 3 | 2026-W44 | final | probe |
| viirs | 2026-11-01 | 10 | 2026-W43 | final | probe |
| smap | 2026-11-08 | 3 | 2026-W44 | final | probe |
| goes | 2026-11-10 | 1 | 2026-W44 | final | probe |

Todas las fuentes completas hasta **2026-11-01** (semana epidemiológica **2026-W43**).
