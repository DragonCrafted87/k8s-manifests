# Plans and specs

Plans and specs are not part of this repository's history.
`docs/plans` and `docs/specs` point at the homelab parent when this
checkout is a submodule. A session does not commit them.

This repository uses Kobold Codex. Skills live in `.agents/skills/`.

## SQLite apps

An app that keeps its data in SQLite follows the Litestream pattern
used by Forgeledger, Jellyfin, Hermes, and MemPalace. The live
database sits on an emptyDir, a Litestream sidecar replicates it to
NFS, and a backup CronJob runs beside it. Copy those manifests
before writing new ones.

## Images

A Dockerfile, or any change to what an image installs, belongs in
the images repository (`docker-images`, the `images` submodule of
homelab). This repository only references the tag.

## Secrets

When the user creates a secret, give the command that reads the
value without echo and without shell quoting, for example:

```sh
read -rs PW && printf %s "$PW" |
  kubectl -n <ns> create secret generic <name> \
    --from-file=<key>=/dev/stdin
unset PW
```

Then check the stored value's length against the expected length
without printing the value.
