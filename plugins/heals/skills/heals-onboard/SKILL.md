---
name: heals-onboard
description: Put heals (self-healing for live systems) on an existing app, end to end. Use when asked to add heals to a project or connect an app to a heals healer. Reads the app, makes a plan per service, then works through the other heals skills in order.
---

# Put heals on an app

heals watches live services and, when one goes bad, brings it back to its last
known-good state, keeping a fix only if the service's health contract holds
again. It responds; it doesn't detect attacks on its own.

## Rules for every step

- Ask before installing anything on a machine, changing CI, or touching
  production. Work on a branch.
- Never enable autopilot or graduation for the user; those are their call.
- Secrets (ingest tokens, approver tokens, keys) never go in code or the chat:
  generate them into files with mode 0600 and say where they are.
- Read the heals repositories for APIs and config keys; don't rely on memory.
  They are listed in each skill.

## Steps

1. **Read the app.** For each service: language and framework, where it
   starts, how it runs (Kubernetes namespace, VM, container, BEAM), what it
   already emits (OpenTelemetry, Prometheus with Alertmanager, logs), what
   usually goes wrong and what a person does about it today.
2. **Plan.** Write a table: service, integration (see heals-integrate), the
   remedies it will offer, what its health contract measures. Show it to the
   user before changing code.
3. **Integrate** each service: heals-integrate.
4. **Health contracts:** heals-contract.
5. **Remedies and runbooks:** heals-runbook.
6. **Run a healer:** heals-deploy.
7. **Prove it:** heals-verify.

Finish with a short report: what was integrated, what is on ingest only,
which remedies wait for approval, what couldn't be measured.
