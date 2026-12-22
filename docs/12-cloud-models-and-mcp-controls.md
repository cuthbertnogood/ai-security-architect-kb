# Риски подключения CLI-агентов к облачным моделям и контроль MCP

Практический раздел по рискам и контролям при переходе агентов (Cursor CLI, Claude Code / Claude CLI) с локальной LLM на облачные модели при наличии MCP-подключений к продуктивным системам.

Основной источник риска — не сама модель, а комбинация:
- модель читает недоверенный контент (через MCP tool descriptions, outputs, тикеты, файлы);
- агент имеет «руки» (MCP-инструменты) с привилегиями продуктивных систем.

## Основные риски

| Риск | Описание | Связь с OWASP ASI / MCP |
|------|----------|-------------------------|
| **Утечка данных в облако** | Весь контекст (промпты, код, результаты MCP-тулов, метаданные продуктивных систем) уходит к провайдеру модели. Даже при zero-retention есть доверие к провайдеру. | Data leakage |
| **Indirect prompt injection + tool poisoning** | MCP-сервер или данные, которые он возвращает (тикеты, файлы, tool descriptions), могут содержать скрытые инструкции. Tool descriptions — классический вектор. Rug pull — сервер меняет описание после апрува. | ASI01 (Goal Hijack), ASI02 (Tool Misuse), ASI04 (Supply Chain) |
| **Excessive agency / destructive actions** | Агент с write/delete/deploy правами через MCP может выполнить удаление, изменение, деплой в прод из-за инъекции, галлюцинации или неправильного плана. | ASI02, ASI03 (Identity & Privilege Abuse) |
| **Confused deputy** | Агент действует с привилегиями пользователя/сервисного аккаунта, которые больше, чем нужно для задачи. | ASI03 |
| **Автономия + обход контролей** | Auto-mode (классификатор), bypass, хуки, которые «approve» всё подряд, или pre-approved tools снижают human-in-the-loop. | ASI09 (Human-Agent Trust) |
| **Supply chain MCP** | Проектный `.mcp.json` / `.claude/settings.json`, unpinned пакеты, TrustFall-подобные сценарии (запуск MCP при trust папки). | ASI04 |

Дополнительно при переходе с локальной модели: поведение облачной модели может отличаться, плюс появляется сетевой канал к провайдеру.

## Контроли: как не допустить деструктивных действий

1. **Least privilege на уровне MCP и продуктивных систем** (самое важное)
   - Для теста давайте агентам **только read-only** credentials/токены.
   - Разделяйте аккаунты: test vs prod. Никаких service-role / admin токенов на этапе теста.
   - Явно запрещайте destructive tools в permissions.

2. **Permission model в Claude Code (deny → ask → allow)**
   - Используйте `settings.json` / managed settings с жёсткими deny на деструктивные действия и ask на write-операции.
   - Режимы: для теста с продом — Manual или dontAsk + явные allow. Auto mode (классификатор) полезен, но не гарантия. Bypass — запрещать managed-настройками.
   - Deny-правило на инструмент часто убирает его из контекста модели целиком.

3. **Human-in-the-loop и runtime control**
   - Для любых действий с side-effects — обязательный ask или внешний Guardian.
   - Рассмотрите **OWASP Agent Control Standard (ACS)**: хуки `toolCallRequest` → Guardian возвращает allow/deny/modify/ask/defer. Это runtime control plane независимо от CLI.
   - PreToolUse хуки — дополнительный слой (не делайте хук, который по умолчанию approve всё).

4. **Изоляция**
   - Sandbox для shell (Claude Code: `/sandbox`). MCP-вызовы обычно идут вне sandbox — поэтому MCP-права критичны.
   - Network egress allowlist (если доступно).
   - Отдельные сессии/проекты для теста. Не доверяйте проектным MCP-конфигам без ручного ревью.
   - Логируйте все tool calls + аргументы + результаты.

## Практические примеры (Claude Code)

### Пример `settings.json` (или managed settings)

```json
{
  "permissions": {
    "deny": [
      "mcp__*__delete_*",
      "mcp__*__drop_*",
      "mcp__*__destroy_*",
      "mcp__*__remove_*",
      "mcp__*__purge_*",
      "mcp__github__merge_pull_request",
      "mcp__github__delete_*",
      "mcp__db__execute_write*",
      "mcp__k8s__delete_*",
      "mcp__aws__terminate_*",
      "Bash(rm *)",
      "Bash(rmdir *)",
      "Bash(git push --force *)",
      "Bash(git reset --hard *)",
      "Bash(git clean *)",
      "Bash(terraform destroy *)",
      "Bash(kubectl delete *)"
    ],
    "ask": [
      "mcp__*__create_*",
      "mcp__*__update_*",
      "mcp__*__write_*",
      "mcp__*__post_*",
      "mcp__*__put_*",
      "mcp__*__deploy_*",
      "mcp__github__create_*",
      "mcp__github__update_*",
      "Bash(git push *)",
      "Bash(kubectl apply *)",
      "Bash(terraform apply *)"
    ],
    "allow": [
      "Read",
      "Grep",
      "Glob",
      "mcp__*__get_*",
      "mcp__*__list_*",
      "mcp__*__read_*",
      "mcp__*__search_*",
      "mcp__github__get_*",
      "mcp__github__list_*",
      "Bash(git status)",
      "Bash(git log *)",
      "Bash(git diff *)",
      "Bash(npm test *)",
      "Bash(npm run lint *)",
      "Bash(pytest *)"
    ]
  },
  "permissions.disableBypassPermissionsMode": "disable",
  "permissions.disableAutoMode": "disable"
}
```

**Что делает:**
- `deny` — жёстко блокирует (и часто убирает инструмент из контекста модели).
- `ask` — требует подтверждения на любые write/create/update/deploy.
- `allow` — только чтение и безопасные read-only команды.

Адаптируйте префиксы (`mcp__github__`, `mcp__db__`, `mcp__k8s__` и т.д.) под ваши реальные MCP-серверы.

### Минимальный вариант для теста (только read + ручной ask)

```json
{
  "permissions": {
    "deny": [
      "mcp__*__delete_*",
      "mcp__*__drop_*",
      "mcp__*__destroy_*",
      "Bash(rm *)",
      "Bash(git push --force *)"
    ],
    "ask": [
      "mcp__*"
    ],
    "allow": [
      "Read",
      "Grep",
      "Bash(git status)",
      "Bash(npm test)"
    ]
  }
}
```

### Пример PreToolUse хука (дополнительный контроль)

Скрипт `~/.claude/hooks/pre-tool-check.sh`:

```bash
#!/bin/bash
input=$(cat)
tool_name=$(echo "$input" | jq -r '.tool_name // empty')
command=$(echo "$input" | jq -r '.tool_input.command // empty')

if [[ "$tool_name" == *"delete"* ]] || [[ "$command" == *"rm -rf"* ]] || [[ "$command" == *"DROP TABLE"* ]]; then
  echo '{"permissionDecision": "deny", "permissionDecisionReason": "Destructive action blocked by hook"}'
  exit 2
fi
exit 0
```

В `settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/pre-tool-check.sh"
          }
        ]
      }
    ]
  }
}
```

Хук может только ужесточать (deny), не может ослаблять deny/ask правила.

## Рекомендации по MCP-серверам

- Для теста создавайте отдельные MCP-конфиги с **read-only токенами**.
- В `.mcp.json` проекта не коммитьте секреты и не включайте `enableAllProjectMcpServers` без ревью.
- Явно перечисляйте только нужные серверы.

## Идея для ACS (Agent Control Standard)

На хук `steps/toolCallRequest` Guardian проверяет:
- Имя инструмента содержит `delete|drop|destroy|purge` → `deny`
- Write-инструмент + нет явного intent на изменение → `ask` или `deny`
- Только read → `allow`

Возвращает disposition: `allow` / `deny` / `ask` / `modify`.

## Итог

Переход на облачную модель — риск утечки контекста. Главный контроль деструктивных действий — **least-privilege MCP credentials + явные deny/ask правила + human approval на write**. Локальная модель не спасает от инъекций через MCP, но облачная добавляет внешний trust boundary.

**Связанные документы**: [06-tools-mcp-security.md](./06-tools-mcp-security.md), [04-identity-and-access.md](./04-identity-and-access.md), [05-isolation-sandboxing.md](./05-isolation-sandboxing.md).

**Источники**: OWASP Top 10 for Agentic Applications (ASI01–ASI04, ASI09), OWASP Agent Control Standard (ACS), Claude Code security docs, MCP specification security considerations, исследования tool poisoning / TrustFall / MCPoison.
