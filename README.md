# heals skills

Agent skills for heals, self-healing for live systems. The repository is a
Claude Code plugin marketplace; any agent that reads `SKILL.md` files can use
the skills directly.

| Skill | What it does |
|---|---|
| [heals-onboard](plugins/heals/skills/heals-onboard/SKILL.md) | Puts heals on an existing app: picks the probe or SDK per service, writes the integration in the app's style, sets up a healer, and proves it by breaking something on purpose |

In Claude Code:

```
/plugin marketplace add heals-dev/skills
/plugin install heals@heals
```

Worked examples to run live in heals-dev/cookbooks.
