# fl-git clone memory

- Finding: An SSH clone of `DMF/models-and-scans` runs
  `git-upload-pack` in the `sshd` container. That container was
  OOMKilled at a 128Mi limit. The HTTPS path packs in the `fl-git`
  container, and `fl-git` then holds the pack in memory. Both
  containers now have an 8Gi memory limit.
- Evidence: On 2026-12-23 the live pod
  `fl-git-dbff87878-g5qzp` showed `sshd` last state `OOMKilled`,
  exit 137, restart count 9, limit 128Mi. A clone of
  `ssh://git@forgeledger.stealthdragonland.net:2222/DMF/models-and-scans.git`
  failed with `early EOF` and left `sshd` `OOMKilled` again. The
  bare repo pack is 209.18 MiB. After the limits were raised to
  8Gi, the same SSH clone succeeded and `sshd` `memory.peak` was
  165330944\. `git pack-objects --all` of that repo in the `fl-git`
  container wrote a 255839207-byte pack and `memory.peak` was
  274554880\. `crates/fl-git/src/http.rs` reads the CGI pack with
  `wait_with_output` and copies the body again into the response.
- Scope: `manifests/forgeledger/30_git_deployment.yml` and the
  live `fl-git` Deployment.
- Owner: Forgeledger git hosting.
- Review trigger: changing either container memory limit, or
  changing `fl-git` so the HTTPS pack is streamed.
