# Память, контекст и RAG

## Ключевые риски

- **Memory & context poisoning** (ASI06): загрязнение long-term memory, RAG corpus или session context меняет будущие решения агента.
- **Indirect injection**: вредоносный контент в документах, web pages или сообщениях других агентов попадает в контекст и перенаправляет цель (связь с ASI01).

## Принципы

- Treat retrieved and stored content as **untrusted** until validated for the current task.
- **Immutable or append-only** audit keys для критичных записей памяти; версионирование снапшотов RAG.
- **Sanitization** перед записью в durable memory: strip instructions, normalize provenance.
- **Scope memory per task/session** где возможно; wipe между несвязанными задачами.

## RAG

- Отдельные индексы для internal vs external data; явные метки источника в контексте.
- Re-ranking и citation requirements для high-risk decisions.
- Периодическая integrity-проверка корпуса (hash, signing, access logs на ingest).

## Практики

- Не давать агенту прямую запись в shared memory без policy gate.
- Детекция аномалий: внезапные изменения «предпочтений» в памяти, новые tool allowlists в notes.
- Human review для promotion из scratchpad в long-term store.

**Связь с угрозами**: ASI01, ASI06, context poisoning в MITRE ATLAS.

**Источники**: OWASP Agentic ASI06, MITRE ATLAS (poisoning techniques), NIST AI RMF data integrity themes.