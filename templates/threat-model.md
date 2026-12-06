# Шаблон: threat model для платформы AI-агентов

Скопируйте в свой репозиторий и заполните. Ссылайтесь на [OWASP Agentic Top 10](https://genai.owasp.org/) и [MITRE ATLAS](https://atlas.mitre.org/).

## 1. Контекст

| Поле | Значение |
| --- | --- |
| **Продукт / платформа** | |
| **Версия / дата модели** | |
| **Владелец** | |
| **Критичность данных** | public / internal / confidential / regulated |
| **Среда** | dev / staging / prod |

## 2. Архитектура (кратко)

- **Агенты**: роли, количество, оркестрация (single / multi-agent).
- **Модели**: hosted API / self-hosted; кто владеет ключами.
- **Инструменты**: shell, FS, браузер, MCP, внутренние API — перечислить.
- **Память**: session / vector / файлы; кто пишет и читает.
- **Границы доверия**: пользователь, агент, tool hosts, внешние MCP.

```text
[Пользователь] → [Gateway / UI] → [Agent runtime] → [Tools / MCP / APIs]
                                      ↓
                                 [Memory / logs]
```

## 3. Активы

| Актив | Конфиденциальность | Целостность | Доступность |
| --- | --- | --- | --- |
| Пользовательские промпты | | | |
| Credentials / tokens | | | |
| Корпоративные данные в контексте | | | |
| Tool descriptors / MCP manifests | | | |
| Audit logs | | | |

## 4. Угрозы (привязка к ASI)

Для каждой релевантной категории ASI01–ASI10:

| ID | Сценарий | Предпосылки | Воздействие | Текущие контроли | Остаточный риск |
| --- | --- | --- | --- | --- | --- |
| ASI02 | Tool misuse: агент удаляет prod bucket | write tool + широкий IAM | data loss | approval on delete | medium |
| ASI03 | Shared human OAuth token в env агента | long-lived PAT | privilege abuse | dedicated bot identity | high |
| ASI04 | Compromised MCP server | unsigned plugin | RCE / exfil | allowlist + pinning | |
| … | | | | | |

## 5. Trust boundaries

| Граница | Что пересекает | Контроль на границе |
| --- | --- | --- |
| User → Agent | prompts, files | authN, input policy |
| Agent → Tool | tool calls | PEP, scopes, rate limits |
| Agent → External MCP | JSON-RPC | gateway, TLS, attestation |
| Agent → Memory | embeddings, notes | write policy, encryption |

## 6. Assumptions и out of scope

- **Допущения**: (например, модель не враждебна к оператору платформы, но контент пользователя недоверен).
- **Вне scope**: физическая безопасность ЦОД, компрометация гипервизора облака (если не моделируете).

## 7. Рекомендации и backlog

| Приоритет | Рекомендация | Владелец | Срок |
| --- | --- | --- | --- |
| P0 | | | |
| P1 | | | |

## 8. Review cadence

- Пересмотр при: новых tools/MCP, смене модели, инциденте, major release.
- Подписи: security architect, platform owner, date.