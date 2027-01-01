# Homelab

Each Docker stack lives in `docker/<stack>/compose.yml`. Keep this filename so
Docker CI and the Renovate automerge rule both cover the stack.

## Check a change locally

From the repository root, with Docker Compose installed:

```sh
for stack in docker/*/compose.yml; do
  docker compose -f "$stack" config --quiet || exit 1
done
```

This checks Compose configuration without printing resolved values. It does
not test connectivity, decrypt secrets or start containers. Supply any required
interpolation variables separately; investigate warnings before deploying.

## Before deploying

- Check `.doco-cd.yml`, `.doco-cd.private.yml` and `.doco-cd.public.yml` for
  the intended working directories and environment files. These are separate
  deployment targets, not a list of stacks to start together on one host.
- Keep SOPS files encrypted in Git. Check host paths, Docker socket locations
  and port bindings against the target host.
- For Immich, set `UPLOAD_LOCATION` and `DB_DATA_LOCATION` to distinct,
  persistent host directories before starting Compose. Both default to `/tmp`
  if unset. Verify backups and existing mounts before changing either path.
- AdGuard lives under `k3s/adguard/`. It needs the `adguard` namespace,
  Longhorn storage for both claims and a load balancer for the Service.
