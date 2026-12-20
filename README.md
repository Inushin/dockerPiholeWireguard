# Docker, Pi-hole and WireGuard

This Docker Compose stack runs Pi-hole as the DNS server for WireGuard clients.
It uses the current Compose Specification, Pi-hole v6, and the LinuxServer.io
WireGuard image.

## Requirements

- Docker Engine with the Docker Compose plugin
- A Linux host with WireGuard kernel support
- UDP port `51820` open and forwarded to the host

Install Docker Engine and the Compose plugin using the
[official Docker instructions](https://docs.docker.com/engine/install/).

## Setup

1. Copy `.env.example` to `.env` and set a strong `PIHOLE_PASS`.
2. Edit `wireguard.env`:
   - Set `SERVERURL` to the public IP address or DNS name of this server.
   - Adjust `PEERS`, `TZ`, and other WireGuard settings as needed.
   - `PEERDNS=172.20.0.7` points VPN clients to Pi-hole. Keep this value unless
     you also change the static Pi-hole address in `docker-compose.yaml`.
3. Start the stack:

   ```sh
   docker compose up -d
   ```

WireGuard peer configurations and keys are stored in `wireguard-config/`.
View the generated peer details with:

```sh
docker compose logs wireguard
```

Pi-hole and its DNS service are available to containers on this stack's private
network; the DNS and web ports are not published on the host.

## Upgrading

Back up `etc-pihole/`, `etc-dnsmasq.d/`, and `wireguard-config/` before
upgrading. In particular, keep the dnsmasq directory mounted during a migration
from Pi-hole v5 so Pi-hole v6 can migrate its configuration.

Image versions are pinned in `docker-compose.yaml`. To upgrade, change the
relevant image tag to a desired stable release and run:

```sh
docker compose pull
docker compose up -d
```

To refresh only the Pi-hole container after changing its image tag, run
`./updatePihole`.

## Useful commands

```sh
docker compose ps
docker compose logs -f
docker compose exec pihole pihole status
docker compose down
```

`docker compose down` preserves the bind-mounted configuration directories.
Avoid deleting those directories unless you intend to remove the stored
configuration and WireGuard keys.
