# AccessMap Backbone Plan

This document is the **architecture spine** for AccessMap as deployed from this
repository. The repo is an **orchestration backbone**: it wires sibling services
together with Docker Compose, build profiles, reverse-proxy routing, and
pedestrian-network configuration. Application source for the web UI, user API,
and core routing engine live in separate repositories.

## What we have so far

| Layer | Component | Location | Status |
| --- | --- | --- | --- |
| Edge | Caddy reverse proxy + TLS | `accessmap/config/caddy/` | In-repo |
| Web | React SPA | External (`accessmap-webapp`) → `build/webapp` | Pinned build |
| API | Users / OSM OAuth / profiles | External (`accessmap-api`) | Pinned build |
| Routing | Unweaver + wheelchair profile | External engine + `accessmap/config/unweaver/` | Profile in-repo |
| Tiles | Tippecanoe MVT + TileJSON | `accessmap/config/tippecanoe/` | In-repo |
| Analytics | Rakam | `rakam/` | Optional, off by default |
| Data | OpenSidewalks GeoJSON | `accessmap/data/` (not committed) | Required input |
| Semantics | OSM tag interest list | `taginfo.json` | In-repo |

### Runtime services (`accessmap/`)

- **caddy** — public edge (`HOST`, default local `http://localhost:2015`)
- **api** — Gunicorn app on `:5000`
- **unweaver** — routing service on `:5656`, graph from `build/unweaver`
- **migrate_api_db** — profile `migrate`
- **build_webapp / build_tiles / build_unweaver** — profile `build`

### Analytics stack (`rakam/`)

Separate Compose project. Proxied at `/analytics` when `ANALYTICS_URL` points
at it. Requires a project write key before enabling client analytics.

## Architecture spine

```
Browser
  └─► Caddy (only public edge)
        ├─ /                 → build/webapp (SPA)
        ├─ /api/v1           → api:5000
        ├─ /api/v1/routing   → unweaver:5656
        ├─ /tiles            → build/tiles
        └─ /analytics        → rakam:9999

OpenSidewalks GeoJSON
  ├─ build_tiles     → MVT + TileJSON
  └─ build_unweaver  → routable graph + wheelchair profile
```

**Spine principle:** Caddy is the only public edge. Everything else is an
internal service or a prebuilt asset under `build/`. Pedestrian data enters only
through explicit build profiles — never at request time.

## Service contracts

| Surface | Upstream | Role | Key config |
| --- | --- | --- | --- |
| `/` | `build/webapp` | SPA + Mapbox map | `MAPBOX_TOKEN`, `regions.geojson` |
| `/api/v1` | `api:5000` | Auth, profiles | `SECRET_KEY`, JWT, OSM OAuth, DB URI |
| `/api/v1/routing` | `unweaver:5656` | Accessible pathfinding | wheelchair profile |
| `/tiles` | `build/tiles` | Pedestrian + region tiles | Tippecanoe TileJSON |
| `/analytics` | `rakam:9999` | Event analytics | `ANALYTICS=yes` + write key |

### Wheelchair routing profile

Defined in `accessmap/config/unweaver/`:

- **Args:** `avoidCurbs`, `uphill` (0–10), `downhill` (0–15), `timestamp`
- **Cost:** Tobler-based incline speed, crossing delay, elevator opening hours
- **Directions:** GeoJSON path segments + summary from traversed edges

### Region feature properties

Each `regions.geojson` feature needs: `key`, `name`, `bounds`, `lon`, `lat`, `zoom`.

## Data backbone

### Required inputs (not in git)

1. `accessmap/data/transportation.geojson` — OpenSidewalks LineStrings
2. `accessmap/data/regions.geojson` — service-area polygons + UI seeds
3. `accessmap/accessmap.env` — copied from `accessmap.env.sample`
4. `MAPBOX_TOKEN` — required for basemap

Upstream data pipeline: [opensidewalks-data](https://github.com/opensidewalks/opensidewalks-data)

### Build outputs

1. `build/webapp` — static SPA
2. `build/tiles` — MVT + TileJSON
3. `build/unweaver` — graph + copied profile config
4. API DB schemas via `docker-compose run migrate_api_db`

### Semantic contract

`taginfo.json` lists OSM keys/values AccessMap cares about (curbs, barriers,
amenities, buildings, etc.). That file is the tagging ↔ network semantics bridge.

## Release pipeline

1. Develop features in sibling repos (webapp / api / unweaver)
2. Tag per-service releases
3. Update Compose pins on this repo’s `develop` branch
4. Stage and validate
5. Merge to `master` and tag — production reflects latest master tag

### Local bring-up order

```bash
cd accessmap
cp accessmap.env.sample accessmap.env   # set MAPBOX_TOKEN, secrets
# place transportation.geojson + regions.geojson into data/
docker-compose run build_webapp
docker-compose run build_tiles
docker-compose run build_unweaver
docker-compose run migrate_api_db
docker-compose up
```

Production:

```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up
```

## Gaps and risks

| Gap | Impact | Backbone response |
| --- | --- | --- |
| No local GeoJSON in repo | Cannot build tiles/router | Document OSW data drop; add smoke checklist |
| Webapp/API/Unweaver external | Hard to iterate in one place | Keep this repo as the integration contract |
| Single wheelchair profile | Narrow vs multimodal ambitions | Expand Unweaver profiles without changing edge routes |
| Older Caddy / Compose stack | Ops and security drift | Modernize in a later phase |
| Analytics off by default | No telemetry until Rakam setup | Keep opt-in; document project bootstrap |

## Phased plan

### P0 — Make the spine runnable

Env → data → three builds → migrate → `compose up` → verify `/` and routing.

### P1 — Freeze the integration contract

Treat route prefixes, env vars, GeoJSON schemas, profile args, and version pins
as the source of truth for sibling repos. Keep this document current.

### P2 — Harden deployment modes

Dev vs prod Compose paths, Postgres for API, TLS, Rakam lock key, secret hygiene.

### P3 — Expand accessibility profiles

Additional Unweaver profiles (e.g. walker, cane, stroller) sharing cost/directions
patterns. Keep Caddy surfaces stable.

### P4 — Modernize platform

Proxy upgrade, CI smoke builds, automated tile/graph rebuild on data change,
stronger observability.

## External repositories

- Web app: https://github.com/TaskarCenterAtUW/AccessMapWebapp
- Unweaver: https://github.com/nbolten/unweaver
- API (compose pin): `accessmap/accessmap-api`
- Data: https://github.com/opensidewalks/opensidewalks-data
- Schema: https://github.com/OpenSidewalks/OpenSidewalks-Schema
