---
name: heals-onboard
description: Put heals (self-healing for live systems) on an existing app. Use when asked to add heals to a project, connect services to a heals healer, write their remedies, health contract and runbooks, or deploy a healer for them. Reads the app, picks the right probe or SDK per service, writes the integration in the app's own style, sets up a healer, and proves it by breaking something on purpose.
---

# Put heals on an app

heals watches live services, and when one goes bad it brings it back to its
last known-good state, keeping a fix only if the service's health contract
holds again. It responds; it doesn't detect attacks on its own.

The sources of truth are the heals repositories. Read them; don't rely on
memory for APIs or config keys:

| Repository | Read for |
|---|---|
| heals-dev/app | `README.md` (healer config, ingest, approvals, env vars), `probes/heal_k8s/README.md`, `libs/heal_probe` (BEAM probe) |
| heals-dev/sdk-go, sdk-py, sdk-rs | each `README.md`: link setup, remedies, signals, vitals |
| heals-dev/docs | `16-how-it-works.md`, `21-health-contracts.md`, `18-approvals-and-heal-modes.md`, `23-security-response.md` |
| heals-dev/cookbooks | `polyglot-shop/` as a worked example in four languages; `recipes/` for break-and-check scripts |

## Rules

- Ask before installing anything on a machine, changing CI, or touching
  production. Work on a branch.
- Remedies go on the app's allow-list only if they are safe to run without a
  person: reversible, or forward-only with a tiny blast radius. Anything else
  waits for approval. Never enable autopilot or graduation for the user.
- Secrets (ingest tokens, approver tokens, keys) never go in code or in the
  chat: generate them into files with mode 0600 and say where they are.
- Unknown is not bad: if a health signal can't be measured, the contract says
  unknown and heals does nothing. Don't fake signals to make a demo work.

## 1. Read the app

For each service, write down:
- language and framework, and where it starts (main, application, supervisor);
- how it runs: Kubernetes (which namespace), a VM, a container, the BEAM;
- what it already emits: OpenTelemetry, Prometheus with Alertmanager, logs;
- what typically goes wrong (incidents, crash loops, queues, deploys), and
  what a person does about it today. These become the remedies.

## 2. Pick the integration per service

| Service | Integration |
|---|---|
| Elixir or Erlang app | BEAM probe (`heal_probe`), in the app's supervision tree |
| Go, Python or Rust service | that language's SDK; remedies are functions in the service |
| Kubernetes workload | heal-k8s: rollback, scale, restart, flag flip, isolation; no code change |
| Already sends OpenTelemetry or Alertmanager alerts | HTTP ingest with a token: signals without code change; remedies still need an SDK or heal-k8s |

Prefer the smallest change: ingest and heal-k8s before code; an SDK only where
a service needs its own remedies (quarantine a message, reload config, open a
circuit).

The SDKs and heal_probe are not published to package registries yet: vendor
them from source the way `cookbooks/polyglot-shop` does (a Go `replace`, a
Rust path dependency, `pip install` from the checkout, a Mix path
dependency), and say so in the change.

## 3. Write the integration the app's way

Match the codebase's existing patterns (its config loading, its logging, its
dependency injection, its error types). Per service:
- set up the link to the healer where the service starts, with its patient
  name, certificate and the healer's address and public key from config;
- register remedies on the allow-list with honest reversibility and blast
  radius, each with its undo when it has one;
- emit the signals the contract needs (crashes, vitals, heartbeats) if they
  aren't already covered by ingest.

Then write, next to the healer's config:
- a health contract per patient (`21-health-contracts.md`): what healthy
  means, measured;
- runbooks: which symptom gets which remedies, with the executor and the
  senders named as exact principals (see `polyglot-shop/healer/*.exs`).

## 4. Deploy the healer

Ask the user where it should run. Today heals has no packaged install yet:
follow the app README to run the healer with Postgres, make the certificates
(mutual TLS, one per patient, the healer's own), set an ingest token per
sender, and set approvers. Use the packaged install paths (Docker Compose,
Helm, packages) instead once they exist; check the app README first.

## 5. Prove it

Break something on purpose, the way `cookbooks/recipes/*/run.sh` do, and check:
- an incident opens for the right patient;
- the runbook proposes the right remedy (or asks for approval when it should);
- the fix is applied and kept only after the contract holds;
- the incident report (`mix healer.learning report <id>`) tells the story.

Report what was integrated, what was left on ingest only, which remedies wait
for approval, and anything that couldn't be measured.
