# Gancio Deploy

Builds the latest [Gancio](https://framagit.org/les/gancio) (v2, upstream `master`) and deploys it as a Docker Swarm stack. The database is an external managed Azure PostgreSQL instance, configured with a single connection URL.

## Files

- `docker-stack.yml`: Swarm stack
- `.github/workflows/publish.yml`: build, push and deploy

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

- `HOST`, `USERNAME`, `ROOT_SSH_PRIVATE_KEY`: SSH access to the Swarm host (`HOST` and `USERNAME` are read as repository variables by the workflow)
- `DATABASE_URL`: e.g. `postgres://user:password@<server>.postgres.database.azure.com:5432/gancio?sslmode=require`
- `BASEURL`: e.g. `https://events.nu31.space`
- `NUXT_SESSION_PASSWORD`: random string of 32+ characters
- `LOG_LEVEL` (optional)

Variables (optional): `GANCIO_REPOSITORY`, `GANCIO_REF` (default `master`; set a tag to pin).

## Deploy

Push to `main`, or run the workflow manually (optionally with a `gancio_ref` input). Then open the site and complete the first-run setup. Uploads are kept in the `gancio-data` volume.
