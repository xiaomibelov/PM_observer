# RAG PREFLIGHT — feature/canvas-workspace-bootstrap

**Статус:** `DEGRADED`.

Запущена обязательная команда из `/Users/mac/agents_place/kimi_PM` без `--out`, чтобы ничего не записывать в SOURCE:

```bash
node tools/rag/pm-rag-agent-preflight.mjs --role executor --contour feature/canvas-workspace-bootstrap --area workspace --query "подготовка новой директории canvas самостоятельный репозиторий переиспользование ProcessMap canvas без копирования продукта" --top-k 5 --format md
```

**Фактический результат:** exit code `2`.

```text
RAG_SEARCH_ERROR: exit=2 signal=none; next_action=check the search CLI, its stderr and the provided index/facts; RAG_CONFIG_ERROR: cannot read index: ENOENT: no such file or directory, stat '.planning/contours/feature/processmap-agent-rag-coverage-and-validation-hardening-v1/RAG_SEARCH_INDEX_BALANCED.json'
```

Причина подтверждена чтением `tools/rag/pm-rag-agent-preflight.mjs`: встроенный `DEFAULT_INDEX` указывает на отсутствующий файл. В `rag-index/` присутствует другой индекс, но обязательный запуск уже завершился ошибкой; конфигурация и индексы SOURCE не изменялись и повторный альтернативный запуск не подменяет этот результат.

RAG prior art не получен. Решения контура опираются на явное пользовательское задание, прочитанные AGENTS/contracts и файловый audit. Ошибка не использовалась как основание для продуктовых изменений.
