# RAG_PREFLIGHT — audit/canvas-reuse-boundary

## Skill gate

`processmap-agent` не представлен в runtime skill registry, поэтому активация через Skill tool невозможна. Применимые `AGENTS.md` прочитаны напрямую.

Команда из `/Users/mac/agents_place/kimi_PM`:

```bash
./tools/pm-skill-check.sh
```

Фактический результат, exit `0`:

```text
OK: all required ProcessMap skills are present.
```

## Обязательный RAG preflight

Working directory: `/Users/mac/agents_place/kimi_PM`.

```bash
node tools/rag/pm-rag-agent-preflight.mjs --role planner --contour audit/canvas-reuse-boundary --area canvas --query "переиспользование ProcessMap canvas отдельная программа BpmnStage BPMN runtime HostAdapter выделение пакета зависимости паритет" --top-k 8 --format md
```

Фактический результат, exit `2`, stdout/stderr сохранены без подмены:

```text
RAG_SEARCH_ERROR: exit=2 signal=none; next_action=check the search CLI, its stderr and the provided index/facts; RAG_CONFIG_ERROR: cannot read index: ENOENT: no such file or directory, stat '.planning/contours/feature/processmap-agent-rag-coverage-and-validation-hardening-v1/RAG_SEARCH_INDEX_BALANCED.json'
```

Статус: `DEGRADED`. RAG prior art и возможные содержащиеся там факты пользовательских отклонений не получены. RAG не исправлялся; статический read-only аудит продолжен. Формальные `REVIEW_PASS` не используются как доказательство принятой пользователем производительности.

## Obsidian context

Обязательный путь `/srv/obsidian/project-atlas/ProcessMap` отсутствует на этой машине (`ls`: `No such file or directory`). Это `PARTIAL_CONTEXT`.

Доступен исторический mirror `/Users/mac/agents_place/kimi_PM/server-backup/srv/obsidian/project-atlas/ProcessMap`. Он read-only и используется только как supplemental context, не как актуальный canonical source.

Фактически прочитаны:

- `_Imported/20260514/From-Obsidian-Vault-PROCESSMAP/EPIC BOARD.md` и `ACTIVE TASKS.md` — исторические приоритеты, save/version и telemetry contracts; не доказательство текущего runtime.
- `Audits/Diagram Property Overlays Performance Audit.md` — исторические overlay DOM inflation и versions head-check findings.
- `Audits/Diagram Baseline No Overlays Canvas Profile.md` — несмотря на `REVIEW_PASS`, текст прямо фиксирует субъективно медленный canvas после пяти performance-fix контуров. Это учтено как пользовательское непринятие производительности.
- `_Imported/20260514/From-Obsidian-Vault-PROCESSMAP/PROJECT ATLAS/BPMN 123/10_Canvas_adapter_source_map.md` — предыдущий local-only source map прямо запрещал прямой `BpmnStage`/`ProcessStage` reuse из-за session/save coupling и выделял `createBpmnRuntime` как low-level seam.

Факты из этих заметок отделены от текущего кода и процитированы в `CANVAS_CAPABILITY_INVENTORY.md`/`PARITY_TEST_PLAN.md`. Поскольку RAG вернул ошибку, никаких дополнительных «возвращённых preflight фактов» не существует; отсутствующий RAG context не реконструировался.

## Graph context

В SOURCE найден `graphify-out/processmap-current/graph.json`, но SOURCE contract предупреждает, что workspace graph snapshots не заменяют текущий corp source truth. Полный graphify pipeline не запускался: он создаёт/обновляет артефакты и несовместим с read-only контуром и разрешённой file map. Выводы аудита опираются на фактический canonical frontend checkout, а не на graph snapshot.

## Baseline qualification

- SOURCE root `/Users/mac/agents_place/kimi_PM` не является Git-репозиторием.
- Исследуемый frontend checkout: `/Users/mac/agents_place/kimi_PM/.canonical/corp/processmap-frontend`.
- До аудита: branch `feature/browser-run-contract`, HEAD `8f92f5cb1bc2b424b493c04ab8e5b885f1031727`; tracked `status`, unstaged/cached diff пусты.
- Существующие untracked `tools/browser-run/**` предшествуют контуру и не изменяются. Изменённых canvas-файлов не обнаружено, поэтому `MIXED_WORKING_TREE` для canvas не присвоен.
- Локальный HEAD не проверялся сетевым `ls-remote`: такая свежесть не требовалась для read-only исследования зафиксированного локального baseline и не должна выдаваться за доказанную.
