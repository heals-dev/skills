---
name: heals-deploy
description: Run a heals healer for an app: Postgres, mutual TLS certificates, ingest tokens and approvers. Use when installing or configuring a healer on a machine or cluster.
---

# Run a healer

Source of truth: heals-dev/app `README.md` (configuration, environment
variables, certificates), and heals-dev/docs roadmap for install paths.

Ask the user where it should run, and get approval before installing.

- Postgres for the healer's state and its intent log.
- Certificates: a CA, one for the healer (its address as a name), one per
  patient (`spiffe://heals.dev/patient/<name>`), one for heal-k8s.
- The intent-log key and every token: random, in files with mode 0600.
- Ingest tokens per sender, each listing its patients.
- Approvers: personal tokens or OIDC; how many approvals each level needs is
  the operator's choice.
- Start in assist mode.

heals has no packaged install yet (Docker Compose, Helm and packages are
planned). Until then follow the app README. Check it first: once a packaged
path exists, use that.
