# Шаблон: risk register для AI-агентов

Живой реестр остаточных рисков после threat model. Связан с [threat-model.md](threat-model.md) и [docs/02-threat-models.md](../docs/02-threat-models.md).

## Метаданные

| Поле | Значение |
| --- | --- |
| **Платформа** | |
| **Реестр ведёт** | |
| **Последнее обновление** | |
| **Следующий review** | |

## Шкала

| Уровень | Likelihood | Impact |
| --- | --- | --- |
| 1 | Редко | Незначительно |
| 2 | Иногда | Ограниченно |
| 3 | Вероятно | Серьёзно |
| 4 | Часто | Критично / регуляторика |

**Risk score** (пример): L × I или матрица 4×4. Порог эскалации: score ≥ 9 → обязательный treatment plan.

## Записи

| ID | Описание | ASI / ATLAS | L | I | Score | Treatment | Owner | Status | Evidence / ссылка |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R-001 | Prompt injection через email в browser tool | ASI01 | 3 | 3 | 9 | sandbox egress allowlist + DLP | | open | ticket |
| R-002 | Один агент с admin PAT на GitHub org | ASI03 | 2 | 4 | 8 | GitHub App + least scope | | mitigated | IAM audit 2026-Q1 |
| R-003 | Непинованный MCP package | ASI04 | 3 | 3 | 9 | hash pin + CI verify | | open | |
| R-004 | Отсутствие kill switch при runaway loop | ASI08 | 2 | 3 | 6 | global budget + circuit breaker | | accepted | risk accepted until Q2 |

### Статусы

- **open** — treatment не начат.
- **mitigated** — контроль внедрён, остаточный риск принят formally.
- **accepted** — осознанное принятие с approver.
- **transferred** — страхование / vendor SLA.
- **closed** — архитектура изменилась, сценарий неприменим.

## Treatment types

| Тип | Пример |
| --- | --- |
| **Avoid** | Отключить tool class |
| **Reduce** | Sandbox, approval, scopes |
| **Detect** | Audit, anomaly on tool calls |
| **Respond** | Incident playbook, revoke tokens |

## Связь с контролями

Для каждого риска со score ≥ порога заполните:

| Risk ID | Контроль | Как проверить (test) | Частота |
| --- | --- | --- | --- |
| R-002 | Dedicated agent SA, no user PAT | IAM report: 0 user tokens on agent hosts | monthly |
| R-003 | MCP allowlist file | CI fails on unknown server id | per PR |

## История изменений

| Дата | ID | Изменение | Автор |
| --- | --- | --- | --- |
| | | created register | |