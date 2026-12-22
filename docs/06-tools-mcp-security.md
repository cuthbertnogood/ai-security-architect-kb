# Инструменты, MCP и supply-chain для агентов

## Ключевые риски

- **Tool misuse** (ASI02): разрешённый инструмент используется вредно — удаление данных, exfil, runaway loops.
- **Agentic supply chain** (ASI04): компрометация MCP-серверов, плагинов, tool descriptors, prompt packs.
- **Tool / descriptor poisoning**: в описании инструмента скрыты инструкции, меняющие поведение агента.

## Принципы

- **Per-tool least privilege**: scopes, rate limits, allowlists действий и целевых ресурсов.
- **Policy enforcement point** перед вызовом: dry-run или подтверждение для destructive operations.
- **Pinning и integrity**: фиксированные версии MCP/плагинов, проверка дескрипторов при обновлении.
- **Review tool descriptors** так же строго, как код: они попадают в контекст модели как trusted NL.

## MCP-specific

- Отдельный gateway или прокси для MCP с аутентификацией и логированием.
- Ограничить список подключённых серверов по allowlist на хосте агента.
- Не смешивать production credentials с экспериментальными MCP в одной сессии.

## Практики

- Разделить read-only и write-capable tools в разные profiles.
- Human approval для high-impact tool chains.
- Мониторинг аномальных паттернов вызовов (частота, новые endpoints).

**Связь с угрозами**: ASI02, ASI04, indirect prompt injection через tool output.

**Источники**: OWASP Top 10 for Agentic Applications (ASI02, ASI04), MCP security discussions, GitHub gh-aw security spec.

## Пример коммерческой реализации

Подробная сводка по Prisma AIRS (AI Runtime Security) как примеру AI-firewall с политиками для MCP (AI Security Profiles, Access Policies, MCP Server):  
→ [docs/11-prisma-airs-ai-firewall.md](./11-prisma-airs-ai-firewall.md)

## Практические контроли для CLI-агентов

Подробный гайд по рискам подключения агентов (Cursor CLI, Claude Code) к облачным моделям и примерам контролей (permissions, hooks, least privilege), чтобы не допустить деструктивных действий в продуктивные системы через MCP:  
→ [docs/12-cloud-models-and-mcp-controls.md](./12-cloud-models-and-mcp-controls.md)
