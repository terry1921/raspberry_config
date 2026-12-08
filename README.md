# Raspberry home server

Docker Compose configuration for a Raspberry Pi home server running camera integration, DNS filtering, host monitoring, and metrics dashboards.

## Services

| Service | Purpose | Access |
| --- | --- | --- |
| Scrypted | Camera integration platform | Uses the host network; access depends on Scrypted's configuration |
| Pi-hole | DNS filtering | DNS on TCP/UDP port `53`; web interface at `http://<local_ip>:8080/admin/` |
| Netdata | System monitoring and metrics | `http://<local_ip>:19999` |
| Prometheus | Metrics collection and storage | Internal Compose network at `http://prometheus:9090`; no host port published |
| Grafana | Metrics visualization | `http://<local_ip>:3000` |

Pi-hole forwards DNS queries to `1.1.1.1` and `8.8.8.8`. Pi-hole and Scrypted use the `America/Mexico_City` timezone. Every service uses the `unless-stopped` restart policy.

## Prerequisites

- A Raspberry Pi or other Linux host with Docker Engine and the Docker Compose plugin (`docker compose`).
- Container images compatible with the host's CPU architecture.
- A stable LAN IP address for the host, ideally assigned through a DHCP reservation.
- Available host ports `53` (TCP and UDP), `8080`, `19999`, and `3000`, plus any ports Scrypted uses through host networking.

The configuration targets a Linux host: Scrypted uses host networking, and Netdata mounts Linux system paths.

## Setup

Run these steps from the repository directory.

1. Edit `docker-compose.yml` and replace every literal `{local_ip}` with the host's LAN IP address, for example `192.168.1.50`. This is a placeholder, not a Compose environment variable.
2. Replace the Pi-hole password in `FTLCONF_webserver_api_password` with your own password before starting. The checked-in configuration contains a plaintext password; avoid committing your replacement.
3. Fix the Prometheus configuration mount. The repository provides `prometheus.yml` at its root, but Compose currently expects `./prometheus/prometheus.yml`. Change the mount in `docker-compose.yml` to:

   ```yaml
   - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
   ```

   Alternatively, keep the existing mount and copy the supplied file into the expected directory:

   ```sh
   mkdir -p prometheus
   cp prometheus.yml prometheus/prometheus.yml
   ```

4. Validate and start the stack:

   ```sh
   docker compose config --quiet
   docker compose pull
   docker compose up -d
   docker compose ps
   ```

5. Open the service interfaces listed above and complete their initial setup. To use Pi-hole filtering, configure your router's DHCP DNS setting or individual devices to use the host's LAN IP as their DNS server.

## Monitoring configuration

`prometheus.yml` configures Prometheus to scrape Netdata every 15 seconds using:

```text
http://netdata:19999/api/v1/allmetrics?format=prometheus
```

Prometheus is configured with retention limits of seven days and 2 GB; data may be removed when either limit is reached.

In Grafana, add a Prometheus data source with the URL `http://prometheus:9090`. This hostname resolves inside the Compose network. The repository does not provision Grafana data sources or dashboards automatically.

## Files and persistent data

| Path or volume | Contents |
| --- | --- |
| `docker-compose.yml` | Service definitions, networking, and storage |
| `prometheus.yml` | Supplied Netdata scrape configuration |
| `./scrypted/` | Scrypted persistent data, mounted at `/server/volume` |
| `./pihole/` | Pi-hole persistent data, mounted at `/etc/pihole` |
| `prometheus-data` | Docker named volume containing Prometheus metrics |
| `grafana-data` | Docker named volume containing Grafana data |

Bind-mount paths are relative to the Compose file. Docker normally prefixes named volumes with the Compose project name. Netdata also mounts `/proc`, `/sys`, and `/etc/os-release` read-only from the host; this configuration defines no persistent Netdata data volume.

Back up the configuration files, bind-mounted data directories, and named volumes before upgrades or migration. Stop the services before taking a filesystem backup that needs a consistent snapshot. Runtime data directories are not covered by a `.gitignore` in this repository; keep credentials and generated service data out of commits.

## Operations

```sh
# Check service status
docker compose ps

# Follow logs for the stack or a single service
docker compose logs -f
docker compose logs -f prometheus

# Restart a service
docker compose restart pihole

# Download current images and recreate containers as needed
docker compose pull
docker compose up -d

# Stop and remove containers, retaining persistent data
docker compose down
```

Images use floating tags (`latest`, `stable`, or an implicit default tag), so pulling can introduce new versions. Review service release notes and back up data before updating. Avoid `docker compose down -v` unless you intend to delete the named volumes holding Prometheus and Grafana data.

## Troubleshooting

- **Invalid port configuration:** replace all `{local_ip}` placeholders, then rerun `docker compose config --quiet`.
- **Cannot bind a host IP or port:** confirm the configured IP belongs to the host and that another process is not already using the port, especially DNS port `53`.
- **Prometheus fails to start:** check that its bind mount points to an existing YAML file, not a directory, and inspect `docker compose logs prometheus`.
- **No metrics in Grafana:** confirm Netdata and Prometheus are running, inspect their logs, and verify that the Grafana data source uses `http://prometheus:9090`.
- **Pi-hole does not filter a device:** verify the device is using this server for DNS and can reach TCP/UDP port `53` on the LAN.

Keep these service interfaces on a trusted network. The Compose file does not configure TLS or a reverse proxy.
