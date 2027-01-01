# Homelab service map

[Default](#default) · [Private](#private) · [Public](#public) · [Other Docker stacks](#other-docker-stacks) · [K3s](#k3s)

Ports are `host → container`. **Local** means loopback only. A dash means no published port.

## Default

[.doco-cd.yml](.doco-cd.yml) · Polling

| Stack | Compose service | Container name | Ports |
| --- | --- | --- | --- |
| [glance](docker/glance/compose.yml) | `glance` | `glance` | Local `8080 → 8080` |
| [dozzle](docker/dozzle/compose.yml) | `dozzle` | `dozzle` | Local `8888 → 8080` |
| [babybuddy](docker/babybuddy/compose.yml) | `babybuddy` | `babybuddy` | Local `8000 → 8000` |

## Private

[.doco-cd.private.yml](.doco-cd.private.yml) · Webhook: `main`

| Stack | Compose service | Container name | Ports |
| --- | --- | --- | --- |
| [pocket-id](docker/pocket-id/compose.yml) | `pocket-id` | `pocket-id` | Local `1411 → 1411` |
| [headscale](docker/headscale/compose.yml) | `headscale` | `headscale` | Local `8080 → 8080`, Local `9090 → 9090` |
| [dozzle-agent](docker/dozzle-agent/compose.yml) | `dozzle-agent` | `dozzle-agent` | `7007 → 7007` |

## Public

[.doco-cd.public.yml](.doco-cd.public.yml) · Webhook: `main`

| Stack | Compose service | Container name | Ports |
| --- | --- | --- | --- |
| [mealie](docker/mealie/compose.yml) | `mealie` | `mealie` | Local `9925 → 9000` |
| [atuin](docker/atuin/compose.yml) | `atuin` | `atuin-server` | Local `8888 → 8888` |
| [atuin](docker/atuin/compose.yml) | `db` | `atuin-database` | — |
| [uptime-kuma](docker/uptime-kuma/compose.yml) | `uptime-kuma` | `uptime` | Local `3001 → 3001` |
| [karakeep](docker/karakeep/compose.yml) | `web` | Compose-generated | `3000 → 3000` |
| [karakeep](docker/karakeep/compose.yml) | `chrome` | Compose-generated | — |
| [karakeep](docker/karakeep/compose.yml) | `meilisearch` | Compose-generated | — |
| [dozzle-agent](docker/dozzle-agent/compose.yml) | `dozzle-agent` | `dozzle-agent` | `7007 → 7007` |
| [it-tools](docker/it-tools/compose.yml) | `it-tools` | `it-tools` | Local `8080 → 80` |

## Other Docker stacks

Not listed in the three Doco-CD manifests. Host placement is not recorded here.

| Stack | Compose service | Container name | Ports |
| --- | --- | --- | --- |
| [immich](docker/immich/compose.yml) | `immich-server` | `immich_server` | `2283 → 2283` |
| [immich](docker/immich/compose.yml) | `immich-machine-learning` | `immich_machine_learning` | — |
| [immich](docker/immich/compose.yml) | `redis` | `immich_redis` | — |
| [immich](docker/immich/compose.yml) | `database` | `immich_postgres` | — |
| [test](docker/test/compose.yml) | `test` | `test` | `8123 → 80` |

## K3s

| Namespace | Deployment | Container | Service | Ports |
| --- | --- | --- | --- | --- |
| [adguard](k3s/adguard/namespace.yaml) | [adguard-deployment](k3s/adguard/deployment.yaml) | `adguard-home` | [adguard-home](k3s/adguard/service.yaml) | DNS `53` TCP/UDP · Web `80` · Setup `3000` |
