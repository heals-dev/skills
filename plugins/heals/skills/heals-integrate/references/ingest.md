# heals ingest (no code change)

Source of truth: heals-dev/app `README.md`, sections on HTTP ingest.

- OTLP over HTTP (logs, traces, metrics) and the Alertmanager webhook.
- Each sender gets a token, listing the patients it may report for.
- Every alert names its patient with the `heals_patient` label; a notification
  that mixes patients is split per patient.
- Ingest gives signals only. Remedies still come from heal-k8s, an SDK or the
  probe.
- Worked example: heals-dev/cookbooks `recipes/*/` (Falcosidekick and
  Prometheus into Alertmanager, then into heals).
