# Изоляция, Sandboxing и Network Controls

## Цели

Ограничить blast radius при компрометации агента или успешной prompt injection.

## Основные техники

- **Container / VM isolation**: отдельные контейнеры для агента, firewall, MCP gateway, API proxy (пример из gh-aw).
- **Sandbox**: chroot, capability drops, seccomp, AppArmor, no home mounts.
- **Network isolation / firewall**: egress allowlist, protocol filtering. Главный контроль против exfiltration.
- **Process isolation**: trusted vs untrusted components.
- **Dev containers / disposable environments** для разработки.

## Примеры

- GitHub Agentic Workflows: agent в отдельном контейнере, трафик через firewall, secrets в trusted containers.
- Hosted agents (Copilot и др.): configurable firewall.
- Cursor и другие IDE agents: sandboxed terminal.

**Связь с угрозами**: ASI02, ASI05, data exfiltration, privilege escalation.

**Источники**: GitHub security architecture blogs и spec, OWASP DevSecOps, Awesome Agentic AI Security patterns.
