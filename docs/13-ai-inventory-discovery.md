# AI Inventory и Agent Discovery — основа видимости для защиты AI-агентов

**AI Inventory** (в контексте Prisma AIRS и аналогичных решений) — это непрерывный процесс обнаружения, инвентаризации и оценки AI-активов (модели, агенты, endpoints, датасеты, workloads) в облачных средах. Без актуального инвентаря невозможно эффективно применять runtime-защиту, posture management или red teaming.

Документ основан на официальной документации Palo Alto Networks Prisma AIRS AI Inventory (ноябрь 2026) и обобщает архитектурные принципы, риски и контроли, применимые к любой платформе защиты AI-агентов.

## Почему инвентаризация критична

- **Shadow AI / неизвестные агенты** — low-code/no-code инструменты (AWS Bedrock Agents, Azure AI Foundry, OpenAI Assistants) позволяют быстро создавать агентов без участия ИБ.
- **Цепочка поставок и зависимости** — агенты зависят от моделей, knowledge bases, tools, датасетов. Уязвимость в одном компоненте имеет blast radius на связанных.
- **Разрыв между discovery и protection** — наличие актива в инвентаре не означает, что он защищён. Нужна явная связь «обнаружен → оценён → защищён».

## Основные возможности (на примере Prisma AIRS)

### 1. Cloud Resource Discovery
- Онбординг аккаунтов AWS / Azure / GCP через Terraform (service account с least-privilege правами).
- Непрерывное обнаружение: VMs, контейнеры/кластеры (EKS и др.), serverless, сетевые потоки, AI-модели.
- Карта активов (Cloud Asset Map) + анализ трафика.
- Разделение на protected / unprotected.

### 2. Agent Discovery
Две цели:
- **Configuration discovery** — что за агент (имя, описание, foundation model, knowledge bases, tools/action groups, версии/алиасы).
- **Runtime interactions** — как агент используется (Agent → Model, Agent → Tool, Agent → Agent, Agent → Knowledge Base). Хорошо реализовано для AWS Bedrock через логи; для Azure — в основном статическая конфигурация.

Ключевые особенности:
- Агенты получают единый Asset ID.
- После первого вызова через API Intercept агент переходит в состояние protected.
- Поддержка multi-agent систем и версионирования (AWS).

### 3. Posture Management + Cortex AI-SPM
- Интеграция с Cortex Cloud AI-SPM.
- Posture issues (misconfigurations, vulnerabilities) с severity (Critical/High/Medium/Low).
- Маппинг на OWASP Top 10 for LLMs и другие фреймворки.
- Классификация данных (PII и чувствительные данные в датасетах).
- Граф зависимостей: видно, какие агенты используют какую модель и какие датасеты её обучали.

### 4. AI Model Identity Management
- Content-based fingerprinting (а не путь к файлу) для устойчивой идентичности модели.
- Автоматическое версионирование при каждом скане.
- Бизнес-имена моделей вместо obscure путей.

### 5. Интеграция с Red Teaming
- Автоматическая или ручная привязка discovered assets к AI Red Teaming targets.
- Просмотр результатов сканов (attack success rate, risk score, severity breakdown) прямо в инвентаре.

## Риски, которые адресует инвентаризация

| Риск | Проявление | Связанные угрозы |
|------|------------|------------------|
| Неизвестные / shadow агенты | Агенты создаются через Bedrock/Foundry без регистрации | ASI (agentic risks), shadow IT |
| Незащищённые endpoints/модели | Модели доступны публично или без runtime-защиты | Data leakage, prompt injection |
| Неконтролируемое использование tools | Агент вызывает неожиданные инструменты | Tool misuse, goal hijacking |
| Устаревшие версии | Неясно, какая версия модели/агента в production | Supply chain, drift |
| Сложные зависимости | Не видно blast radius уязвимости модели | Multi-agent propagation |
| Отсутствие posture | Misconfigurations (public endpoints, unencrypted PII) | Compliance, data exposure |

## Архитектурные контроли и принципы

1. **Inventory first** — сначала полная видимость, потом защита. Онбординг облачных аккаунтов должен быть обязательным шагом.
2. **Least privilege для discovery** — service account / IAM role только с необходимыми правами (Describe/List/Get, без широких write, если не нужен orchestration).
3. **Configuration + Runtime** — статическая конфигурация недостаточна. Нужны логи вызовов для понимания реального поведения агентов.
4. **Protected vs Unprotected state** — явный статус и процесс перевода в protected (через API Intercept, firewall и т.д.).
5. **Posture + Runtime + Red Team** — единый view: конфигурационные риски + результаты атакующих тестов + runtime-покрытие.
6. **Content-based identity** — для моделей и артефактов использовать fingerprinting, а не location-based идентификаторы.
7. **Dependency graph** — понимать связи Agent ↔ Model ↔ Dataset ↔ Endpoint для приоритизации remediation.
8. **Региональные ограничения** — учитывать, что некоторые функции (API Intercept) могут быть недоступны в определённых регионах.

## Ограничения (на примере текущей реализации Prisma AIRS)

- Runtime interactions для Azure агентов пока ограничены.
- В AWS-логах нет информации о версии/алиасе агента → возможна путаница между версиями.
- Нет historical threat context «до/после» применения защиты в первой фазе.
- Posture data зависит от отдельной лицензии Cortex AI-SPM и синхронизируется с задержкой.

## Рекомендации для архитектора ИБ

- Включить AI Inventory / Agent Discovery в обязательный контур видимости (наряду с CSPM/CNAPP).
- Требовать, чтобы все новые AI-агенты (особенно low-code) проходили через централизованный discovery.
- Связывать инвентарь с runtime control plane (ACS-style hooks, AI firewall, MCP policies).
- Использовать posture + red teaming как input для risk register.
- Документировать process «discovery → assessment → protection → continuous monitoring».

## Официальные источники

- [Prisma AIRS AI Inventory Documentation](https://docs.paloaltonetworks.com/prisma-airs)
- Cloud Resource Discovery, Agent Discovery, AI Model Identity Management разделы в techdocs Palo Alto Networks.

---

*Добавлено в декабрь 2026 на основе документации Prisma AIRS AI Inventory. Материал обобщает принципы, применимые к любой платформе защиты AI-агентов.*
