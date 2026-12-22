# Ресурсы и ссылки

## Официальные стандарты и фреймворки

- [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) — основной список рисков ASI01–ASI10
- [OWASP GenAI Security Project](https://genai.owasp.org/) — umbrella project
- [MITRE ATLAS](https://atlas.mitre.org/) — threat matrix для AI
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [OWASP AI Exchange](https://owaspai.org/)

## GitHub и agentic workflows

- [GitHub Agentic Workflows Security Architecture Spec](https://github.com/github/gh-aw/blob/main/specs/security-architecture-spec.md)
- [Under the hood: Security architecture of GitHub Agentic Workflows](https://blog.github.com/ai-and-ml/generative-ai/under-the-hood-security-architecture-of-github-agentic-workflows/)
- [How GitHub’s agentic security principles make our AI agents as secure as possible](https://blog.github.com/ai-and-ml/github-copilot/how-githubs-agentic-security-principles-make-our-ai-agents-as-secure-as-possible/)

## Awesome lists и knowledge bases

- [Awesome Agentic AI Security](https://github.com/natnew/Awesome-Agentic-AI-Security) — карта рисков, атак, защит, паттернов, MkDocs
- [ai-security-wiki (DASF)](https://github.com/MathBorgess/ai-security-wiki)
- [OWASP Secure Agent Playbook](https://github.com/OWASP/secure-agent-playbook)
- [awesome-ai-security-engineering](https://github.com/GeraldCrescione/awesome-ai-security-engineering)
- [AI Security Corpus](https://github.com/AnthonyHerman/ai-security-corpus)
- [Awesome AI Agents Security](https://github.com/ProjectRecon/awesome-ai-agents-security)

## OWASP и DevSecOps

- [OWASP DevSecOps Guideline — AI Agent and MCP Security](https://owasp.github.io/DevSecOpsGuideline/2-Process/2-2-Develop/2-2-5-AI-Agent-and-MCP-Security/)
- [OWASP Agent Memory Guard](https://github.com/OWASP/www-project-agent-memory-guard)

## Коммерческие решения (примеры)

- [Palo Alto Networks Prisma AIRS](https://www.paloaltonetworks.com/ai-security/prisma-airs) — AI Runtime Security / AI Firewall платформа
- [Prisma AIRS Documentation](https://docs.paloaltonetworks.com/prisma-airs)
- [AI Runtime Security Overview](https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/ai-runtime-security-overview)
- [Detect MCP Threats](https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/detect-mcp-threats)
- Внутренняя сводка: [docs/11-prisma-airs-ai-firewall.md](../docs/11-prisma-airs-ai-firewall.md)
- AI Inventory и Agent Discovery: [docs/13-ai-inventory-discovery.md](../docs/13-ai-inventory-discovery.md)

## Практические контроли для CLI-агентов и MCP

- Внутренний гайд: риски подключения Cursor CLI / Claude Code к облачным моделям + примеры permissions, hooks и least-privilege MCP — [docs/12-cloud-models-and-mcp-controls.md](../docs/12-cloud-models-and-mcp-controls.md)
- [OWASP Agent Control Standard (ACS)](https://owasp-genai-acs.org/) — runtime control plane с Guardian dispositions (allow/deny/modify/ask/defer)
- Claude Code security documentation и permission model (deny/ask/allow, auto mode, hooks)

## Дополнительно

- Microsoft Entra Agent ID / security for AI
- Cloud Adoption Framework — AI agents architecture & governance
- Инструменты: LLM Guard, NeMo Guardrails, Garak, PyRIT и др.

## Примечания

Все ссылки актуальны на декабрь 2026. При использовании проверяйте первоисточники. База будет дополняться по мере появления новых материалов в проекте.
