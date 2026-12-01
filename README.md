# dinfra — shared edge for the hobby-apps VM

The one compose stack on the Oracle Cloud VM that owns ports **80/443**:
a single [Caddy](https://caddyserver.com) container terminating HTTPS
(automatic Let's Encrypt certs) and reverse-proxying each domain to its
app's container. App stacks (dtasks, dcash, dlists, …) publish no ports themselves —
they join the shared docker network and get a site block here.

```
Internet ──▶ caddy (this repo, ~/dinfra, ports 80/443)
                │  docker network "web" (external)
                ├── dtasks.dev  → dtasks-app:8000   (~/dtasks compose stack)
                ├── dengi.dev   → dcash-app:8000    (~/dcash compose stack)
                └── dlists.dev  → dlists-app:8000   (~/dlists compose stack)
```

Related repos: [dtasks](https://github.com/evgenii-prusov/dtasks) ·
[dcash](https://github.com/evgenii-prusov/dcash) ·
[dlists](https://github.com/evgenii-prusov/dlists). The VM itself is
provisioned by Terraform in `dtasks/infra/` (candidate to migrate here
someday).

## Layout on the VM

`~/dinfra` is a plain git clone of this repo plus a local `.env`
(copy `.env.example`, fill real domains + ACME email).

One-time prerequisites (already done on the current VM):

```sh
docker network create web
```

## Operating

```sh
cd ~/dinfra
docker compose up -d          # start / apply Caddyfile+compose changes
docker compose logs -f caddy  # watch cert issuance, proxy errors
```

Config changes: edit → push → on the VM `git pull && docker compose up -d`.
(`up -d` restarts caddy only when something changed; a pure Caddyfile edit
can also be reloaded in place:
`docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile`.)

## Adding an app

1. In the app's compose file: no `ports:`, service reachable on the `web`
   network under a **unique alias** (both dtasks and dcash name their
   service `app` internally — the alias is what disambiguates):

   ```yaml
   services:
     app:
       expose: ["8000"]
       networks:
         web:
           aliases: [myapp-app]
   networks:
     web:
       external: true
   ```

2. Here: add a site block to `Caddyfile` + its domain variable to `.env`
   (and `.env.example`).
3. Point the domain's DNS A record at the VM's reserved IP **before**
   `up -d` — Caddy needs it for the ACME challenge; a site block whose DNS
   doesn't resolve here yet will fail-loop cert issuance (harmless to other
   sites, noisy in logs).

## Certificates

Certs live in the `dinfra_caddy-data` volume. During the 2026-07 migration
off dtasks' embedded caddy, the existing cert store was pre-seeded from
`dtasks_caddy-data` (`docker compose create caddy`, then copy volume →
volume with an alpine container), so no re-issuance happened at cutover.
Losing this volume is harmless — Caddy re-obtains certs on next start
(subject to Let's Encrypt rate limits: 50/domain/week — irrelevant at this
scale).

## Rollback (if the edge misbehaves)

The old embedded-caddy volumes in the dtasks project are kept for a while:

```sh
cd ~/dinfra  && docker compose down
cd ~/dtasks && git checkout <pre-migration-sha> -- docker-compose.yml Caddyfile \
            && docker compose up -d
```
