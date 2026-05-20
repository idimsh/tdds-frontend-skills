# Agent Skills

Portable SKILL.md-based frontend skills for Codex, Claude, and other AI coding agents.

## Skills

| Skill | Description |
|---|---|
| `a11y-check-local` | Run instant WCAG 2.2 accessibility audits on a live local dev server and fix violations |
| `next-react-fixing-patterns` | Pre-delivery checklist and diagnostic guide for UI work in Next.js, React, and other web projects |
| `umami-analytics-web` | Implement privacy-first Umami Analytics v3 tracking, custom events, revenue, funnels, pixels, links, and GA4 migration guidance for web projects |

## Install

```bash
# All skills
npx skills add idimsh/tdds-frontend-skills -y

# Single skill
npx skills add idimsh/tdds-frontend-skills -y --skill a11y-check-local
npx skills add idimsh/tdds-frontend-skills -y --skill next-react-fixing-patterns
npx skills add idimsh/tdds-frontend-skills -y --skill umami-analytics-web
```

## Structure

Each skill is a directory with a `SKILL.md` file:

```text
skill-name/
  SKILL.md
```

## License

[MPL 2.0](LICENSE) — in a nutshell:

| | |
|---|---|
| **Can** | Use commercially, modify, distribute, use privately, use patent claims |
| **Must** | Disclose source of modified files, include license, include copyright |
| **Cannot** | Use trademarks, hold liable |

Modified files must stay under MPL 2.0. New files you add can use any license.
