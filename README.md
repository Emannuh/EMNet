# EMNet

Containerised, multi-tenant ISP platform: a captive portal for paid WiFi vouchers, LAN and network monitoring, and fiber/fixed subscriber billing. All of it is backed by FreeRADIUS and M-Pesa.

## Architecture

```mermaid
flowchart LR
    EU["Hotspot users"] --> NAS["Router / NAS"]
    NAS --> NG["Nginx<br/>tenant by subdomain"]
    ST["ISP staff"] --> NG
    NG --> FP["FastAPI<br/>captive portal"]
    NG --> DJ["Django<br/>control plane"]
    FP --> PG[("PostgreSQL + TimescaleDB<br/>schema per ISP")]
    DJ --> PG
    NAS <-- "RADIUS" --> FR["FreeRADIUS"]
    FR --> PG
    DJ --> RD[("Redis")] --> CW["Celery + Beat<br/>SNMP, billing, suspensions"]
    FP --> MP["M-Pesa Daraja"]
```

See **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** for the multi-tenancy model, the hotspot purchase sequence, SNMP polling and the subscriber billing lifecycle.

## Services

| Service | What it runs |
|---|---|
| `nginx` | Reverse proxy, routes portal paths to FastAPI and the rest to Django |
| `django` | Control plane (django-tenants, HTMX dashboards) |
| `portal` | FastAPI captive portal |
| `celery`, `celery_beat` | Background and scheduled jobs |
| `db` | PostgreSQL 16 with TimescaleDB, plus a separate `radius` database |
| `redis` | Celery broker and cache |
| `freeradius` | AAA for vouchers and PPPoE subscribers |

## Run it

```bash
cp .env.example .env
docker compose up --build
```

The development override runs migrations and creates the public tenant automatically. Run the tests with `pytest`.
