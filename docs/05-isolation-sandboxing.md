# Изоляция, Sandboxing и Network Controls

## Цели

Ограничить blast radius при компрометации агента или успешной prompt injection. Изоляция — главный слой, когда модель или контент уже недоверенны.

## Основные техники

- **Container / VM isolation**: отдельные контейнеры для агента, firewall, MCP gateway, API proxy (пример из gh-aw).
- **Sandbox**: chroot, capability drops, seccomp, AppArmor, no home mounts.
- **Network isolation / firewall**: egress allowlist, protocol filtering. Главный контроль против exfiltration.
- **Process isolation**: trusted vs untrusted components (policy engine в trusted, shell в untrusted).
- **Dev containers / disposable environments** для разработки.

## Слои (defense in depth)

| Слой | Что изолирует | Типичная ошибка |
| --- | --- | --- |
| Host / namespace | Другие tenants на том же сервере | Shared docker socket |
| Network | Egress к интернету и internal APIs | Allow all outbound 443 |
| Filesystem | `/etc`, SSH keys, `.aws` | Mount home directory read-only «для удобства» |
| Tool plane | MCP отдельно от agent core | Same process as browser automation |

## Риск → контроль → проверка

| Риск | Контроль | Как проверить |
| --- | --- | --- |
| Exfil через curl/wget из shell tool | Egress allowlist по FQDN | Red-team: blocked request logged |
| Lateral movement в VPC | Agent в dedicated subnet, no RFC1918 wide | Network policy test from pod |
| Read host secrets | No sensitive mounts, read-only root where possible | CIS-style benchmark on image |
| Browser tool opens internal admin UI | Split DNS + deny metadata IP ranges | Automated crawl from sandbox |

## Примеры из практики

- **GitHub Agentic Workflows**: agent в отдельном контейнере, трафик через firewall, secrets только в trusted sidecars.
- **Hosted agents (Copilot и др.)**: configurable firewall для enterprise.
- **IDE agents**: sandboxed terminal без доступа к полному `$HOME`.

## Кейсы

**1. Browser agent с полным сетевым доступом.** Prompt injection открывает internal Jenkins и утекает build secrets.  
*Контроль*: browser runs in isolated network profile; deny RFC1918 except explicit allowlist.

**2. MCP и shell в одном контейнере.** Compromised MCP descriptor вызывает shell для exfil.  
*Контроль*: MCP gateway process separate; no shell tool in same cgroup as untrusted MCP.

**3. Shared cluster для prod и experiments.** Experimental agent с poisoned memory видит prod secrets в shared volume.  
*Контроль*: separate clusters or strong namespace quotas + no shared PVCs.

## Hardening checklist

- [ ] Egress default deny, explicit allow per environment.
- [ ] Images pinned by digest; no `latest` in prod.
- [ ] Resource limits (CPU/mem) против runaway loops.
- [ ] No privileged containers for agent runtime.
- [ ] Logs shipped off-host before container destroy.

**Связь с угрозами**: ASI02, ASI05, data exfiltration, privilege escalation.

**Источники**: GitHub gh-aw security architecture spec, OWASP DevSecOps, Awesome Agentic AI Security patterns.