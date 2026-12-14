# Canvas Reuse Implementation Plan

> Для будущих исполнителей: выполнять только один контур после отдельного owner approve, с `executing-plans` или `subagent-driven-development` по выбору владельца. Этот документ не открывает execution gate.

**Goal:** выделить один переиспользуемый `@processmap/canvas`, сохранить поведение ProcessMap и открыть один локальный BPMN XML в Observer через `HostAdapter` до появления watcher/MCP/tray.

**Architecture:** вариант A из `EXTRACTION_OPTIONS.md`: пакет `processmap-frontend/packages/processmap-canvas` с узким public API, ProcessMapAdapter и versioned artifact для Observer. Сначала characterization/performance baseline, затем move-only slices и host seams. Observer использует package artifact, а не SOURCE path.

**Tech Stack:** Node 20, ESM, React 18, bpmn-js/diagram-js/bpmn-moddle, CodeMirror 6, Vitest/Node tests, Playwright, Vite.

**Spec:** `CANVAS_CAPABILITY_INVENTORY.md`, `CANVAS_DEPENDENCY_MAP.md`, `HOST_ADAPTER_CONTRACT.md`, `PARITY_TEST_PLAN.md` в текущем audit contour.

## Global constraints

- SOURCE в текущем audit read-only; все пути ниже — планы для отдельных approved execution contours.
- Нет копирования canvas в TARGET, symlink, submodule, `file:` или runtime binding на SOURCE.
- Нет broad refactor и «улучшений» внутри move contours; compatibility reexports сохраняют старые imports до отдельного cleanup.
- Watcher, MCP, tray и schema generation не входят в extraction или vertical slice.
- Никаких commit/push/MR/merge/deploy без отдельного owner approve.
- Все performance values сначала измеряются; этот audit не задаёт фиктивный baseline.
- Известные quarantined tests и историческая субъективная медлительность остаются видимыми в acceptance evidence.

## Dependency graph

`C1 baseline → C2 runtime package → C3 interactions/XML → C4 HostAdapter + ProcessMap migration → C5 Observer shell → C6 local vertical slice → C7 advanced parity slices → C8+ Observer integrations`.

Artifact distribution gate находится между C4 и C6. C5 может подготовить shell без canvas dependency, но C6 нельзя начинать до доступности pinned package artifact.

---

## C1 — `feature/canvas-characterization-baseline`

**Цель:** зафиксировать текущее поведение и производительность ProcessMap до перемещения кода.

**Разрешённые пути (SOURCE, после approve):**
- `src/components/process/BpmnStage.char.test.jsx` и новые focused `BpmnStage.*.char.test.jsx`.
- `src/components/ProcessStage.char.test.jsx` и focused characterization tests.
- `src/test-utils/canvasChar.jsx` только при необходимости поддержки сценариев.
- `src/features/process/bpmn/**/*.test.mjs`, `*.char.test.jsx`, `*.vitest.mjs` для существующих modules.
- `e2e/canvas-reuse-parity.spec.mjs`, `e2e/helpers/canvasReuse*` и новые fixtures под `e2e/fixtures/canvas-reuse/`.
- `contract-suite/manifest.json` для регистрации новых сценариев.
- `.planning/contours/feature/canvas-characterization-baseline/**` для evidence.

**Запрещено:** перемещать production files, менять imports/behavior, включать culling, чинить обнаруженные bugs, обновлять dependencies, запускать deploy.

**Входы:** утверждённый audit; чистый/изолированный SOURCE worktree; доступный локальный test environment.

**Артефакты:** tests, fixtures, registered canvas contracts, baseline report с environment/commit/firmware-independent browser details, raw pointer/frame/network traces.

**Приёмка:**
- Все сценарии из `PARITY_TEST_PLAN.md` имеют executable characterization или явный `BLOCKED/DEGRADED` с причиной.
- Реальный pointer drag измерен отдельно от programmatic `modeling.moveShape`.
- Сохранены baseline jank/frame drops/long tasks, typing latency, `__PM_DIFF_CALLS__`, network counts и destroy/recreate leaks.
- Существующие `todo` contracts из manifest не выдаются за PASS; известные failures занесены в baseline.
- Стандартные declared test commands, покрывающие изменения, проходят либо фиксируют pre-existing failure без подмены результата.

**STOP:** dirty canvas baseline; runtime environment недоступен после разрешённой настройки; characterization требует behavior change; результаты нестабильны без зафиксированного variance.

**Rollback:** owner-approved revert только новых test/evidence файлов; production diff должен остаться нулевым. Не использовать reset/clean.

---

## C2 — `feature/canvas-package-runtime-seam`

**Цель:** создать минимальный пакет и переместить только низкоуровневый runtime без изменения внешнего поведения.

**Разрешённые пути (SOURCE):**
- `packages/processmap-canvas/package.json`, `src/index.js`, `src/runtime/**`, `src/styles/**`, `src/**` только для runtime dependencies из approved file list.
- `package.json`, `package-lock.json`, Vite/Vitest config только для workspace/test resolution.
- Существующие `src/features/process/bpmn/runtime/**`, непосредственно перемещаемые pure helpers и compatibility reexports.
- Focused tests и `contract-suite/manifest.json`.
- `.planning/contours/feature/canvas-package-runtime-seam/**`.

**Запрещено:** Observer code, HostAdapter product implementation, save/API migration, broad BpmnStage decomposition, watcher/MCP/tray, dependency upgrade, включение viewport culling.

**Входы:** C1 PASS; назначен package owner; approved exact source→destination file list; выбранные exports `createBpmnRuntime` и descriptors.

**Артефакты:** buildable package manifest, public exports, compatibility reexports, import-purity test, package unit tests.

**Приёмка:**
- Import package не создаёт network/timers/global patches.
- Viewer/modeler import/create/export/destroy работают через package на тех же fixtures.
- ProcessMap использует тот же package source; old и new entry points ссылаются на одну реализацию.
- `npm run test:char`, relevant unit tests, `check:graphs`, contract validation и ProcessMap browser parity проходят.
- Package artifact content list не содержит ProcessMap API/session modules или secrets.

**STOP:** требуется незапланированный host import; изменение bpmn-js version; behavioral diff; необходимо скопировать файл вместо move/reexport.

**Rollback:** вернуть move и workspace wiring через owner-approved revert; compatibility paths позволяют восстановить прежний import graph одним контуром.

---

## C3 — `feature/canvas-interaction-xml-package`

**Цель:** добавить в пакет interactions, XML editor и generic overlays маленькими проверяемыми slices.

**Разрешённые пути (SOURCE):**
- `packages/processmap-canvas/src/{interaction,context-menu,copy-paste,overlays,xml-editor,diff,lint,templates,playback}/**` — только существующие canvas mechanics.
- Связанные current paths под `src/features/process/bpmn/`, `src/components/process/bpmnXmlEditor/` с compatibility reexports.
- `src/components/process/BpmnStage.jsx` только для замены imports/передачи callbacks.
- Соответствующие styles/assets, tests, fixtures и `contract-suite/manifest.json`.
- `.planning/contours/feature/canvas-interaction-xml-package/**`.

**Запрещено:** ProcessStage/AppShell migration; ProcessMap session/save logic в package; изменение menu/action semantics; redesign UI; добавление новых capabilities.

**Входы:** C2 parity PASS; C1 pointer baseline; exact file map по каждому subslice.

**Артефакты:** reusable interaction modules, scoped styles/assets, per-slice parity evidence.

**Приёмка:**
- Selection continuity, real drag, pan/zoom/resize, undo/redo, local clipboard, context actions, XML editing/lint/export, overlays и templates совпадают с C1.
- Каждый subslice независимо проверяется в ProcessMap до следующего.
- Нет global selection/clipboard/listener sharing между двумя mounted instances.
- Observer-specific code отсутствует.

**STOP:** parity падает; singleton требует broad refactor вне file map; screenshot import остаётся единственным evidence; pointer harness не запускает реальный gesture.

**Rollback:** revert только последнего subslice и восстановить compatibility reexport; ранее accepted slices не откатываются.

---

## C4 — `feature/processmap-canvas-host-adapter`

**Цель:** реализовать документированный HostAdapter и перевести ProcessMap на него без потери save/CAS и product features.

**Разрешённые пути (SOURCE):**
- `packages/processmap-canvas/src/**` для contract types, host ports и instance-scoped runtime composition.
- `src/integrations/processMapCanvasAdapter.js` и focused modules под `src/integrations/processMapCanvas/` — будущие host-only implementations.
- `src/components/process/BpmnStage.jsx`, `stage/wiring/bpmnWiring.js`, `stage/imperative/**` для compatibility wiring.
- `src/components/ProcessStage.jsx` и `src/components/processStage/**` только для передачи adapter/capabilities/callbacks.
- `src/features/process/bpmn/{persistence,save,snapshots}/**`, `src/features/process/propertyCrudBoundary.js` только для введения explicit ports/instance scope.
- `src/features/session/**`, `src/lib/api*` только если отдельная exact file map требует адаптации существующего вызова; endpoint semantics не меняются.
- Tests, contract manifest и `.planning/contours/feature/processmap-canvas-host-adapter/**`.

**Запрещено:** изменение REST contracts, save ordering, conflict policy, feature defaults; Observer integration; singleton cleanup за пределами approved seams.

**Входы:** C1–C3 PASS; утверждённый `HOST_ADAPTER_CONTRACT.md`; ProcessMap capability matrix.

**Артефакты:** ProcessMapAdapter, normalized capabilities, optional-method results, static forbidden-import guards, isolation tests.

**Приёмка:**
- Все включённые ProcessMap features имеют adapter implementation; unsupported optional methods не делают ProcessMap fallback.
- Save/CAS/409/offline/outbox/subprocess/properties/templates/playback parity подтверждён.
- Два runtime в одном browser не делят global mutable state; dispose scoped и идемпотентен.
- Performance не хуже C1 baseline по предварительно согласованному variance budget.
- Current 59-method facade работает как compatibility layer; новый Observer не обязан его реализовывать.

**STOP:** adapter вызывает новый hidden fallback; поведение ProcessMap меняется без explicit contract; требуется backend change; performance regression повторяется после контрольного rerun.

**Rollback:** ProcessMap возвращается на compatibility facade и прежние host calls через revert C4; пакет C2/C3 остаётся на месте.

---

## C5 — `feature/observer-minimal-shell`

**Цель:** подготовить отдельный minimal Observer shell и local document selection без canvas integration.

**Разрешённые пути (TARGET):**
- `package.json`, `package-lock.json`, `index.html`, `vite.config.js` — будущие minimal frontend files.
- `src/main.jsx`, `src/App.jsx`, `src/styles.css`, `src/documents/LocalDocumentStore.js` — будущий minimal local document shell.
- `src/**/*.test.*` и declared test config только для shell behavior.
- `.planning/contours/feature/observer-minimal-shell/**`.

**Запрещено:** `@processmap/canvas` dependency до artifact gate; SOURCE binding; watcher/MCP/tray; backend; schema generation; скопированные ProcessMap UI files.

**Входы:** C4 PASS; separate TARGET owner approve; выбранные local XML document rules.

**Артефакты:** автономный shell, local XML picker/open placeholder, stable local document id, tests.

**Приёмка:** shell запускается и выбирает/читает один валидный локальный BPMN XML; invalid file даёт inline error; нет ProcessMap requests/imports; build/test команды реально объявлены и проходят.

**STOP:** требуется ProcessMap runtime code для shell; нужен file watcher для первичного open; неопределённый package distribution блокирует последующий C6 и фиксируется заранее.

**Rollback:** revert C5 file map; существующий TARGET baseline не перезаписывается.

---

## C6 — `feature/observer-canvas-vertical-slice`

**Цель:** один локальный BPMN XML открывается в TARGET через общий canvas и ObserverAdapter.

**Разрешённые пути (TARGET):**
- `package.json`, `package-lock.json` — только pinned versioned `@processmap/canvas` artifact и необходимые direct dependencies.
- `src/canvas/ObserverAdapter.js`, `src/canvas/observerCapabilities.js`, `src/canvas/CanvasDocument.jsx` — будущие host integration files.
- `src/App.jsx`, `src/styles.css`, `src/documents/LocalDocumentStore.js` только для canvas mount/open/save flow.
- `e2e/observer-canvas-vertical.spec.*`, fixtures и tests.
- `.planning/contours/feature/observer-canvas-vertical-slice/**`.

**Запрещено:** file:/symlink/submodule/copied source; ProcessMap session/API/auth; watcher/MCP/tray; broad feature enablement; изменение SOURCE.

**Входы:** C5 PASS; C4 package parity PASS; доступный pinned artifact с source commit/provenance; утверждённый minimal Observer capability set.

**Артефакты:** ObserverAdapter, один end-to-end local XML open, adapter missing-method/network guards, parity results.

**Приёмка:**
- Local XML открывается через тот же package build, что прошёл ProcessMap parity.
- Selection, real pointer drag, pan/zoom, resize, undo/redo, XML view/export и destroy/recreate работают в заявленном scope.
- Reopen возвращает текущий XML; если save включён, local save/journal подтверждён фактическим readback.
- Перехваченные network requests не содержат ProcessMap endpoints; package imports не содержат ProcessMap host modules.
- Performance сравнивается с C1/ProcessMap на одинаковом fixture и environment; jank регистрируется, даже если функциональный PASS.

**STOP:** требуется SOURCE mutation; package artifact недоступен; Observer нуждается в неподдерживаемом host method; любой скрытый fallback; vertical slice работает только через copied implementation.

**Rollback:** revert C6 dependency/integration files; C5 shell продолжает открывать local document placeholder. Не заменять пакет локальной копией.

---

## C7 — `feature/observer-canvas-advanced-parity`

**Цель:** включать advanced capabilities отдельными vertical slices только после C6.

**Разрешённые пути (TARGET):**
- `src/canvas/**`, соответствующие UI modules и local providers под `src/features/<capability>/**`.
- Tests/fixtures/E2E для одной выбранной capability.
- `.planning/contours/feature/observer-canvas-advanced-parity/**`.

**При необходимости SOURCE:** отдельный approved package change contour с ProcessMap parity; нельзя смешивать его с TARGET UI в одном execution без явного multi-root approve.

**Запрещено:** одновременное включение всех PM features; server fallback; watcher/MCP/tray; изменение core ради Observer-only policy.

**Входы:** C6 PASS; выбранная capability и её inventory row; пользовательское решение о поддержке properties/overlays/templates/playback/diff/subprocess.

**Артефакты:** один capability slice, Observer provider и обновлённая parity matrix.

**Приёмка:** одинаковый scenario PASS в ProcessMap и Observer или различие явно принято пользователем; performance baseline сохранён; unsupported capabilities остаются disabled.

**STOP:** capability требует ProcessMap session/AI/backend без отдельного решения; различие в XML/extensions; regression базового C6.

**Rollback:** revert один capability slice и вернуть его capability flag `false`.

---

## C8+ — post-vertical Observer integrations

Эти контуры не входят в первый extraction. Каждый требует отдельного PLAN и approve после C6/C7.

### C8 — `feature/observer-directory-watcher`

- **Цель:** наблюдение выбранных локальных directories и доставка file events в Observer document store.
- **Разрешено:** TARGET `src/watcher/**` или выбранный desktop process contour, tests и собственный planning dir.
- **Запрещено:** изменения canvas package, ProcessMap API, MCP/tray.
- **Входы:** C6 PASS и явно выбранная watcher runtime.
- **Артефакты:** watcher, event ordering/debounce tests, local read/write evidence.
- **Приёмка:** external local XML change открывается/обновляется без потери unsaved state и без canvas package changes.
- **STOP:** требуется следить за SOURCE; событие вызывает скрытый overwrite; не решён lifecycle.
- **Rollback:** отключить watcher registration и revert C8; ручной open C6 остаётся.

### C9 — `feature/observer-mcp`

- **Цель:** expose Observer read/actions через отдельно утверждённый MCP contract.
- **Разрешено:** TARGET `src/mcp/**`/desktop process paths, tests, planning dir.
- **Запрещено:** canvas internals, watcher/tray changes, remote services.
- **Входы:** C6 PASS; approved MCP methods/security boundary.
- **Артефакты:** MCP adapter, contract tests и real local call evidence.
- **Приёмка:** MCP читает/открывает локальный document через Observer service; canvas получает стандартный adapter call.
- **STOP:** нужен секрет/remote transport без approve; MCP обходит document permissions.
- **Rollback:** остановить registration и revert C9; local UI сохраняется.

### C10 — `feature/observer-tray-desktop`

- **Цель:** tray/desktop lifecycle поверх работающего Observer shell.
- **Разрешено:** TARGET desktop/tray paths, tests, planning dir.
- **Запрещено:** canvas package changes и MCP/watcher implementation.
- **Входы:** C6 PASS; выбранный desktop runtime.
- **Артефакты:** lifecycle integration и start/stop/reopen evidence.
- **Приёмка:** repeated open/close не дублирует canvas runtime/listeners и не теряет local XML.
- **STOP:** требуется установка нового runtime вне approve; shared singleton мешает lifecycle.
- **Rollback:** revert desktop entry points; web shell C6 остаётся.

### C11 — `feature/observer-schema-generation`

- **Цель:** генерировать производные схемы из локального BPMN через Observer service.
- **Разрешено:** TARGET `src/schema/**`, generated output policy, tests, planning dir.
- **Запрещено:** ProcessMap backend orchestration и изменение canvas model semantics.
- **Входы:** C6 PASS; approved output schema и write locations.
- **Артефакты:** generator, golden files, real local input→output proof.
- **Приёмка:** идентичный BPMN даёт идентичную схему; canvas остаётся viewer/editor, а не владельцем генерации.
- **STOP:** output path вне WRITE_ROOT; требуется ProcessMap API.
- **Rollback:** revert generator/output files только в approved scope; исходный XML не удалять.

## Следующий рекомендуемый контур

Только **C1 `feature/canvas-characterization-baseline`**. Он должен получить отдельный approve и isolated SOURCE worktree. До его acceptance нет основания начинать package moves или Observer runtime integration.
