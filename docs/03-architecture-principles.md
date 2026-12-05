# Архитектурные принципы защиты AI-агентов

## Базовые принципы (из практик GitHub Agentic Workflows и индустрии)

1. **Defense-in-Depth** — несколько независимых слоёв, каждый ограничивает impact сбоев вышестоящих.
2. **Least Privilege / Least Agency** — минимальные permissions, autonomy и доступ только на время задачи.
3. **Don’t Trust Agents with Secrets** — агенты не должны иметь прямого доступа к long-lived secrets, production credentials.
4. **Fail Secure** — при нарушении security — останавливать/ограничивать, а не продолжать в degraded mode.
5. **Explicit over Implicit** — security controls декларативны и reviewable.
6. **Separation of Concerns** — чёткое разделение read и write, trusted и untrusted.
7. **Auditability** — все security-relevant действия логируются и дают persistent artifacts.
8. **Stage and Vet All Writes** — агент не пишет напрямую; outputs проходят validation/isolation.

## Пример слоистой архитектуры (по мотивам GitHub Agentic Workflows Security Architecture Spec v1.1.14)

| Слой | Назначение | Ключевые контроли |
|------|------------|-------------------|
| Input Sanitization | Защита от template/prompt injection | Markdown safety, URL filtering, tag conversion, size limits |
| Output Isolation | Разделение read и write | Safe outputs, отдельные jobs, validation |
| Network Isolation | Ограничение egress | Domain allowlists, firewalls, proxies |
| Permission Management | Least privilege | Read-only defaults, RBAC, role checks |
| Sandbox Isolation | Изоляция процессов/контейнеров | chroot, capability drops, seccomp, network filtering |
| Threat Detection | Обнаружение аномалий/injection | AI/custom analysis outputs, fail/warn modes |
| Compilation-time & Runtime Enforcement | Проверки до и во время | Schema, permissions, timestamps, integrity |

**Гарантии (примеры SG-xx из спецификации)**:
- Агенты не имеют direct write access к ресурсам.
- Network ограничен allowlist.
- Permissions — least privilege с read-only по умолчанию.
- Изоляция sandbox.
- Все действия auditable.
- Fail-secure.

**Источник**: [GitHub Agentic Workflows Security Architecture Specification](https://github.com/github/gh-aw/blob/main/specs/security-architecture-spec.md)  
Блоги: [Under the hood: Security architecture of GitHub Agentic Workflows](https://blog.github.com/ai-and-ml/generative-ai/under-the-hood-security-architecture-of-github-agentic-workflows/), [How GitHub’s agentic security principles...](https://blog.github.com/ai-and-ml/github-copilot/how-githubs-agentic-security-principles-make-our-ai-agents-as-secure-as-possible/)

## Другие важные принципы

- **Visible Context Only** — не допускать скрытых/invisible инструкций (Unicode, HTML и т.д.).
- **Firewall the Agent** — ограничивать network access для предотвращения exfiltration и external injection.
- **Own Identity** — агенты получают собственную identity (service account, GitHub App, bot), не credentials человека.
- **Short-lived Tokens** — scoped, just-in-time, с автоматическим expiry.
- **Human-in-the-Loop** для high-impact / goal-changing / irreversible действий.
- **Policy-as-Code** — runtime decisions через OPA, Cedar или аналоги.

## Как применять к своей платформе

1. Нарисовать data flow и trust boundaries.
2. Для каждого компонента определить минимальные permissions и isolation.
3. Внедрить policy enforcement points между planner и tools.
4. Обеспечить observability и возможность kill switch / revocation.
5. Регулярно проверять conformance (Basic / Standard / Complete уровни как в gh-aw spec).

Дальнейшие детали по доменам — в последующих документах.
