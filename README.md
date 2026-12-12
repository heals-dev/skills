# heals skills

Agent skills for heals, self-healing for live systems. The repository is a
Claude Code plugin marketplace; any agent that reads `SKILL.md` files can use
the skills directly.

| Skill | What it does |
|---|---|
| [heals-onboard](plugins/heals/skills/heals-onboard/SKILL.md) | Puts heals on an existing app, end to end, using the skills below in order |
| [heals-integrate](plugins/heals/skills/heals-integrate/SKILL.md) | Connects one service: BEAM probe, Go, Python or Rust SDK, heal-k8s, or ingest |
| [heals-contract](plugins/heals/skills/heals-contract/SKILL.md) | Writes a health contract: what healthy means, measured |
| [heals-runbook](plugins/heals/skills/heals-runbook/SKILL.md) | Writes remedies and runbooks, and what waits for approval |
| [heals-deploy](plugins/heals/skills/heals-deploy/SKILL.md) | Runs a healer: Postgres, certificates, tokens, approvers |
| [heals-verify](plugins/heals/skills/heals-verify/SKILL.md) | Breaks something on purpose and checks heals fixed it |
| [heals-incident](plugins/heals/skills/heals-incident/SKILL.md) | Explains what heals did in an incident, and why |

In Claude Code:

```
/plugin marketplace add heals-dev/skills
/plugin install heals@heals
```

Worked examples to run live in heals-dev/cookbooks.
