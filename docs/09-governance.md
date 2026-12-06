# Governance, роли и approval flows

Безопасность агентной платформы — не только технические контроли, но и кто может выпускать tools, менять policies и принимать остаточный риск.

## Роли (типовая модель)

| Роль | Ответственность |
| --- | --- |
| **Platform owner** | SLA, roadmap, бюджет, kill switch |
| **Security architect** | Threat models, risk register, стандарты |
| **Agent builder** | Cordis/MCP configs, prompts, tool wiring |
| **Operator / SRE** | Runtime, secrets rotation, incident response |
| **Data owner** | Классификация данных в RAG и tool scopes |

Разделение обязанностей: тот, кто пишет agent profile, не должен единолично утверждать production scopes без review (four-eyes для high-impact).

## Жизненный цикл агента / profile

1. **Design** — threat model + risk register entry ([templates/](../templates/)).
2. **Build** — dev/staging с synthetic data only.
3. **Review** — security + data owner sign-off на tool list и egress.
4. **Deploy** — immutable version tag, audit who approved.
5. **Operate** — metrics, periodic access recertification.
6. **Retire** — revoke credentials, archive logs per retention policy.

## Approval flows

| Действие | Кто инициирует | Кто утверждает | SLA |
| --- | --- | --- | --- |
| Новый write-capable tool в prod | Builder | Security + platform owner | 2–5 дней |
| Расширение MCP allowlist | Builder | Security | 1–3 дня |
| Принятие риска score ≥ 9 | Architect | CISO delegate / product director | documented |
| Emergency kill switch | Operator | post-incident review обязателен | immediate |

Интеграция с ITSM: каждый prod change = ticket с ссылкой на threat model version.

## Policies (минимальный набор)

- **Data handling**: какие классы данных запрещены в промптах и памяти.
- **Tool policy**: default deny; explicit allow per environment.
- **Model policy**: approved providers, logging requirements, no training on customer data (contractual).
- **Third-party MCP**: vetting checklist (publisher, update channel, permissions).

## Метрики governance

| Метрика | Зачем |
| --- | --- |
| % agents с актуальной threat model (< 12 мес) | drift detection |
| Mean time to revoke agent credential после offboarding | ASI03 |
| Count of exceptions / accepted risks без expiry | audit finding |
| Tool calls blocked by PEP / month | policy effectiveness |

## Связь с угрозами

- **ASI06** — excessive agency без governance превращается в неконтролируемую автономию.
- **ASI09** — human trust bypass: формальные approvals не должны деградировать в «всегда жми OK».

**Источники**: NIST AI RMF Govern function, OWASP Agentic playbooks, enterprise GRC practice.