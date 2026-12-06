# Identity, Access и Privilege Management для AI-агентов

## Ключевые принципы

- **Собственная identity агента** (не credentials человека): service account, GitHub App, bot user, Entra Agent ID и т.п. Это обеспечивает атрибуцию и независимую revocation.
- **Short-lived, task-scoped tokens**: just-in-time, с автоматическим expiry. Никогда не класть long-lived secrets в environment, prompts или config агента.
- **Least Privilege**: permissions ровно под задачу, не максимум платформы.
- **Re-verification**: проверка authorization на каждый privileged step.
- **No token passthrough / shared credentials**.
- **Human approval** для escalation и high-impact действий.

## Связь с угрозами

- ASI03 Identity and Privilege Abuse
- Риски exfiltration через широкие credentials
- Delegation chains (agent → subagent → tool с накоплением scope)

## Паттерны identity

| Паттерн | Когда использовать | Риск если пропустить |
| --- | --- | --- |
| Dedicated service account per agent role | Prod automation | Shared human PAT → невозможно отозвать без блокировки человека |
| Workload identity (K8s, cloud IAM) | Hosted agents | Static keys в `.env` на диске |
| OAuth on-behalf-of с narrow scope | User-delegated tasks | Full user session в памяти агента |
| Break-glass account | Emergency only | Постоянный admin на агенте |

## Риск → контроль → проверка

| Риск | Контроль | Как проверить |
| --- | --- | --- |
| Human PAT в env агента | Policy: only bot identities | IAM scan / secret scanner в CI |
| Token не отзывается при offboarding | CMDB link agent SA → owner | Quarterly access review report |
| Subagent наследует parent scope | Explicit scope down per delegation | Integration test: subagent denied extra API |
| Stale permissions после смены задачи | Session-bound token + wipe memory | Audit: token TTL < task SLA |

## Кейсы

**1. CI bot с правами на весь org.** Агент для PR review получил `repo:admin` «на всякий случай». Компрометация prompt injection → массовое удаление репозиториев.  
*Исправление*: GitHub App с installation-scoped permissions, read + status checks только.

**2. Shared API key между dev и prod агентами.** Утечка из dev логов → prod data access.  
*Исправление*: отдельные keys, отдельные agent identities, разные VPC.

**3. Token passthrough в MCP.** Клиент передаёт user Bearer в MCP gateway без audience binding.  
*Исправление*: gateway mints agent-scoped token; user token не попадает в tool plane.

## Policy enforcement

- OPA / Cedar / custom PEP перед каждым privileged tool call.
- Separate sessions: один logical user task = один session id; не reuse credentials across tenants.
- Мониторинг: unused permissions, anomalous auth failures, spike в delegation depth.

## Operational checklist

- [ ] У каждого prod-агента есть named owner в CMDB.
- [ ] Нет long-lived secrets в cordis.yml / prompts / vector metadata.
- [ ] Revocation runbook протестирован (< 15 min до полной остановки).
- [ ] High-impact actions требуют step-up auth или human approval.

**Источники**: OWASP DevSecOps Guideline AI Agent section, GitHub agentic principles, Microsoft Entra Agent ID docs, OWASP ASI03.