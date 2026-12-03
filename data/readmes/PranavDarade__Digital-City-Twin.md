# Digital City Twin

**Simulate a road change in London and see how NO₂ air pollution shifts across the network.**

A "what-if" planning tool for London. It assigns observed traffic counts to an OpenStreetMap
road network, trains a model that predicts **NO₂** concentrations from traffic and road features,
then simulates a policy (such as a new road), redistributes traffic across the network, and
reports the predicted change in NO₂ at every road node.

You can use it in two ways:

- **Pipeline:** a set of numbered Python scripts that run end to end and produce interactive
  Folium maps.
- **Web platform:** a FastAPI application with login, role-based access, a Leaflet map for
  drawing scenarios, background simulation jobs, scenario comparison and PDF/HTML reports.

## How it works

1. **Ground truth:** annual-mean NO₂ from 11 LAQN reference analysers and 66 GLA diffusion tubes
   (77 sites).
2. **Traffic assignment:** observed counts are spread to every road node by inverse-distance
   weighting.
3. **Features:** traffic influence within fixed radii, speed limits, road class, and building and
   road density from OpenStreetMap.
4. **Model:** Ridge regression with in-fold Lasso feature selection. It is evaluated with nested
   leave-one-out cross-validation. The selection must keep at least one traffic feature, so
   predictions respond to traffic changes.
5. **Scenario:** a new road is added to the graph. Traffic is re-routed by Monte Carlo
   shortest-path sampling and features are recomputed. The model then predicts the NO₂ change
   for every node.

Current model: LOO-RMSE **4.75 µg/m³** against a mean-only baseline of 5.04 µg/m³ (n = 77),
using `traffic_total_r56` and `maxspeed_knn3`.

## Project structure

```
├── pipeline/            Numbered pipeline stages, run in order
│   ├── 00_fetch_aqi.py          LAQN + GLA tubes -> aqi_clean.csv
│   ├── 01_assign_traffic.py     road graph + counts -> graph_with_traffic.graphml
│   ├── 01a_features_road.py     OSM road/building features
│   ├── 02_train_no2_model.py    nested-CV training -> aqi_model_no2.pkl
│   ├── 03_scenario.py           run a scenario -> scenario_results.csv
│   ├── 04_visualize_data.py     NO₂ change map
│   ├── 05_visualize_traffic.py  traffic change map
│   └── 06_unified_dashboard.py  combined multi-layer dashboard
├── aqlib/               Shared library used by the pipeline and the platform
│   ├── config.py        Constants: radii, road weights, speeds, file paths
│   ├── graphio.py       Immutable graph context and nearest-node index
│   ├── features/        Feature registry and feature definitions
│   ├── model/           Feature selection, training, model artefact format
│   ├── scenario/        Scenario config, geometry validation, policies, simulation
│   ├── layers/          Server-side zoom binning for map layers
│   └── report/          Report data, figures and HTML templates
├── webapp/              FastAPI platform (auth, scenarios, jobs, layers, reports, admin)
│   ├── jobs/            Process-pool job runner and progress reporting
│   ├── templates/       Jinja source for the dashboard page
│   └── static/          Frontend JS/CSS and vendored Leaflet + Geoman
├── scripts/             Operational helpers (server launcher, readiness checks, data probe)
├── scenarios/           Scenario definitions (JSON)
├── data/                Inputs: OSM road graph, traffic counts, LAQN/OSM caches
├── tests/               pytest suite and generated fixtures
├── aqi_clean.csv        Cleaned NO₂ observations (output of stage 00)
├── prepare.sh           One-time build of all pipeline artefacts
└── start.sh             Start the web platform
```

## Setup

Tested with Python 3.13 on macOS.

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Set `SECRET_KEY` in `.env`:

```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

PDF reports need WeasyPrint's system libraries. On macOS, install them with
`brew install pango cairo gdk-pixbuf`.

## Running the pipeline

Run from the repository root:

```bash
python pipeline/00_fetch_aqi.py          # optional: refresh observations (uses cached data)
python pipeline/01_assign_traffic.py
python pipeline/01a_features_road.py
python pipeline/02_train_no2_model.py
python pipeline/03_scenario.py --config scenarios/default_new_road.json
python pipeline/04_visualize_data.py     # -> delta_map.html
python pipeline/05_visualize_traffic.py  # -> traffic_map.html
python pipeline/06_unified_dashboard.py  # -> combined_dashboard.html
```

A full run takes about 3 minutes on a 16 GB Apple Silicon Mac. To define your own scenario,
copy `scenarios/default_new_road.json` and edit the geometry and road class.

## Running the web platform

```bash
./prepare.sh                                           # once per clone: builds missing artefacts
python -m webapp.cli create-admin --username <name>    # prints a one-time password
./start.sh                                             # serves on http://127.0.0.1:8000
```

Set `APP_HOST` or `APP_PORT` to change the address.

`./start.sh --check` reports readiness without starting the server. Cold start takes about
2 minutes, while the worker pools load the road graph. To reset all platform data:
`python -m webapp.cli reset --yes`.

All configuration lives in `.env`:

| Key | Purpose |
|---|---|
| `SECRET_KEY` | Session signing key |
| `DB_PATH` | SQLite database path (default `data/platform.db`) |
| `SESSION_IDLE_MINUTES` | Idle session timeout |
| `HTTPS_ONLY` | Mark cookies secure when served over HTTPS |
| `PDF_ENGINE` | PDF renderer for reports |
| `PREVIEW_SAMPLES` | Monte Carlo samples for quick preview runs |
| `BASEMAP` | `none` (default, fully offline) or `osm` (OpenStreetMap tiles) |
| `TFL_APP_KEY` | Optional TfL API key |

**Roles:** admins create scenarios, run simulations and manage users. Viewers can browse
scenarios, results and reports.

## Testing

```bash
pytest -m "not slow"     # fast suite, fixtures only (~3 min)
pytest -m slow -rs       # full-scale regression checks; needs the built artefacts
```

The slow suite checks that scenario results, `aqi_clean.csv` and the OSM cache manifest
reproduce exactly. To regenerate the test fixtures, run `python tests/fixtures/make_fixtures.py`.

## Data sources

- **London Air Quality Network (LAQN)**, King's College London: reference NO₂ analysers
- **Greater London Authority:** NO₂ diffusion tube measurements
- **OpenStreetMap** contributors: road network and buildings, under the
  [ODbL](https://www.openstreetmap.org/copyright)
- **Traffic counts:** observed counts for the study area (`data/traffic_filtered.csv`)

Vendored frontend libraries (Leaflet, Leaflet-Geoman) are in `webapp/static/vendor/`, each with
its upstream licence.

## Team

- [@PranavDarade](https://github.com/PranavDarade)
- [@ShardulM26](https://github.com/ShardulM26)
- [@EpicGamerJay](https://github.com/EpicGamerJay)
- [@Tanish12-codes](https://github.com/Tanish12-codes)
