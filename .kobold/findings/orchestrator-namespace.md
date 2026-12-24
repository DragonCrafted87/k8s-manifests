# Orchestrator namespace

- Finding: The live orchestrator and its run pods are in namespace
  `forgeledger`. Namespace `forgeledger-runners` is gone. The
  orchestrator Role can manage pods, Secrets, and ServiceAccounts
  in `forgeledger`, and it cannot read Deployments.
- Evidence: On 2026-12-24, `kubectl apply` of
  `manifests/forgeledger/50_orchestrator.yml` created Deployment
  `fl-orchestrator` in `forgeledger`. Pod
  `fl-orchestrator-58566f4bd7-rk9ph` became Ready. `runner_health`
  read `1|forgeledger|Kubernetes API reachable, namespace forgeledger`.
  `kubectl get ns forgeledger-runners` returned NotFound.
  `kubectl auth can-i get deployments`
  `--as=system:serviceaccount:forgeledger:fl-orchestrator`
  `-n forgeledger` printed `no`.
- Scope: `manifests/forgeledger/50_orchestrator.yml` and the live
  orchestrator Deployment.
- Owner: Forgeledger runner deployment.
- Review trigger: moving the orchestrator or run pods to another
  namespace, or granting the orchestrator ServiceAccount Deployment
  permissions.
