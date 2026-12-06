# Обзор: Защита платформы AI-агентов

## Почему это отдельная дисциплина

Классические LLM-приложения в основном генерируют текст. AI-агенты **планируют, вызывают инструменты, действуют, запоминают и взаимодействуют** с другими системами и агентами. Это расширяет attack surface:

- Доступ к приватным данным + ненадёжный контент + способность действовать = классическая опасная комбинация.
- Агенты часто работают с делегированными привилегиями, short-lived или long-lived credentials, MCP-серверами, памятью (RAG/long-term).
- Ошибки или компрометация одного агента могут каскадировать.

**Принцип least agency**: давать агенту только ту автономию, инструменты и доступ, которые необходимы для конкретной задачи, и только на время задачи.

## Ключевые концепции для архитектора ИБ

| Концепция | Краткое описание | Где подробно |
|-----------|------------------|--------------|
| Threat Model | Модели угроз (OWASP ASI01–ASI10, MITRE ATLAS) | [02-threat-models.md](02-threat-models.md) |
| Defense-in-Depth | Несколько независимых слоёв защиты | [03-architecture-principles.md](03-architecture-principles.md) |
| Zero Trust для агентов | Не доверять агенту по умолчанию, проверять каждый шаг | Архитектурные принципы |
| Isolation | Sandbox, контейнеры, network segmentation | [05-isolation-sandboxing.md](05-isolation-sandboxing.md) |
| Identity & Least Privilege | Собственная identity агента, short-lived scoped tokens | [04-identity-and-access.md](04-identity-and-access.md) |
| Tool / MCP Security | Контроль вызовов инструментов, tool poisoning | [06-tools-mcp-security.md](06-tools-mcp-security.md) |
| Memory & Context | Защита от poisoning | [07-memory-context.md](07-memory-context.md) |
| Observability | Логирование всех действий, аудит | [08-observability-audit.md](08-observability-audit.md) |
| Governance | Роли, approvals, политики | [09-governance.md](09-governance.md) |
| Incident response | Kill switch, forensics | [10-incident-response.md](10-incident-response.md) |
| Шаблоны | Threat model, risk register | [templates/threat-model.md](../templates/threat-model.md), [templates/risk-register.md](../templates/risk-register.md) |

## Рекомендуемый порядок изучения

1. Модели угроз → понять, от чего защищаемся.
2. Архитектурные принципы → как строить защиту.
3. Конкретные домены (identity, isolation, tools, memory).
4. Governance и процессы → [09-governance.md](09-governance.md), шаблоны в `templates/`.
5. Incident response → [10-incident-response.md](10-incident-response.md).

## Связанные стандарты и фреймворки

- **OWASP Top 10 for Agentic Applications 2026** (ASI01–ASI10)
- **OWASP Top 10 for LLM Applications** (пересекается, но агентный фокус шире)
- **MITRE ATLAS** — тактики, техники, кейсы против AI-систем
- **NIST AI Risk Management Framework (AI RMF)** и Generative AI Profile
- Спецификации вроде GitHub Agentic Workflows Security Architecture (формальные гарантии, слои)

Подробнее в соответствующих разделах и [resources/awesome-links.md](../resources/awesome-links.md).
