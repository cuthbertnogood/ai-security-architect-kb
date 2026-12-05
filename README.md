# База знаний архитектора ИБ: Защита платформы AI-агентов

**Версия**: 0.1 (черновик)  
**Дата создания**: 2026-12-05  
**Автор**: Andrey Lezhnin (cuthbertnogood)  
**Назначение**: Практическая база знаний для архитектора информационной безопасности по проектированию, оценке и защите платформ AI-агентов (агентных систем, multi-agent, tool-using, MCP и т.д.).

## Цель

Собрать в одном месте:
- Угрозы и модели угроз (OWASP Agentic Top 10, MITRE ATLAS и др.)
- Архитектурные принципы и паттерны защиты (defense-in-depth, изоляция, least privilege, zero trust для агентов)
- Лучшие практики из реальных реализаций (GitHub Agentic Workflows, OWASP guides, enterprise подходы)
- Ссылки на источники, стандарты, инструменты и исследования
- Чек-листы, шаблоны и рекомендации для архитектора

База ведётся на GitHub для совместного редактирования, версионирования и удобного поиска.

## Структура

```
├── README.md                  # Этот файл
├── CONTRIBUTING.md
├── docs/
│   ├── 01-overview.md
│   ├── 02-threat-models.md
│   ├── 03-architecture-principles.md
│   ├── 04-identity-and-access.md
│   ├── 05-isolation-sandboxing.md
│   ├── 06-tools-mcp-security.md
│   ├── 07-memory-context.md
│   ├── 08-observability-audit.md
│   └── 09-governance.md
├── resources/
│   └── awesome-links.md
└── templates/                 # (будущие шаблоны threat models, risk registers)
```

## Как использовать

1. Начните с `docs/01-overview.md` и `docs/02-threat-models.md`.
2. Изучите архитектурные принципы в `docs/03-architecture-principles.md`.
3. Применяйте к своей платформе: identity, sandbox, tools, memory, audit.
4. Дополняйте базу — все материалы с ссылками на первоисточники.

## Примеры реализаций подобных баз знаний

- [Awesome Agentic AI Security](https://github.com/natnew/Awesome-Agentic-AI-Security) — структурированная карта рисков, атак, защит, паттернов.
- [ai-security-wiki (DASF)](https://github.com/MathBorgess/ai-security-wiki) — связанный Markdown-вики + MCP + граф знаний.
- [OWASP Secure Agent Playbook](https://github.com/OWASP/secure-agent-playbook) — playbooks, skills, agents для security-задач.
- [OWASP AI Exchange](https://owaspai.org/) / GitHub-репозиторий — living documents по AI security.
- [AI Security Corpus](https://github.com/AnthonyHerman/ai-security-corpus) — большая коллекция ссылок.
- [GitHub Agentic Workflows Security Architecture Spec](https://github.com/github/gh-aw/blob/main/specs/security-architecture-spec.md) — формальная спецификация с гарантиями.

## Источники и предыдущая информация проекта

На момент создания базы (декабрь 2026) в проектной памяти и файлах workspace не было накопленной специфичной информации по конкретной платформе. База стартует с публичных стандартов, исследований и best practices. Все новые материалы проекта будут добавляться с указанием источников.

**Ключевые внешние источники (актуально на 2026):**
- OWASP Top 10 for Agentic Applications 2026 (опубликован ~9 декабря 2025)
- MITRE ATLAS (Adversarial Threat Landscape for AI Systems)
- NIST AI RMF и Generative AI Profile
- Документация и блоги GitHub по agentic security
- OWASP GenAI Security Project

Подробные ссылки — в `resources/awesome-links.md` и соответствующих документах.

---

*База открыта для дополнений. Используйте Issues и Pull Requests.*
