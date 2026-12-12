---
name: heals-contract
description: Write a heals health contract for a service: what healthy means, measured from crashes, latency, error rate, vitals and heartbeats. Use when defining or changing when heals considers a service healthy, degraded or unknown.
---

# Write a health contract

Source of truth: heals-dev/docs `21-health-contracts.md`, and the contract
section of heals-dev/app `README.md`.

- Measure what users feel: error rate, latency percentiles, throughput, plus
  crashes and supervisors giving up.
- Every rule needs data heals actually receives (probe, SDK vitals, OTLP
  metrics). If a value can't be measured, the verdict is unknown, and heals
  never acts on unknown. Don't fake signals.
- Set the settle window long enough for the service to show a fix held.
- Start lenient and tighten after watching real traffic.
