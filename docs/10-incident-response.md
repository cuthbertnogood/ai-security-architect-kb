# Incident response для AI-агентов

Инцидент с агентом часто смешивает классический IR (compromised account) и специфику LLM (prompt injection, tool abuse, data poisoning в памяти).

## Фазы (NIST-style)

1. **Prepare** — runbooks, contacts, kill switch tested quarterly.
2. **Detect** — alerts на аномальные tool patterns, spike egress, new MCP endpoints.
3. **Contain** — остановить агента, revoke tokens, isolate network segment.
4. **Eradicate** — удалить poisoned memory chunks, rotate secrets, patch tool descriptors.
5. **Recover** — redeploy from known-good profile version.
6. **Post-incident** — timeline, root cause, update threat model.

## Kill switch (минимальный чек-лист)

| Шаг | Действие |
| --- | --- |
| 1 | Disable agent profile / scale deployment to zero |
| 2 | Revoke OAuth / API keys issued to agent identity |
| 3 | Block egress at firewall for agent subnet |
| 4 | Pause MCP gateway (deny all upstream) |
| 5 | Preserve logs and session exports before TTL expiry |
| 6 | Notify data owners if PII/regulated data в scope |

Автоматизация: один operational flag «agent_emergency_stop» лучше, чем ручная цепочка из пяти консолей.

## Forensics

| Артефакт | Что даёт |
| --- | --- |
| Session / command log | Полная цепочка tool calls и approvals |
| Model request/response audit (если есть) | Injection evidence |
| MCP access logs | Какой server отдавал poisoned descriptor |
| Memory/RAG snapshots | Когда попал вредоносный chunk |
| IAM audit | Credential misuse timeline |

Chain of custody: хранить хэши экспортов; не запускать повторно compromised agent против prod.

## Типовые сценарии

| Сценарий | Первые 15 минут |
| --- | --- |
| Runaway delete via shell tool | Kill switch + snapshot volumes if needed |
| Exfil через browser tool | Block egress + revoke session cookies on host |
| MCP supply-chain | Disconnect server + hash diff descriptors |
| Leaked API key in agent env | Rotate key + scan git/logs |

## Коммуникации

- **Internal**: platform owner, security, legal if regulated data.
- **External**: по политике breach notification; не обвинять модель — описывать факты (what data, what tools).

## Postmortem template (кратко)

- Summary (1 paragraph)
- Impact (users, data classes, duration)
- Timeline (UTC)
- Root cause (technical + process gap)
- Action items (owner, due date)
- Threat model / risk register updates

**Связь с угрозами**: ASI02, ASI05, ASI08, ASI10.

**Источники**: NIST SP 800-61 adaptation, OWASP incident guidance, MITRE ATLAS case studies.