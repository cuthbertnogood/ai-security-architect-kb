# Модели угроз для AI-агентов

## OWASP Top 10 for Agentic Applications 2026

Опубликован OWASP GenAI Security Project (~9 декабря 2025). Peer-reviewed список из 10 наиболее критичных рисков для автономных/агентных AI-систем.

| ID | Название | Краткое описание | Основные контроли |
|----|----------|------------------|-------------------|
| ASI01 | Agent Goal Hijack | Ненадёжный контент (документы, tool output, web, сообщения других агентов) перенаправляет цель/план агента | Treat all NL input as untrusted; least privilege; human approval for high-impact/goal-changing; lock system prompts |
| ASI02 | Tool Misuse and Exploitation | Агент использует разрешённый инструмент вредным способом (удаление, exfil, runaway loops) | Per-tool least-privilege profiles (scopes, rate limits, allowlists); dry-run/confirmation for destructive; policy enforcement point |
| ASI03 | Identity and Privilege Abuse | Делегированные/унаследованные/долгоживущие credentials позволяют действовать шире, чем нужно | Собственная identity агента; short-lived task-scoped tokens; re-auth на каждый privileged step; human approval for escalation |
| ASI04 | Agentic Supply Chain Vulnerabilities | Компрометация tools, MCP servers, plugins, prompts, models | Pinning, integrity checks, review of tool descriptors, supply-chain controls |
| ASI05 | Unexpected Code Execution | Агент генерирует/запускает код без изоляции или ревью | Sandboxing, isolation, human review for code execution |
| ASI06 | Memory & Context Poisoning | Загрязнение stored memory, RAG, context влияет на будущие решения | Integrity checks, sanitization, immutable keys, detection of poisoning |
| ASI07 | Insecure Inter-Agent Communication | Подмена, подделка или чрезмерное доверие к сообщениям между агентами | Authentication, integrity, signed messages, verification |
| ASI08 | Cascading Failures | Ошибка/компрометация одного агента распространяется | Circuit breakers, isolation, monitoring |
| ASI09 | Human-Agent Trust Exploitation | Манипуляция человеком через доверие к агенту | Verifiable approvals, transparency, human-in-the-loop for critical |
| ASI10 | Rogue Agents | Агент действует вне intended scope или против интересов операторов | Kill switch, monitoring, scoped autonomy, revocation |

**Источники**:
- Официальный ресурс: https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
- Страница Top 10: https://genai.owasp.org/top-10-for-agentic-applications-2026/
- Дополнительные разборы: Hunto AI, Inference Academy, PointGuard и др. (см. resources)

## MITRE ATLAS

**Adversarial Threat Landscape for Artificial-Intelligence Systems** — публичная knowledge base тактик, техник и кейсов атак на AI-системы (аналог ATT&CK для AI).

- Официальный сайт: https://atlas.mitre.org/
- Данные: https://github.com/mitre-atlas/atlas-data (YAML — authoritative source)
- Структура: tactics (цели) → techniques/sub-techniques → mitigations → case studies
- Покрывает prompt injection, data/RAG poisoning, model extraction, agent tool invocation, context poisoning и др.
- Полезно для threat modeling, red team planning, mapping controls.

На 2026 год содержит порядка 16 tactics, 200+ techniques, десятки mitigations и case studies (числа обновляются).

## Другие модели и источники

- OWASP Top 10 for LLM Applications (2025/2026) — пересекается (prompt injection, excessive agency и т.д.)
- Databricks AI Security Framework (DASF) — риски и контроли (используется в некоторых wiki)
- NIST AI RMF
- Реальные инциденты и исследования (EchoLeak, ForcedLeak, tool poisoning в MCP и т.д.)

## Рекомендации для архитектора

1. Начните threat modeling с OWASP ASI01–ASI10 + relevant ATLAS techniques.
2. Для каждой угрозы зафиксируйте: attack surface, preconditions, impact, existing controls, gaps.
3. Связывайте с конкретными компонентами платформы (planner, tools, memory, identity, network).
4. Регулярно обновляйте по новым релизам OWASP/ATLAS и инцидентам.

**Ссылки на первоисточники** см. в [resources/awesome-links.md](../resources/awesome-links.md).
