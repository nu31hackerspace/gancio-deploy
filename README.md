# Gancio Deploy

Deploys the official [Gancio](https://gancio.org) v2 beta image (`cisti/gancio:2.0.0-beta.12`) as a Docker Swarm stack. The database is an external managed Azure PostgreSQL instance, configured with `DB_*` settings.

## Files

- `docker-stack.yml`: Swarm stack
- `.github/workflows/publish.yml`: deploy workflow

## Requirements

- Swarm host with the external network `infra_reverse-proxy` and a reverse proxy (Caddy) routing to `gancio_app:13120`:

  ```caddyfile
  events.nu31.space {
      reverse_proxy * gancio_app:13120
  }
  ```
- An empty database on Azure PostgreSQL (fresh instance, no data migration), with the Swarm host allowed through the server firewall.

## GitHub configuration

Secrets:

- `ROOT_SSH_PRIVATE_KEY`: SSH key for the Swarm host
- `DB_PASSWORD`: database password
- `NUXT_SESSION_PASSWORD`: random string (`openssl rand -base64 32`)

Variables:

- `HOST`, `USERNAME`: SSH target
- `BASE_URL`: e.g. `https://events.nu31.space`
- `DB_HOST`: e.g. `<server>.postgres.database.azure.com`
- `DB_DATABASE`, `DB_USERNAME`: database name and user

## Deploy

Push to `main` or run the workflow manually, then complete the first-run setup in the browser. Data, uploads and logs are kept in the `gancio-data` volume (`/app/data`). To pin a version, change the image tag in `docker-stack.yml`.
