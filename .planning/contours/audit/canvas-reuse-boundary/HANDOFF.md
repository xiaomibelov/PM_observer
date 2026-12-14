# HANDOFF — audit/canvas-reuse-boundary

## Статус

`DEGRADED`: read-only аудит и план подготовлены, но RAG index и актуальный `/srv` Obsidian root недоступны, а обязательный mirror script отсутствует. Продуктовый runtime не запускался; performance values не измерялись.

## Краткий вывод

**Рекомендуемая граница:** вариант A — `@processmap/canvas` внутри `processmap-frontend/packages/processmap-canvas`, с узким public API, отдельными `ProcessMapAdapter`/`ObserverAdapter` и versioned package artifact для Observer. `createBpmnRuntime` — существующий low-level seam; `BpmnStage` нельзя публиковать как black box из-за смешанных host responsibilities. Observer подключается только через artifact, без SOURCE binding.

Подробности: [EXTRACTION_OPTIONS.md](EXTRACTION_OPTIONS.md), [HOST_ADAPTER_CONTRACT.md](HOST_ADAPTER_CONTRACT.md), [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md).

## Основные связанности

- `src/components/process/BpmnStage.jsx` напрямую владеет BPMN API, session CAS/meta, outbox, snapshots, telemetry, feature flags, subprocess и product overlays.
- `src/features/process/bpmn/persistence/createBpmnPersistence.js` соединяет local/remote precedence с global saveCoordinator/CAS и browser storage.
- `src/features/process/bpmn/copy-paste/`, `clipboard/`, `src/features/process/propertyCrudBoundary.js` и overlay buses содержат module/window globals.
- `src/components/ProcessStage.jsx` и `src/components/processStage/**` владеют sessions, interview/AI, versions/conflicts, file import projections и playback orchestration.
- CSS/assets распределены между bpmn-js imports, feature-local styles и application-wide `src/styles/**`; они должны войти в explicit package exports.

Полная карта: [CANVAS_DEPENDENCY_MAP.md](CANVAS_DEPENDENCY_MAP.md). Возможности: [CANVAS_CAPABILITY_INVENTORY.md](CANVAS_CAPABILITY_INVENTORY.md).

## Критические риски

1. **Потеря XML/extensions/save behavior:** Camunda/Zeebe/robotmeta, unknown fragments, subprocess planes, copy/paste и conflict/CAS должны проверяться через readback, а не только import.
2. **Глобальное состояние:** overlay prototype patch, profiler, drag/softLock/ops/property/clipboard singletons могут смешать два host или два runtime.
3. **Performance:** исторический mirror фиксирует субъективную медлительность после performance fixes; real pointer drag и jank/frame drops обязательны. Текущий viewport culling отключён после regression и не должен silently включиться.
4. **Baseline gaps:** contract manifest содержит quarantined context-pad drag и TextAnnotation render-loop scenarios; они не считаются PASS.
5. **Distribution gate:** вариант A требует versioned npm/tarball artifact с provenance. Каталог в SOURCE сам по себе не даёт автономной Observer сборки.

Parity и performance gates: [PARITY_TEST_PLAN.md](PARITY_TEST_PLAN.md).

## Созданные документы

- [PLAN.md](PLAN.md)
- [RAG_PREFLIGHT.md](RAG_PREFLIGHT.md)
- [CANVAS_CAPABILITY_INVENTORY.md](CANVAS_CAPABILITY_INVENTORY.md)
- [CANVAS_DEPENDENCY_MAP.md](CANVAS_DEPENDENCY_MAP.md)
- [HOST_ADAPTER_CONTRACT.md](HOST_ADAPTER_CONTRACT.md)
- [EXTRACTION_OPTIONS.md](EXTRACTION_OPTIONS.md)
- [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md)
- [PARITY_TEST_PLAN.md](PARITY_TEST_PLAN.md)
- [HANDOFF.md](HANDOFF.md)
- [STATE.json](STATE.json)

Существующие TARGET baseline files не редактировались. Других files/directories в audit contour нет.

## Git-proof

### До

- `SOURCE root`: `/Users/mac/agents_place/kimi_PM`, realpath совпадает, не Git worktree; branch/HEAD/status/diff для root не определены.
- Исследуемый SOURCE repo: `/Users/mac/agents_place/kimi_PM/.canonical/corp/processmap-frontend`, realpath совпадает; branch `feature/browser-run-contract`; HEAD `8f92f5cb1bc2b424b493c04ab8e5b885f1031727`; remote `origin=https://gitlab.cyberchef.tech/kitchen/vv-processmap/processmap-frontend.git`.
- До: tracked status/diff/cached diff/diffstat пусты. Существующие untracked `tools/browser-run/**`: `USAGE.md`, `lib/{contract,execute,viewportGlobalSetup}.mjs`, `playwright.config.mjs`, `registry.json`, `run.mjs`, `tests/{cli,contract}.test.mjs`.
- `TARGET`: `/Users/mac/agents_place/canvas`, realpath совпадает; branch `main`; HEAD `UNBORN`; remote отсутствует. Diff/cached diff/diffstat пусты; baseline `.gitignore`, `AGENTS.md`, `README.md`, `.planning/contours/feature/canvas-workspace-bootstrap/**` уже существовали как untracked.
- Realpath SOURCE и TARGET различны; неожиданной вложенности нет.

### После

- SOURCE repo имеет тот же branch/HEAD/remote; tracked status/diff/cached diff/diffstat остаются пустыми; untracked list совпадает с исходным. Canvas `MIXED_WORKING_TREE` не возникал.
- SOURCE root по-прежнему не Git worktree. Доказательство неизменности охватывает исследуемый nested frontend repo; полный побайтовый snapshot всех SOURCE archives не создавался.
- TARGET остаётся `main`/`UNBORN`, без remote; diff/cached diff/diffstat пусты, поскольку tracked baseline/commit отсутствует.
- В untracked inventory добавлены ровно десять документы текущего audit contour. Существующий bootstrap inventory остался в списке.
- Fetch, pull, checkout, reset, clean, commit, push, PR/MR, merge, release, deploy, remote configuration и другие Git mutations не выполнялись.

## Проверки

- `PASS`: file map — только разрешённые документы в contour root; symlink отсутствуют.
- `PASS`: статическая структура и source references сверены с фактическим canonical frontend code.
- `PASS`: локальные Markdown links в созданных docs разрешаются; ссылок на несуществующие local documents нет. Будущие code paths обозначены как планы, не как существующие modules.
- `PASS`: placeholder scan не нашёл `TBD`, `TODO`, `implement later`, `fill in details`.
- `NOT_APPLICABLE`: product build/tests отсутствуют в TARGET и не запускались; SOURCE test/build commands в read-only audit не запускались.
- `DEGRADED`: RAG exit `2` из-за отсутствующего configured index; точная ошибка в RAG_PREFLIGHT.
- `PARTIAL_CONTEXT`: `/srv/obsidian/project-atlas/ProcessMap` отсутствует. Historical SOURCE mirror прочитан только как supplemental context.

## Mirror

`MIRROR_BLOCKED`: `/Users/mac/agents_place/kimi_PM/tools/pm-agent-mirror-report.sh` не существует (`Read`: file does not exist). Интерфейс нельзя проверить; mirror не выполнялся, запись в SOURCE/Obsidian не предпринималась. Альтернативный mirror path не создавался.

## Следующий допустимый шаг

Отдельный контур **`feature/canvas-characterization-baseline`** (C1 из IMPLEMENTATION_PLAN): characterization tests, real pointer scenarios и performance baseline в isolated SOURCE worktree до любого package move.

Нужен новый явный owner approve на execution и на запись tests/evidence в SOURCE worktree. Этот handoff сам контур не запускает. Package extraction, Observer shell, watcher/MCP/tray и любые product changes остаются закрытыми последующими gates.
