---
name: heals-verify
description: Prove heals works on an app, first with heals doctor's smoke heal, then by breaking something on purpose and checking that heals opened an incident, applied the right fix, and kept it only once the health contract held. Use after installing or integrating heals, or to test a runbook.
---

# Prove it

Worked examples: heals-dev/cookbooks `recipes/*/run.sh` and `check.sh`.

Only on a test or staging environment, with the user's go-ahead.

## 1. The loop: heals doctor --smoke

Before breaking anything, run the `heals doctor` command `heals init`
printed, with `--rpc ... --smoke --patient <patient>`. It opens a real
incident, applies a no-op remedy as a signed treatment, and passes only once
the treatment is `kept`. Every line must be `pass`. A `fail` here is an
install problem (heals-deploy), not a runbook problem. The smoke runs at most
once per patient every 10 minutes.

## 2. A real fault

1. Break one thing the runbooks cover (a crash loop, a bad deploy, a poison
   message).
2. Check, with real queries, not by reading logs alone:
   - an incident opened for the right patient and source;
   - the runbook proposed the expected remedy, or asked for approval;
   - the treatment was applied and ended `kept` after the settle window;
   - the service recovered by the contract's own measures.
3. Read the incident report (heals-incident) and confirm it tells the story.
4. Run `heals doctor --rpc ...` again: the intent log chain still verifies.

If a fix fails twice in a few minutes, heals refuses a third try as flapping:
wait before retrying.
