# Homelab

Docker Compose stacks are split across three Doco-CD targets. AdGuard Home runs
separately on [K3s](#adguard-home-on-k3s). Start with the target below when
changing a service or investigating a deployment.

## Where each stack runs

The links open the Compose files. Ports are **host ports**, not container ports.
`local` means loopback only. `all` means the mapping does not specify a host IP;
it does not tell you whether a firewall allows access.

| Doco-CD target | Stack | Host port | What to check before changing it |
| --- | --- | --- | --- |
| [Default](.doco-cd.yml) | [Glance](docker/glance/compose.yml) | local 8080 | [Dashboard](docker/glance/config/glance.yml) includes the [speed test widget](docker/glance/config/speedtest.yml). Icons live in [assets](docker/glance/assets/). |
| Default | [Dozzle](docker/dozzle/compose.yml) | local 8888 | This is the web UI, not an agent. Check the Docker socket and certificate mounts. |
| Default | [Baby Buddy](docker/babybuddy/compose.yml) | local 8000 | The `data` volume mounts at `/config`. |
| [Private](.doco-cd.private.yml) | [Pocket ID](docker/pocket-id/compose.yml) | local 1411 | The `data` volume mounts at `/app/data`. |
| Private | [Headscale](docker/headscale/compose.yml) | local 8080, 9090 | Config and state live on the host under `/opt/headscale/conf` and `/opt/headscale/lib`. |
| [Public](.doco-cd.public.yml) | [Mealie](docker/mealie/compose.yml) | local 9925 | The `data` volume mounts at `/app/data/`. |
| Public | [Atuin](docker/atuin/compose.yml) | local 8888 | [Server settings](docker/atuin/config/server.toml) and the PostgreSQL `database` volume are separate. |
| Public | [Uptime Kuma](docker/uptime-kuma/compose.yml) | local 3001 | Check `/run/user/1000/docker.sock` on the host. |
| Public | [Karakeep](docker/karakeep/compose.yml) | all 3000 | The web app and Meilisearch use separate volumes. Chrome runs alongside them. |
| Public | [IT-Tools](docker/it-tools/compose.yml) | local 8080 | The host forwards to container port 80. |
| Private + Public | [Dozzle agent](docker/dozzle-agent/compose.yml) | all 7007 | Both entries are named `dozzle`, but select `private.enc.env` and `public.enc.env` respectively. |

**Don't start every stack on one host.** Glance, Headscale and IT-Tools all use
`127.0.0.1:8080`. Dozzle and Atuin both use `127.0.0.1:8888`.

### Stacks outside these manifests

- [Immich](docker/immich/compose.yml) publishes port 2283 and requests NVIDIA
  devices. Verify `UPLOAD_LOCATION` and `DB_DATA_LOCATION` resolve to **distinct,
  persistent host directories** before starting it. Both fall back to `/tmp`.
  If an existing library looks empty, check the mounted paths before importing
  photos or initializing a database.
- [Test](docker/test/compose.yml) publishes nginx on host port 8123.

Neither stack appears in the three Doco-CD files. A merged Compose change alone
is not evidence that either stack was redeployed.

## Change a Docker stack

1. Edit `docker/<stack>/compose.yml`. For a new stack, add a `working_dir` entry
   to the intended Doco-CD file if that target should deploy it. Check port
   conflicts on that target, not across the whole repository.
2. Validate from the repository root. For example, to check Glance:

   ```sh
   docker compose -f docker/glance/compose.yml config --quiet
   ```

   To check every stack without starting containers or printing resolved values:

   ```sh
   for file in docker/*/compose.yml; do
     printf 'Checking %s\n' "$file"
     docker compose -f "$file" config --quiet || exit 1
   done
   ```

3. Review warnings about missing variables. Compose validation does not decrypt
   SOPS files, verify host mounts or test that the application starts. Keep
   tracked `*.enc.env` and `*.enc.pem` files encrypted. Stage only the intended
   paths and inspect `git diff --cached --stat` before committing.
4. After merge, check the correct deployment trigger and the running service.
   The **default** target polls; a webhook is not expected. **Private** and
   **public** select `main` and filter webhooks to `refs/heads/main`.

### If a change didn't take effect

| Symptom | First check |
| --- | --- |
| Merge succeeded, but the old version is running | Compare the target's last deployed revision with `main`. For the default target, check the last poll. For private or public, check delivery of the `main` webhook. |
| Dozzle shows the wrong host or no logs | Check `working_dir` first: `docker/dozzle` is the UI; `docker/dozzle-agent` is the remote collector. Verify the agent's target-specific environment file and `DOCKER_SOCK` path. |
| A variable is empty despite an `env_file` entry | Compose expands `${…}` in the manifest before the container starts. Check the deployment's interpolation inputs, not just the service's `env_file`. Atuin's database connection is one example. |
| A dependency has no update PR | Check the [Renovate dashboard](https://github.com/jtcleek/homelab/issues/1) for lookup failures, then check the exclusions below. |

## Automated updates

[Docker CI](.github/workflows/docker-ci.yml) runs on `docker/**` changes and
checks `docker/*/compose*.yml`. [Renovate](.github/renovate.json) uses the
narrower `docker/*/compose.yml` pattern for patch, pin and digest automerge.
Use **`compose.yml`**, not `compose.yaml`, to match both. A passing build job
is not a startup test for services that pull prebuilt images.

Renovate skips PostgreSQL in Atuin and skips Valkey and PostgreSQL in Immich.
Review those images separately when upgrading the applications.

## AdGuard Home on K3s

The [Deployment](k3s/adguard/deployment.yaml) runs one replica in the
[adguard namespace](k3s/adguard/namespace.yaml). Its [two Longhorn claims](k3s/adguard/pvc.yaml)
store configuration (`adguard-conf-pvc`) and working data (`adguard-work-pvc`).
The [LoadBalancer Service](k3s/adguard/service.yaml) exposes DNS on TCP and UDP
53, the web interface on 80 and initial setup on 3000.

For a DNS outage, confirm the cluster context before inspecting the workload:

```sh
kubectl config current-context
kubectl -n adguard get pods,pvc,svc -o wide
kubectl -n adguard describe deployment adguard-deployment
```

Check that both claims are `Bound`, the pod is ready and `adguard-home` has an
external address. If the pod is pending, inspect its events for volume or
scheduling errors before restarting it. With one replica, a restart interrupts DNS.
