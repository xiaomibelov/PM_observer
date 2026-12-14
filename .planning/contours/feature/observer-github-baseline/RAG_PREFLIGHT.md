# RAG preflight — feature/observer-github-baseline

Дата: 2026-12-14.

## Команда и cwd

Выполнено в bounded subshell, затем cwd возвращён в `/Users/mac/agents_place/canvas`:

```bash
(cd /Users/mac/agents_place/kimi_PM && node tools/rag/pm-rag-agent-preflight.mjs --role executor --contour feature/observer-github-baseline --area workspace --query "Observer GitHub canonical PM_observer локальная директория canvas параллельная разработка" --top-k 5 --format md)
```

Фактический cwd после subshell, подтверждённый `pwd`:

```text
/Users/mac/agents_place/canvas
```

## Фактический результат

Exit code: `2`.

Combined stdout/stderr:

```text
RAG_SEARCH_ERROR: exit=2 signal=none; next_action=check the search CLI, its stderr and the provided index/facts; RAG_CONFIG_ERROR: cannot read index: ENOENT: no such file or directory, stat '.planning/contours/feature/processmap-agent-rag-coverage-and-validation-hardening-v1/RAG_SEARCH_INDEX_BALANCED.json'
```

Статус: `DEGRADED`. Настроенный RAG index недоступен; поисковый контекст не получен. RAG не исправлялся. Эта вспомогательная ошибка не блокирует GitHub baseline и не используется как evidence состояния GitHub или ProcessMap.
