# pretty-format-yaml and yes

- Finding: The `pretty-format-yaml` hook runs without
  `--preserve-quotes` and strips quotes around `yes`. Kubernetes
  then treats bare `yes` as boolean true, so Deployment args
  `["--appendonly", "yes"]` become `["--appendonly", true]`.
- Evidence: `.pre-commit-config.yaml` passes `--autofix` and
  `--indent 2` only. A client dry-run of two-arg Redis YAML after
  that hook printed `["--appendonly", true]`.
- Scope: `.pre-commit-config.yaml` and Kubernetes YAML args.
- Owner: k8s-manifests pre-commit.
- Review trigger: adding `--preserve-quotes`, or putting `yes`
  in a quoted YAML string that must stay a string.
