# heal-k8s

Source of truth: heals-dev/app `probes/heal_k8s/README.md` and
`probes/heal_k8s/deploy/rbac.yaml`.

- Runs in the cluster with its own certificate (`spiffe://heals.dev/probe/k8s`).
- `--patients name=namespace;...`: one namespace per patient; it only watches
  and acts there, with one RoleBinding per namespace.
- Remedies: rollback_rollout, scale, restart, set_flag (a labelled
  ConfigMap), isolate_workload (NetworkPolicy).
- Its RBAC must include what each remedy checks; rollback reads
  NetworkPolicies, for example.
- Worked example: heals-dev/cookbooks `polyglot-shop/deploy/heal-k8s.yaml`.
