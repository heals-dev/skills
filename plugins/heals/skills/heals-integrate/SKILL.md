---
name: heals-integrate
description: Connect one service to a heals healer in the way that service is written. Use when adding the heals BEAM probe or the Go, Python or Rust SDK to a service, wiring a Kubernetes workload to heal-k8s, or sending a service's OpenTelemetry or Alertmanager alerts to heals ingest.
---

# Connect a service to heals

Pick the smallest change that gives heals what it needs:

| Service | Integration | Reference |
|---|---|---|
| Already sends OpenTelemetry or Alertmanager alerts | heals HTTP ingest with a token; no code change | references/ingest.md |
| Kubernetes workload | heal-k8s: rollback, scale, restart, flag flip, isolation; no code change | references/k8s.md |
| Elixir or Erlang app | BEAM probe in the supervision tree | references/beam.md |
| Go service | sdk-go | references/go.md |
| Python service | sdk-py | references/python.md |
| Rust service | sdk-rs | references/rust.md |

Ingest and heal-k8s give signals and cluster-level remedies. Add an SDK or the
probe only where a service needs its own remedies, such as quarantining a
message, reloading config or opening a circuit.

Read only the reference that applies. Then write the change in the
codebase's own patterns: its config loading, logging, startup and error
types. Each link needs a patient name, a client certificate, the healer's
address and its public signing key, all from config.

Not published yet: the SDKs and heal_probe aren't on package registries.
Vendor them from source as heals-dev/cookbooks `polyglot-shop` does, and say
so in the change.
