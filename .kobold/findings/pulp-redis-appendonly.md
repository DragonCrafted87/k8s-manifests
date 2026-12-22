# Pulp Redis appendonly

- Finding: Redis 7.4.12 rejects the process argument
  `--appendonly=yes` with `Bad directive`. Pulp Redis reads
  `appendonly yes` from ConfigMap `pulp-redis`, mounted at
  `/etc/redis/redis.conf`.
- Evidence: On 2026-12-22 the 7.4.12 pod CrashLooped with
  `FATAL CONFIG FILE ERROR ... 'appendonly=yes' Bad directive`.
  `manifests/01_infrastructure/pulp/21_redis.yml` now starts
  Redis with args `/etc/redis/redis.conf`. A client dry-run of
  that file prints args `["/etc/redis/redis.conf"]`.
- Scope: `manifests/01_infrastructure/pulp/21_redis.yml`.
- Owner: Pulp Redis.
- Review trigger: a Redis image bump, or a change to the Redis
  args or ConfigMap.
