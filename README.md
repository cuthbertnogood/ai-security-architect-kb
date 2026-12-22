# AI Security Architect KB

Practical knowledge base for securing AI-agent platforms (multi-agent systems, tool-using agents, MCP, and related stacks).

Markdown wiki covering threat models, architecture principles, and curated references — grounded in [OWASP Agentic](https://genai.owasp.org/), [MITRE ATLAS](https://atlas.mitre.org/), and related public standards.

| | |
| --- | --- |
| **Audience** | Security architects and builders shipping agent platforms |
| **Format** | Markdown docs + resource links |
| **License** | MIT |

## What’s inside

- Threat models (OWASP Agentic Top 10, MITRE ATLAS, …)
- Defense patterns: isolation, least privilege, zero trust for agents
- Notes from real implementations (GitHub Agentic Workflows, OWASP guides)
- Commercial solution examples (Prisma AIRS AI Firewall)
- Practical controls for CLI agents (Cursor / Claude Code) + MCP to production systems
- AI Inventory and Agent Discovery principles (visibility as foundation for protection)
- Links to standards, tools, and research
- Governance, incident response, and fillable templates

## Structure

```
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── docs/
│   ├── 01-overview.md
│   ├── 02-threat-models.md
│   ├── 03-architecture-principles.md
│   ├── 04-identity-and-access.md
│   ├── 05-isolation-sandboxing.md
│   ├── 06-tools-mcp-security.md
│   ├── 07-memory-context.md
│   ├── 08-observability-audit.md
│   ├── 09-governance.md
│   ├── 10-incident-response.md
│   ├── 11-prisma-airs-ai-firewall.md   # commercial AI firewall / MCP policies example
│   ├── 12-cloud-models-and-mcp-controls.md   # risks of cloud models + practical MCP controls for CLI agents
│   └── 13-ai-inventory-discovery.md   # AI Inventory and Agent Discovery principles, risks and controls
├── resources/
│   └── awesome-links.md
└── templates/
    ├── threat-model.md        # fillable threat model (ASI01–ASI10 + ATLAS)
    └── risk-register.md       # risk register with L×I scoring and owners
```

## How to use

1. Start with `docs/01-overview.md` and `docs/02-threat-models.md`.
2. Read architecture principles in `docs/03-architecture-principles.md`.
3. Apply to your stack: identity, sandbox, tools, memory, audit.
4. See commercial example: `docs/11-prisma-airs-ai-firewall.md`.
5. Practical CLI + MCP controls: `docs/12-cloud-models-and-mcp-controls.md`.
6. AI Inventory & Agent Discovery: `docs/13-ai-inventory-discovery.md`.
7. Contribute via Issues / PRs — keep citations to primary sources.
8. Start a threat model with `templates/threat-model.md` and track findings in `templates/risk-register.md`.

## Related projects

- [Awesome Agentic AI Security](https://github.com/natnew/Awesome-Agentic-AI-Security)
- [ai-security-wiki (DASF)](https://github.com/MathBorgess/ai-security-wiki)
- [OWASP Secure Agent Playbook](https://github.com/OWASP/secure-agent-playbook)
- [OWASP AI Exchange](https://owaspai.org/)
- [AI Security Corpus](https://github.com/AnthonyHerman/ai-security-corpus)
- [GitHub Agentic Workflows Security Architecture Spec](https://github.com/github/gh-aw/blob/main/specs/security-architecture-spec.md)

## Key external sources

- OWASP Top 10 for Agentic Applications
- MITRE ATLAS
- NIST AI RMF / Generative AI Profile
- GitHub docs on agentic security
- OWASP GenAI Security Project
- Palo Alto Networks Prisma AIRS (AI Runtime Security)

Full link list: `resources/awesome-links.md`.

---

# База знаний архитектора ИБ: защита платформы AI-агентов

Практическая база знаний по проектированию, оценке и защите платформ AI-агентов (multi-agent, tool-using, MCP и т.д.).

| | |
| --- | --- |
| **Аудитория** | Архитекторы ИБ и разработчики агентных платформ |
| **Формат** | Markdown-вики + ссылки |
| **Лицензия** | MIT |

## Цель

Собрать в одном месте:
- Угрозы и модели угроз (OWASP Agentic Top 10, MITRE ATLAS и др.)
- Архитектурные принципы и паттерны защиты (defense-in-depth, изоляция, least privilege, zero trust для агентов)
- Лучшие практики из реальных реализаций (GitHub Agentic Workflows, OWASP guides, enterprise подходы)
- Примеры коммерческих решений (Prisma AIRS AI Firewall)
- Практические контроли для CLI-агентов (Cursor / Claude Code) + MCP к продуктивным системам
- Принципы AI Inventory и Agent Discovery (видимость как основа защиты)
- Ссылки на источники, стандарты, инструменты и исследования
- Чек-листы, шаблоны и рекомендации для архитектора

## Структура

```
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── docs/
│   ├── 01-overview.md
│   ├── 02-threat-models.md
│   ├── 03-architecture-principles.md
│   ├── 04-identity-and-access.md
│   ├── 05-isolation-sandboxing.md
│   ├── 06-tools-mcp-security.md
│   ├── 07-memory-context.md
│   ├── 08-observability-audit.md
│   ├── 09-governance.md
│   ├── 10-incident-response.md
│   ├── 11-prisma-airs-ai-firewall.md   # пример коммерческого AI-firewall и политик MCP
│   ├── 12-cloud-models-and-mcp-controls.md   # риски облачных моделей + практические контроли MCP для CLI-агентов
│   └── 13-ai-inventory-discovery.md   # принципы AI Inventory и Agent Discovery, риски и контроли
├── resources/
│   └── awesome-links.md
└── templates/
    ├── threat-model.md        # шаблон модели угроз (ASI01–ASI10 + ATLAS)
    └── risk-register.md       # реестр рисков с оценкой L×I и владельцами
```

## Как использовать

1. Начните с `docs/01-overview.md` и `docs/02-threat-models.md`.
2. Изучите архитектурные принципы в `docs/03-architecture-principles.md`.
3. Применяйте к своей платформе: identity, sandbox, tools, memory, audit.
4. Смотрите коммерческий пример: `docs/11-prisma-airs-ai-firewall.md`.
5. Практические контроли CLI + MCP: `docs/12-cloud-models-and-mcp-controls.md`.
6. AI Inventory и Agent Discovery: `docs/13-ai-inventory-discovery.md`.
7. Дополняйте базу — все материалы с ссылками на первоисточники.
8. Начните модель угроз с `templates/threat-model.md`, а находки ведите в `templates/risk-register.md`.

## Примеры похожих баз

- [Awesome Agentic AI Security](https://github.com/natnew/Awesome-Agentic-AI-Security)
- [ai-security-wiki (DASF)](https://github.com/MathBorgess/ai-security-wiki)
- [OWASP Secure Agent Playbook](https://github.com/OWASP/secure-agent-playbook)
- [OWASP AI Exchange](https://owaspai.org/)
- [AI Security Corpus](https://github.com/AnthonyHerman/ai-security-corpus)
- [GitHub Agentic Workflows Security Architecture Spec](https://github.com/github/gh-aw/blob/main/specs/security-architecture-spec.md)

## Ключевые внешние источники

- OWASP Top 10 for Agentic Applications
- MITRE ATLAS
- NIST AI RMF и Generative AI Profile
- Документация GitHub по agentic security
- OWASP GenAI Security Project
- Palo Alto Networks Prisma AIRS

Подробные ссылки — в `resources/awesome-links.md`.

---

*Открыто для дополнений через Issues и Pull Requests.*
