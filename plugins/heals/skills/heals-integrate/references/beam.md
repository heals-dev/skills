# BEAM probe (Elixir, Erlang)

Source of truth: heals-dev/app `libs/heal_probe` and `patients/patient_zero`
(a reference app with fault switches).

- Add heal_probe to the supervision tree with the patient's config.
- Remedies are modules on the probe's allow-list; restart_child refuses the
  probe's own tree and other applications.
- Vitals and telemetry rules turn existing :telemetry events into signals.
- Worked example: heals-dev/cookbooks `polyglot-shop/orders`.
