# Manus Skills (Organized)

Browse-friendly view of [`manus-skills-library`](https://github.com/onfire7777/manus-skills-library): the same **770 skills** organized into **14 numbered category folders** for navigation.

## Layout

```
skills/
├── 01-security/                   (134 skills)
├── 02-privacy-compliance/         ( 55 skills)
├── 03-frontend-design/            (113 skills)
├── 04-backend-architecture/       ( 55 skills)
├── 05-devops-infra/               ( 21 skills)
├── 06-ai-prompt-engineering/      ( 32 skills)
├── 07-data-analysis/              ( 16 skills)
├── 08-reasoning-thinking/         ( 72 skills)
├── 09-creativity-innovation/      ( 23 skills)
├── 10-planning-strategy/          ( 68 skills)
├── 11-communication/              ( 25 skills)
├── 12-quality-engineering/        ( 46 skills)
├── 13-meta-skills/                (109 skills)
└── 14-domain-specific/            (  1 skill )
```

Each category folder has its own README listing the skills it contains.

## When to use this repo

- You want to browse skills by category to discover what's available
- You want to read SKILL.md files in your editor without an install step
- You want to mirror the categorization in your own tools

For runnable installs, use the flat library or the marketplace plugins.

## Categories

| # | Browse folder | Plugin name | Skills | Purpose |
|--:|---|---|--:|---|
| 01 | `01-security` | `manus-security` | 134 | Security: pentesting, exploits, hardening, crypto, AppSec/NetSec |
| 02 | `02-privacy-compliance` | `manus-privacy-compliance` | 55 | Privacy and compliance: GDPR/CCPA/HIPAA, DPIAs, AI Act, ISO 27701 |
| 03 | `03-frontend-design` | `manus-frontend-design` | 113 | Frontend and design: UI/UX, web frontend, design systems, accessibility |
| 04 | `04-backend-architecture` | `manus-backend-architecture` | 55 | Backend architecture: APIs, system design, distributed systems, databases |
| 05 | `05-devops-infra` | `manus-devops-infra` | 21 | DevOps and infrastructure: CI/CD, containers, cloud, IaC, SRE |
| 06 | `06-ai-prompt-engineering` | `manus-ai-prompt-engineering` | 32 | AI and prompt engineering: LLM apps, agents, RAG, evals |
| 07 | `07-data-analysis` | `manus-data-analysis` | 16 | Data analysis: analytics, viz, statistics, ML/data pipelines |
| 08 | `08-reasoning-thinking` | `manus-reasoning-thinking` | 72 | Reasoning and thinking: mental models, critical thinking, epistemics |
| 09 | `09-creativity-innovation` | `manus-creativity-innovation` | 23 | Creativity and innovation: creative writing, art, ideation |
| 10 | `10-planning-strategy` | `manus-planning-strategy` | 68 | Planning and strategy: PM, strategic planning, roadmaps, OKRs |
| 11 | `11-communication` | `manus-communication` | 25 | Communication: writing, presentations, facilitation, leadership |
| 12 | `12-quality-engineering` | `manus-quality-engineering` | 46 | Quality engineering: code review, testing, debugging, refactoring |
| 13 | `13-meta-skills` | `manus-meta-skills` | 109 | Meta-skills: skill creation, learning, productivity |
| 14 | `14-domain-specific` | `manus-domain-specific` | 1 | Narrow verticals: medical, legal, finance, scientific domains |

## Companion repos

These three repos hold the **same 770 skills** in different layouts. Use whichever fits your workflow:

| Repo | Role | Layout |
|---|---|---|
| [`manus-skills-library`](https://github.com/onfire7777/manus-skills-library) | **Canonical store** | Flat `skills/<slug>/SKILL.md` |
| [`manus-skills-organized`](https://github.com/onfire7777/manus-skills-organized) | **Browse view** | Numbered category folders `skills/<NN-category>/<slug>/` |
| [`manus-skills-marketplace`](https://github.com/onfire7777/manus-skills-marketplace) | **Install distribution** | Plugin format for Claude Code (`plugins/`) and OpenAI Codex CLI (`ai-codex/plugins/`) |

## Naming convention (consistent across all three repos)

Same 14 category slugs everywhere. Prefix differs only by purpose:

- **Skill slug:** `aes-encryption`, `motion-canvas`, `thinking-bayesian` (kebab-case, no prefix)
- **Browse folder:** `01-security`, `02-privacy-compliance`, ... (numeric prefix sorts naturally for navigation)
- **Plugin identifier:** `manus-security`, `manus-privacy-compliance`, ... (`manus-` namespace prefix for plugin ecosystems)

