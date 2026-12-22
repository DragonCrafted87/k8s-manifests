# NFS Postgres Recreate

- Finding: Pulp Postgres and Authentik Postgres keep PGDATA on
  hoard-drake NFS. RollingUpdate starts a second writer on that
  directory. Both Deployments use strategy Recreate.
- Evidence: On 2026-12-22 a RollingUpdate started Postgres 16.16
  while 16.15 still held `/srv/data/pulp/postgres`. The new
  process then failed with `invalid resource manager ID 30`.
  `manifests/01_infrastructure/pulp/20_postgres.yml` and
  `manifests/01_infrastructure/authentik/20_postgres.yml` set
  `strategy.type: Recreate`. Pulp Redis uses the same strategy.
- Scope: those three Deployments.
- Owner: Pulp and Authentik storage.
- Review trigger: moving PGDATA off NFS, or changing either
  Deployment strategy.
