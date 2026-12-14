# ACCESS PREFLIGHT — feature/canvas-workspace-bootstrap

Дата: 2026-12-14.

| Root / назначение | Проверка | Результат |
|---|---|---|
| `/Users/mac/agents_place/canvas` — TARGET и единственный write root | `pwd`, `realpath .`, `ls -la`; запись `PLAN.md` через `Write` | `READ_OK`, `WRITE_OK`; realpath `/Users/mac/agents_place/canvas`; PLAN записан по ожидаемому contour path |
| `/Users/mac/agents_place/kimi_PM` — эталон организации | `realpath .`; чтение `AGENTS.md` | `READ_OK`; realpath `/Users/mac/agents_place/kimi_PM`; запись не выполнялась |
| `/Users/mac/agents_place/kimi_PM/.canonical/corp/processmap` — применимый ProcessMap contract | чтение `AGENTS.md` | `READ_OK`; использованы только организационные принципы, продуктовые настройки не переносятся |
| `/srv/obsidian/project-atlas/ProcessMap` — обязательный пользовательский context root | `test -d` | `PARTIAL_CONTEXT`: `NOT_FOUND`, directory does not exist, проверка вернула exit 44 |
| `/Users/mac/agents_place/kimi_PM/server-backup/srv/obsidian/project-atlas/ProcessMap` — optional исторический supplemental context | чтение mirrored `EPIC BOARD.md`, `ACTIVE TASKS.md`, Git/release contract | `READ_OK`; сведения считаются историческими, не current project truth |
| `/Users/mac/agents_place/kimi_PM/tools/pm-agent-mirror-report.sh` — будущий mirror entrypoint | чтение конкретного пути | `NOT_FOUND`: файл не существует; финальное решение по mirror фиксируется на стадии MIRROR |

## Границы

- `CONTOUR_DIR`: `/Users/mac/agents_place/canvas/.planning/contours/feature/canvas-workspace-bootstrap`.
- `WRITE_ROOTS`: только `/Users/mac/agents_place/canvas`.
- TARGET и SOURCE имеют разные realpath и не вложены друг в друга.
- Обход отказов, symlink, запись в SOURCE и чтение секретов не применялись.

**Verdict:** `ACCESS_PREFLIGHT_OK_WITH_PARTIAL_CONTEXT`. Недоступность `/srv/...` ограничивает актуальность Obsidian-контекста, но не блокирует разрешённый файловый baseline в пустом TARGET.
