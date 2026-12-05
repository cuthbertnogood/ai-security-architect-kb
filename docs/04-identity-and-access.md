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
- Delegation chains

## Практики

- Workload identity вместо shared secrets.
- Policy engine (OPA, Cedar и др.) для runtime decisions.
- Separate sessions, memory wipe между задачами где возможно.
- Мониторинг unused permissions и reduction.

**Источники**: OWASP DevSecOps Guideline AI Agent section, GitHub agentic principles, Microsoft Entra docs, NHIMG и др.
