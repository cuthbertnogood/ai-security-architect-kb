# Prisma AIRS — платформа AI-security (AI Firewall / Runtime Security)

**Prisma AIRS** — единая модульная платформа Palo Alto Networks для защиты AI-приложений, моделей, агентов и инфраструктуры на всём жизненном цикле: от supply chain и разработки до runtime-операций и непрерывного governance.

Официальный корень документации: [https://docs.paloaltonetworks.com/prisma-airs](https://docs.paloaltonetworks.com/prisma-airs)

Платформа позиционируется как unified solution, покрывающая весь AI attack surface (модели, runtime, агенты, inventory).

## Архитектура: четыре независимых столпа

Платформа модульная. Можно развёрнуть один столп, несколько или все четыре — они не зависят друг от друга. Управление через Strata Cloud Manager.

| Столп | Назначение | Ключевые возможности |
|-------|------------|--------------------|
| **AI Runtime Security** | Реальное время: детект и блокировка AI-угроз в трафике приложений и агентов | Network Intercept (файрвол без правок кода) + API Intercept (SDK/API). Защита от prompt injection, memory poisoning, tool misuse, data leakage, MitM и др. |
| **AI Supply Chain Security** | Защита артефактов до production | AI Model Security (скан GGUF/Pickle/PyTorch/Safetensors) + Agent Artifact Scanning (код, skills, tools). >1.9 млн моделей Hugging Face просканировано, >9 тыс. critical уязвимостей. |
| **AI Red Teaming** | Проактивное стресс-тестирование AI-систем | 50+ техник, 500+ сценариев. Отчёты <5 часов. Библиотека атак от Unit 42 + Huntr (>18 тыс. исследователей). |
| **AI Gateway** | Централизованный control plane: доступ, governance, observability | 1600+ LLM, 50+ провайдеров. Unified LLM / MCP / Agent Gateway. SaaS или Hybrid. Guardrails, prompt management, AI Catalog. На базе Portkey. |

Дополнительные возможности (из корня документации):
- **AI Agent Identity** — zero-trust для агентов и MCP (OAuth 2.1, fine-grained access policies, dual-attribution audit).
- **AI Inventory** — discovery агентов, моделей, workloads и трафика.
- **Activation and Onboarding** — лицензии, deployment profiles, cloud onboarding.

Источник архитектуры: [Prisma AIRS Platform Architecture](https://docs.paloaltonetworks.com/prisma-airs/getting-started/prisma-airs-platform-architecture)

## AI Runtime Security — основной «ИИ-файрвол»

### Network Intercept
Inline программный firewall (на базе VM-Series / PAN-OS). Инспектирует трафик без изменения кода приложения.

Деплой:
- Public cloud (AWS, Azure, GCP)
- Kubernetes (Hyperscale Security Fabric, поддержка Istio)
- Private cloud / on-prem
- Managed SaaS Firewall (для serverless, например Amazon Bedrock Agents)

### API Intercept
Встраивание через REST API или Python SDK. Оба режима используют одну и ту же политику (AI Security Profile).

Управление: Strata Cloud Manager или Panorama.

## Политики для MCP (практический уровень)

### 1. Контентная защита — AI Security Profile
Сканирование MCP tool call input/output.

Рекомендуемый профиль:

| Protection Type | Detector | Action | Назначение |
|-----------------|----------|--------|------------|
| AI Model Protection | Prompt Injection | Block | Context poisoning |
| AI Data Protection | Sensitive Data Detection | Block | Credential / PII leakage |
| AI Data Protection | Database Security | Block | Ограничение SQL (напр. только SELECT) |
| AI Application Protection | Malicious URL | Block | Вредоносные ссылки в tool I/O |
| AI Agent Protection | Tool Misuse | Alert / Block | Аномальные вызовы |
| Custom Topic Guardrails | Свои правила | Block | Запрет опасных команд |

Действия: **Block / Alert / Allow**.

### 2. Доступ — AI Gateway Access Policies (Agent Identity)
Контроль, какие агенты от имени каких пользователей могут вызывать какие MCP-инструменты.

Пример:
- Agents: `finance-agent`
- Users: группа `Finance Team`
- MCP: `internal-db-mcp` — только `get_balance`, `list_transactions`; запрет `execute_sql` / `delete`

### 3. Prisma AIRS MCP Server
Централизованный MCP-сервер для сканирования. Рекомендуемый two-stage workflow: сначала prompt, затем response.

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

| Аспект | Подход Prisma AIRS |
|--------|----------------------|
| Модульность | 4 независимых столпа — берёшь только нужное |
| Без правок кода | Network Intercept (VM / Managed SaaS) |
| Глубокая интеграция | API Intercept или AI Gateway |
| MCP | Сканирование I/O + Access Policies + MCP Server |
| Control plane | AI Gateway (SaaS или Hybrid) + Strata Cloud Manager |
| Supply chain | Сканирование моделей и agent artifacts до деплоя |
| Оценка рисков | AI Red Teaming + AI Inventory |
| Интеллект | Precision AI + Unit 42 + Huntr + WildFire |

**Когда использовать как референс:**
- Нужен enterprise-grade inline AI-firewall.
- Требуется единый control plane для LLM, агентов и MCP.
- Важны DLP, prompt injection, tool-level controls и supply-chain scanning в production.

## Навигация по официальной документации

| Хочу… | Начать с |
|---------|----------|
| Активировать лицензии и onboarding | Activation and Onboarding |
| Защитить трафик без изменения кода | AI Runtime Security — Network Intercept |
| Встроить защиту в код | AI Runtime Security — API Intercept |
| Сканировать модели / agent artifacts | AI Supply Chain Security |
| Провести red team | AI Red Teaming |
| Управлять LLM/агентами через gateway | AI Gateway |
| Найти все AI-активы | AI Inventory |
| Защитить MCP / агентов по identity | AI Agent Identity |

Полный гайд: [Where to Go from Here](https://docs.paloaltonetworks.com/prisma-airs/getting-started/prisma-airs-where-to-go)

## Официальные источники

- [Prisma AIRS Documentation (root)](https://docs.paloaltonetworks.com/prisma-airs)
- [Platform Architecture](https://docs.paloaltonetworks.com/prisma-airs/getting-started/prisma-airs-platform-architecture)
- [AI Runtime Security](https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security)
- [Detect MCP Threats](https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/detect-mcp-threats)
- [Product page](https://www.paloaltonetworks.com/ai-security/prisma-airs)

---

*Обновлено в декабрь 2026 на основе официального корня документации Prisma AIRS. Практический референс для архитектора ИБ.*
