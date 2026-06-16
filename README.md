# fantas-space/skills

A collection of agent skills for [Kiro](https://kiro.dev), Claude Code, Cursor, and Windsurf.

## Available Skills

| Skill | Description | Version |
|---|---|---|
| [trucky-conventions](./skills/trucky-conventions/SKILL.md) | Architecture, naming, CQRS, HTTP handler layout, JWT auth, error handling, DB, and DI conventions for the Trucky Go project | 1.0.0 |

## Installation

### Download a single skill

```bash
curl -o .kiro/skills/trucky-conventions.md \
  https://raw.githubusercontent.com/fantas-space/skills/main/skills/trucky-conventions/SKILL.md
```

### Clone the whole repo and copy

```bash
git clone https://github.com/fantas-space/skills.git
cp skills/skills/trucky-conventions/SKILL.md /path/to/your/project/.kiro/skills/trucky-conventions.md
```

## Skill Format

Each skill follows the [agentskills.io](https://agentskills.io) `SKILL.md` format with YAML frontmatter:

```yaml
---
name: skill-name
version: 1.0.0
description: What this skill does
license: MIT
compatibility: Kiro, Claude Code, Cursor, Windsurf
metadata:
  category: project-conventions
  complexity: beginner|intermediate|advanced
---
```

## Contributing

1. Create a new directory under `skills/`
2. Add a `SKILL.md` with proper frontmatter
3. Add a row to the table in this README
4. Submit a pull request

## License

MIT
