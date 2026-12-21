# Prisma AIRS — пример коммерческого AI-firewall / Runtime Security

**Prisma AIRS** (AI Runtime Security) — платформа Palo Alto Networks для защиты AI-приложений, моделей, агентов и инфраструктуры на всём жизненном цикле (development → runtime → governance).

Это один из наиболее зрелых коммерческих примеров «AI-firewall» для агентных систем и MCP.

## Основные компоненты

| Компонент | Назначение |
|----------|------------|
| **AI Runtime Security** | Runtime-защита (файрвол + API). Главный «ИИ-файрвол». |
| **AI Gateway** | Централизованный control plane: политики, доступ, observability для LLM и агентов. |
| **AI Agent Identity** | Zero-trust идентификация агентов и MCP-workflow. |
| **AI Supply Chain Security** | Сканирование моделей и артефактов до деплоя. |
| **AI Red Teaming / Posture** | Оценка рисков и симуляция атак. |

Версия 3.0 сильно смещена в сторону **Agent Security Platform** (Discover → Assess → Protect).

## AI Runtime Security — режимы работы

### Network Intercept (файрвол без изменения кода)
- Программный firewall (на базе VM-Series / PAN-OS).
- Инспектирует AI-трафик **inline** на сетевом уровне.
- Деплой: AWS / Azure / GCP, Kubernetes (Hyperscale Security Fabric, Istio), private cloud / on-prem, Managed SaaS Firewall (для serverless, например Amazon Bedrock Agents).
- Управление: Strata Cloud Manager или Panorama.

### API Intercept (встраивание в код)
- REST API или Python SDK внутри приложения/агента.
- Одни и те же политики, что и у Network Intercept.

## От чего защищает (AI Security Profile)

- Prompt injection и jailbreak (30+ вариантов)
- Утечки чувствительных данных (DLP)
- Вредоносный контент в ответах модели (URL, malware)
- Атаки на агентов: memory poisoning, tool misuse, goal hijacking
- MCP-угрозы (context poisoning, credential leakage в tool calls)
- Toxic content, malicious code, database query abuse

Покрытие хорошо ложится на OWASP LLM Top 10 и OWASP для агентных приложений.

## Политики для MCP

Два уровня:

### 1. Контентная защита — AI Security Profile

Сканирование tool call input/output.

**Рекомендуемый профиль для MCP-агентов:**

| Protection Type          | Detector                     | Action | Назначение                          |
|--------------------------|------------------------------|--------|------------------------------------|
| AI Model Protection      | Prompt Injection             | Block  | Context poisoning                  |
| AI Data Protection       | Sensitive Data Detection     | Block  | Credential / PII leakage           |
| AI Data Protection       | Database Security            | Block  | Ограничение типов SQL (напр. только SELECT) |
| AI Application Protection| Malicious URL                | Block  | Вредоносные ссылки в tool I/O       |
| AI Agent Protection      | Tool Misuse                  | Alert/Block | Аномальные вызовы               |
| Custom Topic Guardrails  | Свои правила                  | Block  | Например, запрет опасных команд        |

**Действия:** Block / Alert / Allow (с ноября 2026 стандартизированы).

**Пример детектирования:** tool input содержит `rm -rf` + wget вредоносного скрипта, output — номер карты → блокировка по context poisoning + credential leakage.

### 2. Доступ — AI Gateway Access Policies (Agent Identity)

Контроль, **какие агенты** от имени каких пользователей могут вызывать **какие MCP-инструменты**.

**Пример политики:**
- Agents: `finance-agent`, `hr-assistant`
- Users: группа `Finance Team`
- MCP Servers & Tools:
  - `internal-db-mcp`: разрешены `get_balance`, `list_transactions`; запрещены `execute_sql`, `delete`
  - `github-mcp`: только read-операции

### 3. Prisma AIRS MCP Server

Централизованный MCP-сервер для сканирования. Агент вызывает `pan_inline_scan` (или через relay).

Рекомендуемый two-stage workflow:
1. Сканировать prompt → если block — остановить.
2. Сканировать response (с контекстом prompt) → если block — не отдавать.

Конфигурация клиента (пример):
```json
{
  "mcpServers": {
    "prisma-airs": {
      "type": "http",
      "url": "https://service.api.aisecurity.paloaltonetworks.com/mcp",
      "headers": {
        "x-pan-token": "YOUR_API_KEY",
        "x-pan-profile": "mcp-strict-profile"
      }
    }
  }
}
```

## Сводка по решению

| Аспект                  | Подход Prisma AIRS                              |
|--------------------------|---------------------------------------------------|
| Без изменения кода        | Network Intercept (VM / Managed SaaS)             |
| Глубокая интеграция       | API Intercept или MCP Server                      |
| MCP tool security        | Сканирование I/O + Access Policies                 |
| Управление               | Strata Cloud Manager / Panorama                   |
| Интеллект                 | Precision AI + Unit 42 + Huntr + WildFire         |
| Покрытие                  | Full AI lifecycle + агентные системы            |

**Когда использовать как референс:**
- Нужен enterprise-grade inline AI-firewall без правок кода.
- Есть требования к единому control plane для агентов и MCP.
- Важны DLP, prompt injection и tool-level controls в production.

## Официальные источники

- [Prisma AIRS Documentation](https://docs.paloaltonetworks.com/prisma-airs)
- [AI Runtime Security Overview](https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/ai-runtime-security-overview)
- [Detect MCP Threats](https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/detect-mcp-threats)
- [Prisma AIRS product page](https://www.paloaltonetworks.com/ai-security/prisma-airs)

---

*Материал добавлен в декабрь 2026 как практический пример коммерческого AI Runtime Security / MCP-firewall.*
