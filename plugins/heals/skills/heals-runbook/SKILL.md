---
name: heals-runbook
description: Write heals remedies and runbooks: which symptom gets which fix, how reversible each step is, and what must wait for a person's approval. Use when adding or changing what heals does about a problem.
---

# Write remedies and runbooks

Source of truth: heals-dev/docs `16-how-it-works.md`,
`18-approvals-and-heal-modes.md`; worked examples in heals-dev/cookbooks
`polyglot-shop/healer/*.exs`.

- Start from what a person does today when this breaks. Each step becomes a
  remedy on the allow-list.
- Be honest about reversibility and blast radius: they decide the level, and
  the level decides whether a step runs on its own or waits for approval.
- Name the executor and the senders as exact principals
  (`patient:<name>`, `probe:k8s`), so one service's probe can't trigger
  another's remedies.
- Fix the root: put the runbook on the service that broke, not on the ones
  hurt by it.
- Signals from security tools are security events: never healed without
  approval (heals-dev/docs `23-security-response.md`).
- Approver counts are the operator's setting; don't pick them for the user.
