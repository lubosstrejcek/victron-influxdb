# CLAUDE.md

Guidance for Claude Code (claude.ai/code) in this repository.

## What this is

**InfluxDB 2.x** configured to store Victron Energy time-series data, built during the Victron Energy
Training Center Brno course. Five files total — a `docker-compose.yml`, `.env.example`, README and
licence. **There is no code here at all**: no application, no build, no tests, no migrations.

It is the storage half of a pair — **`victron-grafana`** reads from it and is where the dashboards
live. Neither is useful alone. Separate from the MCP servers (`victron-tcp` for local Modbus/MQTT,
`victron-vrm-mcp` for cloud VRM), which do not write here.

```bash
docker compose up -d      # org, bucket, admin user and token created on first start
```

Docker runs via **colima** on this machine, not Docker Desktop — `colima start` first, and it does
not survive a reboot.

## The setup is one-shot — changing env vars later does nothing

`DOCKER_INFLUXDB_INIT_MODE=setup` only runs against an **empty data volume**. Editing
`INFLUXDB_ORG`, `INFLUXDB_BUCKET`, `INFLUXDB_RETENTION` or `INFLUXDB_TOKEN` after the first
`docker compose up` has no effect — the container silently keeps the values baked in at first boot.
To genuinely change them you must drop the volume and re-initialise, which **destroys the stored
series**. Change settings before first start, or accept the data loss deliberately.

Defaults: org `victron`, bucket `energy`, retention **7d**.

## Retention is 7 days — this is a lab rig, not an archive

`DOCKER_INFLUXDB_INIT_RETENTION` defaults to `7d`, so anything older is dropped automatically. Don't
build anything that assumes historical depth without raising it first (and note the one-shot caveat
above — raising it after the fact requires re-initialisation).

## Defaults are lab-grade — do not expose as shipped

- `INFLUXDB_PASSWORD` defaults to **`victron123`**
- `INFLUXDB_TOKEN` defaults to **`victron-lab-token`**

**This repository is public.** Never commit a real token or password into `docker-compose.yml`;
override via `.env`, which is gitignored. The token here must match the one
`victron-grafana/provisioning/datasources/influxdb.yml` expects, or the dashboards show no data —
that mismatch is the usual cause of an empty Grafana.

## Conventions

Change behaviour through `.env` (see `.env.example`), never by editing `docker-compose.yml` — the
`${VAR:-default}` fallbacks are the documented interface. Keep this repo and `victron-grafana` in
step: org, bucket and token are a shared contract across the two.
