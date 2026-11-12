# Handoff — climate-pipeline (Dengue.IA Cali)

_Actualizado: 2026-11-12 · PR #8 (`feature/sin-landsat-sentinel1`) sobre `main` (PR #4 backend Postgres ·
PR #5 optimización · PR #6 licencia y procedencia · PR #7 handoff). Los PR van a
`Felipep17/climate-pipeline` (remoto `felipe`), no a `origin`._

## Cambios del 2026-11-11/12

* **Ejercicio nuevo: 2015-01-01 → hoy, grillas 1 km, 2 km y 5 km** (se retiraron 100 m y 500 m).
  `nested: false`: 2 km no cabe un número entero de veces en 5 km, así que cada grilla sale de Silver.
* **Se borró la corrida anterior** (2026, cuatro grillas): lago, snapshot `2026-11-09` y el esquema
  `climate` de la base local.
* **Landsat y Sentinel-1 retirados del repositorio** (código, configuración, pruebas y documentación):
  sobre Cali dan muy pocos días con dato (Landsat ~40 días/año por la revisita de 8 días y las nubes;
  Sentinel-1 ~80 días/año y solo 3 en 2015). Quedan **8 fuentes y 69 variables diarias**. Se conserva
  la covariable estática `urban_landsat_lst_median` (compuesto anual de Earth Engine, cobertura completa).
* **GOES antes de abril de 2019:** GOES-16 escaneaba el disco cada 15 min (modo 3, 96 escaneos/día)
  hasta el 2019-04-02; la regla de "día completo" exigía 120 y descartaba 2017-2019. Ahora
  `GeeDataset.min_images_before` pide 80 de 96 antes de esa fecha (el mismo 5/6). 2018 pasó de 4 a 362 días.
* **GIF semanal** limitado a las últimas 52 semanas (`make_figures.py --gif-weeks`): con 12 años pesaba 80 MB.
* **Back-fill** año por año (`run --start-date AAAA-01-01 --end-date AAAA-12-31`): ~30 min por año, más
  cuando la cola del CDS (AgERA5) se atasca (~50 min sin respuesta el 2026-11-11). Overpass (OSM) también
  falló una vez en `build-static`: se reintenta.

## Objetivo

Backend de covariables **diarias y al día de hoy** para los modelos de downscaling (precipitación,
temperatura, HR, viento, radiación) y de dengue en Cali. Mantiene Gold (grillas y semana epidemiológica)
en **PostgreSQL** y/o **Parquet**. Un cron diario puede consultar qué falta entre `run.start_date` y hoy,
bajar solo eso y dejar Gold al día. El front lo construye Andrés; el backend entrega datos listos.

## Estado actual

| Pieza | Estado |
|---|---|
| Ejercicio único (`examples/cali_operational`: 2015-01-01 → hoy, 8 fuentes, 1 km / 2 km / 5 km, estáticas 2026) | ✅ corrido el 2026-11-11/12; lago en `data/` |
| Backend PostgreSQL (migraciones 0001–0003, Gold particionado por grilla, `ingest_manifest`, PostGIS, vistas de frescura y estado de producto) | ✅ con pruebas de integración |
| `sync`, `coverage`, `snapshot`, `db init/status/import-lake` | ✅ |
| Configuración declarativa (`run:` en el YAML) | ✅ todos los comandos la leen |
| Optimización: fuentes en paralelo, Silver leído una vez para todas las grillas, `rasterio.warp` directo, COPY vía Arrow | ✅ Gold ~2× más rápido; la descarga dura lo de la fuente más lenta |
| Licencia (MIT), `CITATION.cff`, `ATTRIBUTION.md` | ✅ **falta que Diego confirme la MIT** |
| Estado provisional en Gold (`product_status*`) y snapshots fechados | ✅ snapshot vigente `data/snapshots/2026-11-12/` (+ `.zip`, 340 MB) |
| CI (`ci.yml`: lint, pruebas con PostGIS, imagen a GHCR) y cron (`db-sync.yml`) | ⚠️ escritos pero **sin correr**: GitHub Actions está desactivado en el repo |
| Base local (`docker compose up -d db`, puerto 5433) | ✅ cargada con 2015-01-01 → 2026-11-11, 3 grillas (482 MB) |
| Calidad | ruff limpio, `uv.lock` al día, **179 pruebas** incluidas las de PostGIS; imagen Docker construida y probada |

## Resultados del ejercicio (corrida del 2026-11-11/12)

Cali, **2015-01-01 → 2026-11-11** (4 333 días), 8 fuentes, 69 variables diarias + 24 estáticas.
Lago en `data/` (Bronze 5.9 GB, Silver 1.4 GB, Gold 978 MB) y Gold en PostgreSQL local (482 MB).

| Grilla | Celdas del AOI | Filas diarias | Filas semanales | Gold Parquet |
|---|---|---|---|---|
| 1 km | 160 | 693 280 | 99 200 | 417 MB |
| 2 km | 50 | 216 650 | 31 000 | 301 MB |
| 5 km | 13 | 56 329 | 8 060 | 261 MB |

* **Peso de Gold:** casi todo es sobrecarga de un Parquet por día (4 333 archivos por grilla, cada uno con el
  esquema de 69 columnas). Compactado a un archivo por tabla, Gold entero pesa **177 MB**: conviene
  particionar por año para S3.
* **Cobertura** (`coverage`, 1 km): **0 huecos, ninguna fuente atrasada**. Días sin dato del proveedor:
  GOES 973 (no existía antes del 2017-07-11; sin imágenes del 1 al 13 de diciembre de 2017 por el traslado
  a 75.2° O; 0-5 días por año después), VIIRS 105, SMAP 91 (empieza el 2015-03-31), IMERG 4, ERA5-Land 2.
  Días sin píxel válido por nubes: índices GEE 2 269 (Sentinel-2 empieza en 2017), MODIS 237.
* **Disponibilidad** (`availability` del 2026-11-11): todas las fuentes completas hasta **2026-11-01**
  (semana epidemiológica **2026-W43**). GOES va a 1 día; IMERG a 2; GEE, MODIS y SMAP a 3; AgERA5 y
  ERA5-Land a 8; VIIRS a 10.
* **Estado de producto:** IMERG tiene 3 925 días `final` y 403 `prelim` (desde el 2025-09-30, Late Run);
  todas las demás fuentes son finales.
* **Esquema completo:** cada partición diaria y semanal trae las 69 variables, con NA donde la fuente no
  publicó (por ejemplo GOES antes de 2017).
* **`cell_id`** = `fila × ancho + columna` del rectángulo de la grilla (no es un contador). Sirve para
  reconstruir el ráster exacto y cruzar escalas con `parent_cell_ids` (2 km ↔ 5 km se cruzan por 1 km).

## Cómo operar

```bash
# Ejercicio declarado en examples/cali_operational/pipeline.yaml (run:)
docker compose up -d db                                   # PostGIS en localhost:5433
export DATABASE_URL=postgresql://climate:climate@localhost:5433/climate
uv run climate-pipeline sync --config examples/cali_operational/pipeline.yaml      # llena la base hasta hoy
uv run climate-pipeline coverage --config examples/cali_operational/pipeline.yaml --output-format postgres
uv run climate-pipeline db status

# Lago local (Parquet), evidencias y snapshot
GEE_PROJECT=252843856929 bash examples/cali_operational/run_pipeline.sh            # Windows: run_pipeline.ps1
uv run climate-pipeline db import-lake                     # lago → base, sin volver a descargar
uv run climate-pipeline snapshot --config examples/cali_operational/pipeline.yaml --tag 2026-11-12 --archive

# Pruebas (sin TEST_DATABASE_URL, las de Postgres se omiten)
TEST_DATABASE_URL=postgresql://climate:climate@localhost:5433/climate uv run pytest
```

**Para entrenar y publicar**, usar siempre un snapshot (`data/snapshots/<tag>/snapshot.json` trae commit,
configuración, filas y SHA-256) y filtrar o ponderar los días `prelim` con `gold/product_status*.parquet`
(o con las vistas `climate.product_status*`). Al publicar datos, incluir `ATTRIBUTION.md`.

## Decisiones vigentes

* **Fuente de verdad sin bucket.** El catálogo vive con Gold: con Postgres, el plan sale de
  `ingest_manifest`. Gold se escribe **por columnas** en Postgres (`ON CONFLICT DO UPDATE` solo de las
  columnas de la corrida), así que un runner efímero nunca borra columnas de otras fuentes. Gold queda
  pendiente **por fuente** y día.
* **IMERG `final_lag_days = 420`:** el Final Run llega a Earth Engine ~13 meses después (último día
  `permanent` al 2026-11-09: 2025-09-30). Con 120 días, cada corrida habría re-bajado ~190 días provisionales.
* **`sync` no reintenta `missing` más viejos que `lookback_days`**; `run` sí, salvo `--no-retry-old-missing`.
* **psycopg 3 + COPY vía pyarrow**, sin ORM; migraciones SQL propias (sin Alembic) bajo advisory lock.
* **Un solo ejercicio y un solo lago (`data/`).** Se retiraron el ejemplo enero–mayo, el workflow de GCS,
  `config/pipeline.yaml`, los datos de CHIRPS del lago y las figuras redundantes. El lago viejo de
  enero–mayo quedó en el scratchpad de la sesión (temporal, se puede borrar).
* **Licencia:** MIT para el código; datos derivados bajo las condiciones de cada fuente (`ATTRIBUTION.md`),
  sugerido CC BY 4.0, salvo `urban_osm_*` (ODbL, share-alike). DOI verificados contra Crossref, doi.org y
  DataCite.

## Próxima sesión: prioridades

1. **Lo que depende de Andrés o del equipo:**
   * que Diego confirme la licencia MIT;
   * **reactivar GitHub Actions** (Settings → Actions) y revisar la primera corrida del CI;
   * para la nube: **cuenta de AWS** con alerta de presupuesto (p. ej. US$ 10), una **cuenta de servicio de
     Earth Engine** (llave JSON) registrada como no comercial, y las llaves de GEE y CDS cargadas en SSM
     Parameter Store desde la consola (nunca pasan por un computador local);
   * los polígonos de **barrios (335) y comunas (22)** para los productos por zona.
2. **Sumar CHIRPS v3 a la precipitación** (no reemplazar IMERG). Es 0.05°, corregida con estaciones de
   Colombia, con preliminar a ~7 días y final a ~7 semanas: mejor referencia para entrenar y hacer
   downscaling de lluvia. Se activa con `sources.chirps.variables: [precipitation_flux]` y `chirps` en
   `run.sources`. Bajar 2026 desde CHC con 2 peticiones a la vez (responde 403 a clientes agresivos).
3. **Despliegue 100 % en la nube** (acordado el 2026-11-12, no iniciado). Ver la sección
   [Plan de nube](#plan-de-nube-acordado-el-2026-11-12): nada operativo depende del computador de Andrés.
4. **Mejoras del repo aún no hechas** (de la revisión del 2026-11-09):
   * Dependabot o Renovate (versiones fijadas exactas), `pre-commit` con ruff y pyright o mypy en el CI.
   * Separar `cli.py` (~830 líneas, 46 % de cobertura) por comando y `gee_datasets.py` (~1 200 líneas)
     por fuente; es reorganización sin cambio de comportamiento.
   * Una sola semántica de ventana: con IMERG a 420 días, `run --incremental` ya no puede actualizar los
     provisionales; conviene dejar solo la de `sync` (`start_date` + reintentos acotados).
   * Alertas por valores anómalos (cambio de unidades o datos raros del proveedor), no solo por huecos.
   * Logs en JSON para CloudWatch.
   * Estáticas urbanas: hoy usan el compuesto 2026 (año en curso); para entrenar, fijar 2025 y recalcular
     al cerrar el año.
   * Historial de Git pesado por binarios de ejemplos viejos: limpiarlo exige reescribir el historial
     (`git filter-repo`), así que solo si el clon molesta.

## Plan de nube (acordado el 2026-11-12)

**Objetivo:** todo opera en la nube. El código vive en GitHub, la operación en AWS (Scheduler + Fargate)
y los datos en S3. El computador local solo sirve para programar (o GitHub Codespaces).

### Arquitectura

```
06:00 Colombia  EventBridge Scheduler ─▶ ECS Fargate (2 vCPU / 4 GB, ~15 min, imagen de ECR, llaves de SSM)
   1. lee el catálogo de S3            4. baja las particiones Gold afectadas
   2. plan: qué falta o es prelim      5. remuestrea a 1/2/5 km y MEZCLA columnas en Gold
   3. descarga solo eso (GEE, CDS)     6. recalcula semanas desde Gold diario
      Bronze/Silver en disco temporal  7. sube Gold → catálogo (siempre después) → catalog.json → cobertura
                                       8. archiva Bronze/Silver nuevos, empaquetados    9. se apaga
S3 "gold":    gold/{1km,2km,5km}/{daily,epiweekly,static}/ (compactado por año) · state/manifest · catalog.json
S3 "archivo": silver/ (Standard-IA) · bronze/ (Glacier Deep Archive a los 30 días), un .tar por fuente y mes
Front: S3 + CloudFront (estático) · login con Cognito · API Gateway + Lambda (DuckDB sobre S3) con caché
Alertas: CloudWatch + SNS (correo) si la tarea falla o una fuente se atrasa
```

### Decisiones

* **Sin base de datos administrada (RDS):** Gold se escribe una vez al día y luego solo se lee; S3 + DuckDB
  cubre las consultas SQL, la API y el entrenamiento. Ahorra US$ 13–16/mes. El PostgreSQL local queda
  para desarrollo y pruebas; `sync` puede apuntar a una base en la nube si algún día hace falta.
* **Nada encendido 24/7:** el front es estático (S3 + CloudFront) y la API es Lambda (solo corre cuando
  hay consultas). Sin EC2, App Runner ni NAT Gateway (la tarea usa IP pública solo mientras corre).
* **Bronze y Silver también se guardan, como archivo:** permiten nuevas grillas o productos por barrio
  sin volver a descargar, reprocesar si cambia un control de calidad (como GOES el 2026-11-11) y
  reproducir el paper aunque el proveedor cambie de versión. El proceso diario no los lee; solo sube lo
  nuevo. **Empaquetar antes de archivar:** Bronze son 262 000 archivos pequeños (Glacier cobra por objeto
  y ~40 KB extra por objeto); Silver 33 000.
* **Precalcular lo que el front muestra siempre** (mapa de la última semana por variable, series por
  comuna/barrio/celda, cobertura) como archivos pequeños servidos por CloudFront; la Lambda solo para
  consultas a medida. Los gráficos se dibujan en el navegador (Plotly, ECharts, deck.gl).
* **Carga inicial en la nube** (`backfill` en Fargate, ~7 h, < US$ 1) en vez de subir el lago local:
  prueba el sistema completo y deja el histórico hecho con el mismo código que opera. Validar contra la
  corrida local del 2026-11-11/12 (filas, cobertura y días por fuente); después se puede borrar el lago
  local (~9.6 GB).
* **Operaciones manuales desde GitHub Actions** (`workflow_dispatch`, desde el navegador o el celular):
  `backfill` (fechas, fuentes), `reprocess`, `snapshot` (etiqueta), `run-now`, `coverage`.
* **Despliegue del código:** PR → CI (ruff + pruebas con PostGIS) → merge a `main` → imagen a ECR con OIDC
  → la siguiente corrida diaria la usa. Infraestructura en Terraform dentro del repo, aplicada desde
  GitHub Actions; el estado de Terraform en S3.
* **Región:** `us-east-1` (la más barata); `sa-east-1` queda más cerca pero cuesta más.

### Costo estimado (us-east-1; verificar en AWS Pricing Calculator)

| Parte | Qué incluye | US$/mes |
|---|---|---|
| Pipeline diario | Fargate ~15 min/día, ECR, Scheduler, SSM | ~0.90 |
| Almacenamiento | Gold (S3), Silver (Standard-IA), Bronze (Glacier), peticiones | ~0.15 |
| Monitoreo | CloudWatch y SNS | ~0.30 |
| Front | S3 + CloudFront (1 TB/mes gratis) | ~0–0.10 |
| Login | Cognito (~10 000 usuarios activos/mes gratis) | 0 |
| API de gráficos | API Gateway + Lambda (~1 M consultas/mes gratis) + caché | 0–2 |
| Dominio propio (opcional) | Route 53 + dominio (~US$ 12/año) | ~1.50 |
| **Total uso normal** | decenas o cientos de usuarios | **≈ 2–3 (≈ 25–35/año)** |
| **Total uso alto** | cientos de usuarios con muchos gráficos | **≈ 3–5 (≈ 35–60/año)** |

Montaje único: < US$ 2 (backfill en Fargate y archivo empaquetado). Datos de GEE (no comercial),
Copernicus y NASA gratis; GitHub Actions dentro del nivel gratuito. Lo que subiría el costo y se evita:
RDS (13–16), NAT Gateway (~33), servidores 24/7 (7–30), WAF (5+), Cognito Plus.

### Fases

| Fase | Qué | Depende de |
|---|---|---|
| 1 | Gold y catálogo en S3: upsert por columnas en Parquet (hoy rellena con NA las fuentes ausentes y borraría datos en un runner efímero), compactación por año, empaquetado de Bronze/Silver; pruebas con MinIO | nada |
| 2 | Terraform + workflows (deploy, botones de Actions, alarmas) | cuenta de AWS y GitHub Actions activo |
| 3 | Backfill en la nube y validación contra la corrida local | llave de servicio de Earth Engine |
| 4 | Precálculos para el front, `catalog.json`, API Lambda con caché, CloudFront, Cognito | fase 3 |
| 5 | Productos por barrio y comuna desde Silver | polígonos de barrios y comunas |

## Riesgos conocidos

* `postgis/postgis` no tiene imagen arm64: en Apple Silicon corre emulada (más lenta, funciona).
* Gold de 1, 2 y 5 km ocupa 482 MB en PostgreSQL para casi 12 años: un plan gratuito de 0.5 GB queda justo;
  en S3 no es problema.
* Earth Engine limita cuotas: un back-fill largo se parte por fuentes (`--sources`) o por rangos de años.
* MSWEP sigue sin credenciales de GloH2O (opcional, no seleccionada).

## Mapa del código

| Archivo | Qué hace |
|---|---|
| `src/climate_pipeline/config.py` | `Settings` (`.env`), fuentes y latencias (`DEFAULT_SOURCES`), `RunDefaults` (`run:`), `parallel_sources` |
| `src/climate_pipeline/cli.py` | `Exercise.resolve` (CLI + YAML) y todos los comandos, incluidos `sync`, `coverage`, `snapshot` y `db …` |
| `src/climate_pipeline/pipeline/orchestrator.py` | plan → Bronze → Silver (fuentes en paralelo) → Gold (días como bucle externo, Silver leído una vez) |
| `src/climate_pipeline/pipeline/sync.py` | `sync` contra Postgres e `import_lake` |
| `src/climate_pipeline/pipeline/coverage.py` | clasificación de días, huecos y atraso por fuente |
| `src/climate_pipeline/pipeline/provenance.py` | `product_status`, `weekly_status`, `create_snapshot` |
| `src/climate_pipeline/storage/postgres.py` | `Database` (migraciones, DDL bajo lock), `PostgresCatalog`, `PostgresGoldStore` (upsert por columnas, COPY) |
| `src/climate_pipeline/storage/migrations/*.sql` | 0001 esquema, 0002 PostGIS opcional, 0003 vistas de estado de producto |
| `src/climate_pipeline/storage/catalog.py` | contrato `Catalog` + `ParquetCatalog`; Gold pendiente por fuente |
| `src/climate_pipeline/processing/resample.py` | remuestreo con `rasterio.warp.reproject` directo |
| `examples/cali_operational/` | `pipeline.yaml`, `run_pipeline.sh` / `.ps1`, figuras, inventario y página de latencia |
| `LICENSE`, `CITATION.cff`, `ATTRIBUTION.md` | licencia del código, cómo citar y condiciones de cada fuente de datos |
| `.github/workflows/{ci,db-sync}.yml`, `Dockerfile`, `docker-compose.yml` | CI/CD e infraestructura local |
| `tests/` | 179 pruebas: offline con datos sintéticos + integración con PostGIS (`TEST_DATABASE_URL`) |
