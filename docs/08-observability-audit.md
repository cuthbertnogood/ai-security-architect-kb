# Наблюдаемость, аудит и операционный контроль

## Зачем это агентам

Без полного audit trail нельзя расследовать hijack, tool misuse или rogue behavior (ASI10). Observability — основа kill switch, incident response и compliance.

## Что логировать

- Каждый **tool/MCP вызов**: кто (agent id), что, параметры (redacted), результат status, latency.
- **Prompt / goal changes** и delegation to sub-agents.
- **Auth events**: token issue, scope, expiry, failures.
- **Memory writes** с provenance и task id.
- **Human approvals** и denials с correlating id.

## Принципы

- **Structured logs** с correlation id через цепочку channel → gateway → model → tools.
- **Tamper-resistant** storage для audit (append-only, WORM или SIEM forward).
- **Least exposure** в логах: маскирование secrets и PII по политике.
- **Dashboards** на cascade failures (ASI08): error rates, repeated tool denials, egress spikes.

## Операционный контроль

- **Kill switch / revocation**: мгновенная остановка агента, отзыв tokens, изоляция сессии.
- Runbooks для ASI09 (trust exploitation) и ASI10 (rogue agent).
- Регулярные drills: «что видим, если подменили tool descriptor».

## Практики

- Retention согласован с регуляторикой и объёмом агентного трафика.
- Алерты на privileged actions без matching approval record.
- Публичные демо-хосты — отдельный срез логов без production data.

**Связь с угрозами**: ASI08, ASI09, ASI10; поддержка расследований по ASI01–ASI07.

**Источники**: OWASP DevSecOps AI agent guidance, GitHub agentic security architecture, MITRE ATLAS case studies.