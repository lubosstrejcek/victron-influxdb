# Victron InfluxDB

InfluxDB 2.x configuration for storing Victron Energy time-series data.

**Created by Lubos Strejcek during [Victron Energy Training Center Brno](https://www.victronenergy.com/) - Node-RED Training**

> This repository is public and free to use for inspiration or as a starting point for your own Victron monitoring setup.

## Overview

InfluxDB with **zero manual setup**:
- Organization, bucket, and admin user auto-created on first start
- 7-day data retention policy pre-configured
- Just run `docker compose up -d` and it's ready

## Quick Start

```bash
# Clone and run
git clone https://github.com/lubosstrejcek/victron-influxdb.git
cd victron-influxdb
cp .env.example .env
docker compose up -d

# Access UI
open http://localhost:8086
# Login: admin / victron123
```

## Alternative: Docker Run

```bash
docker run -d --name victron-influxdb \
  -p 8086:8086 \
  -e DOCKER_INFLUXDB_INIT_MODE=setup \
  -e DOCKER_INFLUXDB_INIT_USERNAME=admin \
  -e DOCKER_INFLUXDB_INIT_PASSWORD=victron123 \
  -e DOCKER_INFLUXDB_INIT_ORG=victron \
  -e DOCKER_INFLUXDB_INIT_BUCKET=energy \
  -e DOCKER_INFLUXDB_INIT_RETENTION=7d \
  -e DOCKER_INFLUXDB_INIT_ADMIN_TOKEN=victron-lab-token \
  influxdb:2

# Access UI
open http://localhost:8086
# Login: admin / victron123
```

## Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| Organization | victron | InfluxDB organization |
| Bucket | energy | Data bucket |
| Retention | 7d | Data retention |
| Token | victron-lab-token | API token |

## Measurements

| Measurement | Fields | Source |
|-------------|--------|--------|
| `battery` | soc, voltage, current, power | BMV-702 |
| `solar` | power, pv_voltage | MPPT |
| `grid` | power_total, power_l1/l2/l3 | Grid Meter |
| `inverter` | state, ac_power | MultiPlus |
| `tank` | level_1, level_2 | Tank Sensors |
| `ruuvi` | temperature, humidity, pressure | RuuviTag |
| `shelly` | output_state, power | Shelly |

## Flux Query Examples

```flux
// Latest battery SoC
from(bucket: "energy")
  |> range(start: -1m)
  |> filter(fn: (r) => r._measurement == "battery" and r._field == "soc")
  |> last()

// Today's solar energy (kWh)
from(bucket: "energy")
  |> range(start: today())
  |> filter(fn: (r) => r._measurement == "solar" and r._field == "power")
  |> aggregateWindow(every: 1m, fn: mean, createEmpty: false)
  |> integral(unit: 1h)
  |> map(fn: (r) => ({r with _value: r._value / 1000.0}))
```

## Related Repositories

- [victron-nodered](https://github.com/lubosstrejcek/victron-nodered) - Node-RED flows
- [victron-grafana](https://github.com/lubosstrejcek/victron-grafana) - Grafana dashboards

## Support

If this project saves you time, you can support its development with a coffee: [buymeacoffee.com/lubosstrejcek](https://buymeacoffee.com/lubosstrejcek).

## License

MIT License

## Acknowledgments

- [Victron Energy Training Center Brno](https://www.victronenergy.com/)
