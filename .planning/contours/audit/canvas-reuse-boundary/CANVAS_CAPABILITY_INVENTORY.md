# CANVAS_CAPABILITY_INVENTORY

## Evidence scope

Audit baseline: `/Users/mac/agents_place/kimi_PM/.canonical/corp/processmap-frontend` at HEAD `8f92f5cb1bc2b424b493c04ab8e5b885f1031727`. Tracked canvas content is clean, so source references describe both HEAD and the inspected working-tree content. Existing untracked `tools/browser-run/**` is outside the canvas baseline and is not treated as canvas evidence.

Ниже `src/...` означает путь внутри этого frontend checkout. Аудит статический: runtime, build и тесты не запускались, новые performance-значения не измерялись. «Можно без изменений» означает технически автономный модуль по текущим импортам; публичный API общего пакета всё равно должен быть зафиксирован отдельным implementation-контуром.

Легенда границы:

- **CORE** — кандидат в общий пакет без продуктовой логики.
- **ADAPTER** — механика общая, но текущая точка входа требует `HostAdapter` или отделения orchestration.
- **PM** — ProcessMap-only orchestration/data/UI; не входит в автономный Observer без отдельного решения.

## 1. Runtime creation/destruction — FOUND

- **Entry points:** `src/features/process/bpmn/runtime/createBpmnRuntime.js:104` (`createBpmnRuntime`, `init`, `destroy`), `src/components/process/BpmnStage.jsx:4534` (`destroyRuntime`), `:4785` (`ensureViewer`), `:4872` (`ensureModeler`).
- **Mode:** оба; runtime выбирает динамический `NavigatedViewer`/`Modeler`, stage хранит отдельные refs и init-promises.
- **Dependencies:** `bpmn-js`, DOM containers, `zoomScrollLifecycle`, `eventBusErrorGuard`, `commandContextCapture`, DI healing, annotation layer wrapping, React refs/effects.
- **Direct host coupling:** `recordSaveDiagnostic` из ProcessMap session diagnostics; `window.__FPC_E2E_*`; `BpmnStage` уничтожает также coordinator, outbox, overlays, telemetry-related subscriptions.
- **Reuse:** низкоуровневый `createBpmnRuntime` — **CORE** после инъекции diagnostics/trace. Полный `destroyRuntime` — **ADAPTER**, потому что teardown смешан с host singleton registries.
- **PM-only:** session activation и cache policy в `BpmnStage.jsx:5724`.
- **Parity:** повторные `init → import/create → destroy → init` на одном и новом container; один `.bjs-container`, нет stale events/timers, refs/E2E hooks очищены, повторный XML работает.

## 2. Viewer/modeler и read-only presentation — FOUND

- **Entry points:** `BpmnStage.jsx:4794` (viewer), `src/features/process/bpmn/stage/wiring/bpmnWiring.js:311` (modeler), `BpmnStage.jsx:6704-6715` (два слоя).
- **Mode:** оба одновременно существуют и переключаются через `view`; viewer использует `NavigatedViewer`, modeler получает custom modules и drilldown.
- **Dependencies:** `bpmn-js`, custom modules, `pm`, `camunda`, `zeebe`, `pmv4` moddle descriptors.
- **Direct host coupling:** `useFeatureFlag` и ProcessMap `view` contract (`viewer`, `editor`/`diagram`, `xml`).
- **Reuse:** constructors и moddle registration — **CORE**; React composition — **ADAPTER**.
- **PM-only:** TO BE mock/underlay layers вокруг этих режимов.
- **Limitation:** это не полноценная permission model. `locked` находится в `ProcessStage`, а `BpmnStage` не получает его; viewer-mode визуально ограничивает редактирование, но общий пакет должен явно вводить `canEdit/readOnly`.
- **Parity:** одинаковый XML в обоих режимах; viewer не допускает model mutation через UI; modeler допускает разрешённые команды; переключение не пересоздаёт/не теряет XML и selection.

## 3. BPMN XML import/export и новая диаграмма — FOUND

- **Entry points:** `createBpmnRuntime.js:475` (`load`), `:548` (`createDiagram`), `:591` (`getXml`); `src/features/process/bpmn/stage/imperative/sections/xmlApi.js:23`; `BpmnStage.jsx:4712` (backend/cache load), `:5703` (`seedNew`).
- **Mode:** import оба; create/export только modeler.
- **Dependencies:** `importXML`, `saveXML`, `createDiagram`, `messageFlowDialect`, `importDiHeal`, `saveXmlSafely`, `validateBpmnXmlText`.
- **Direct host coupling:** `xmlApi.importXmlText` сначала вызывает `persistXmlSnapshot`; backend/cache/draft precedence; localStorage; CAS; `window.__PM_DIFF_CALLS__`; template-stripped global event.
- **Reuse:** `runtime.load/createDiagram/getXml`, dialect и DI healing — **CORE**; `importXmlText` и `loadFromBackend` — **ADAPTER**.
- **PM-only:** `apiGetExportZip` и export sidecars в `ProcessStage.jsx`, `src/lib/api.js:2242`; `seedFromActors` генерирует ProcessMap pool/lane seed.
- **Parity:** semantic и DI round-trip, export после pointer edit, повторное открытие, invalid XML без потери прежнего runtime, local Observer import не выполняет HTTP.

## 4. Selection и continuity после перерисовки — FOUND

- **Entry points:** `BpmnStage.jsx:3464` (emit), `:3639`/`3650` (import guard), `src/features/process/bpmn/stage/orchestration/wireBpmnStageRuntimeEvents.js:517,741`, `src/features/process/bpmn/stage/imperative/sections/selectionApi.js:139`.
- **Mode:** оба.
- **Dependencies:** bpmn-js `selection`, `elementRegistry`, `canvas` markers, `selectionFocusPlan`, `processRootSelection`, annotation paint order, AI panel adapter.
- **Direct host coupling:** selection payload включает notes/AI counts; callback в ProcessStage/sidebar; search и AI panel.
- **Reuse:** selection service, import guard, focus-plan, markers — **CORE/ADAPTER**; host enrichment отделяется через selection callback/data provider.
- **PM-only:** notes counts, AI questions, Processman focus source semantics.
- **Parity:** pointer click и multi-select; selection сохраняется по id после same-XML re-import, корректно очищается при удалённом id; Esc; root/lane/participant/annotation cases из `BpmnStage.char.test.jsx:125-337`.

## 5. Перетаскивание, move/reparent и direct editing — FOUND

- **Entry points:** `wireBpmnStageRuntimeEvents.js:683-740`, `src/features/process/bpmn/stage/diagramDragState.js`, `src/features/process/bpmn/runtime/modules/moveRetargetRules.js`, `participantBodyDragHit.js`, `forceTaskResizeRules.js`, `executeBpmnContextMenuAction.js:475` и `:577`.
- **Mode:** modeler; viewer только navigation/pan.
- **Dependencies:** bpmn-js modeling/rules/dragging/directEditing, custom rule modules, global drag bus, commandStack/outbox.
- **Direct host coupling:** drag-end запускает coordinator и outbox (`BpmnStage.jsx:5959`); direct-editing save deferral; document-level mousedown завершает editing.
- **Reuse:** rules, parent resolution, positional snapshots, drag lifecycle — **CORE**; autosave/outbox triggers — **ADAPTER**.
- **PM-only:** Camunda/robot companion remap и save semantics.
- **Parity:** обязателен реальный `page.mouse` pointer path для task, pool body/label, lane, annotation; координаты, parent, selection, DI export и save event совпадают; замерять frame drops. `BpmnStage.char.test.jsx:240` проверяет команды, но не заменяет pointer test.

## 6. Pan, zoom и zoom-scroll lifecycle — FOUND

- **Entry points:** `createBpmnRuntime.js:665-705`, `src/features/process/bpmn/stage/imperative/sections/viewportApi.js:28`, `wireBpmnStageRuntimeEvents.js:151` (overlay pan debounce), `src/features/process/bpmn/runtime/zoomScrollLifecycle.js`.
- **Mode:** оба.
- **Dependencies:** bpmn-js canvas/zoomScroll, overlays internals, RAF/timers, `stageRuntimePerformance.js`.
- **Direct host coupling:** глобальные `window` profiler hooks, ProcessMap overlay preference, scrubber callbacks.
- **Reuse:** viewport API, throttling и zoomScroll teardown — **CORE/ADAPTER**.
- **PM-only:** BottomViewportScrubber orchestration в ProcessStage.
- **Current behavior:** `zoomScroll.toggle(false)` вызывается на init/destroy; публичного enable в исследованном seam нет. Overlay culling подключаться не должен по умолчанию: в `BpmnStage.jsx:4822-4824,4924-4926` он отключён после регрессии исчезавших shapes.
- **Parity:** wheel/controls/buttons, fit, реальный pan, zoom around point, resize после pan; overlay visibility и координаты; listener teardown. Не объявлять активный culling частью текущего поведения.

## 7. Resize и восстановление viewport — FOUND

- **Entry points:** `src/features/process/bpmn/stage/viewport/useViewportResizeController.js:30`, `viewportRecovery.js`, `BpmnStage.jsx:5038`, `:6185`, `viewportApi.js:61`.
- **Mode:** оба.
- **Dependencies:** `ResizeObserver`, debounce 100 ms, `canvas.resized`, persisted `draft.bpmn_meta.viewport`, RAF/timers.
- **Direct host coupling:** viewport persisted в session `bpmn_meta`; explicit restore при subprocess return приходит prop из host.
- **Reuse:** observer/recovery/restore math — **CORE**; persistence snapshot — **ADAPTER**.
- **PM-only:** CAS patch session meta.
- **Parity:** host resize, hidden→visible, same-hash re-import, persisted restore только до user touch, explicit snapshot после navigation; нет forced reflow storm.

## 8. Undo/redo и commandStack — FOUND

- **Entry points:** `createBpmnRuntime.js:205-420`, `src/features/process/bpmn/stage/imperative/sections/historyApi.js`, `executeBpmnContextMenuAction.js:779`.
- **Mode:** modeler.
- **Dependencies:** bpmn-js commandStack private `_stack/_stackIdx`, monkey patch `commandStack.execute`, eventBus, positional context capture.
- **Direct host coupling:** командные события превращаются в ProcessMap operations и telemetry.
- **Reuse:** history facade и generic command capture — **CORE**; operation mapping/network — **ADAPTER/PM**.
- **Risk:** зависимость от private internals и monkey patch требует version-pinned bpmn-js и restore-on-destroy tests.
- **Parity:** pointer move → undo → redo; create/delete/rename/reconnect; availability state; нет повторного ops после re-import/replay.

## 9. Copy/paste: native, semantic и backend clipboard — FOUND

- **Entry points:** `src/features/process/bpmn/copy-paste/bpmnElementClipboard.js:284` (module/global clipboard), `src/features/process/bpmn/clipboard/backendBpmnClipboardController.js:46`, `executeBpmnContextMenuAction.js:828` (paste), `:1121` (copy), `BpmnStage.jsx:6494` (Ctrl/Cmd+C/V).
- **Mode:** modeler.
- **Dependencies:** bpmn-js copyPaste, moddle serialization, module singleton + `window.__FPC_BPMN_ELEMENT_CLIPBOARD__`, optional backend API.
- **Direct host coupling:** `POST/GET/DELETE` backend clipboard, sessionId, refresh через forceRemote, companion metadata CAS; backend 404/empty может fallback на local snapshot.
- **Reuse:** native/semantic snapshot mechanics — **CORE** после instance-scoped storage; clipboard controller — **ADAPTER**.
- **PM-only:** текущие REST routes и server-side paste implementation.
- **Parity:** task и expanded/collapsed subprocess; Camunda/Zeebe/robotmeta/unknown extensions; local Observer не вызывает backend; отсутствие adapter отключает copy/paste или использует явно выбранный local clipboard без скрытого ProcessMap fallback.

## 10. Context menus и element actions — FOUND

- **Entry points:** `wireBpmnStageRuntimeEvents.js:263`, `BpmnStage.jsx:3536`, `src/features/process/bpmn/context-menu/BpmnDiagramContextMenu.jsx`, `executeBpmnContextMenuAction.js:668`.
- **Mode:** события в обоих; mutating actions должны быть modeler-only.
- **Dependencies:** native + eventBus contextmenu, DOM hit testing, React UI, directEditing, modeler services, clipboard.
- **Direct host coupling:** ProcessStage владеет menu state/modal; sessionId; propertyCrudBoundary; subprocess navigation.
- **Reuse:** target resolution, action matrix, pure executors — **CORE**; React menu и action availability — **ADAPTER**.
- **PM-only:** продуктовые labels/actions, insert-between interview metadata, AI-related actions.
- **Parity:** right click на element/canvas/connection/pool; menu ownership, direct editing, create/delete/rename/copy/paste/open properties/navigation; destroy снимает native listeners.

## 11. Properties, documentation и moddle extensions — FOUND

- **Entry points:** `src/components/sidebar/controllers/useBpmnPropertiesController.js`, `src/components/sidebar/CamundaPropertiesSection.jsx`, `src/features/process/propertyCrudBoundary.js`, `BpmnStage.jsx:2610-3319`, `src/features/process/bpmn/context-menu/properties-overlay/`.
- **Mode:** modeler edit; viewer read/display.
- **Dependencies:** custom React sidebar/modal, moddle descriptors, `camundaExtensions`, `robotMeta`, property dictionary, localStorage quick pins.
- **Direct host coupling:** singleton `propertyCrudBoundary` вызывает `saveBpmnState`/`apiPutBpmnXml`; session draft/meta sync; CAS; feature flags; user-scoped localStorage.
- **Reuse:** XML/state normalization, preservation и modeler apply — **CORE**; sidebar/controller — **ADAPTER**.
- **PM-only:** dictionary delivery, session patches, existing application chrome.
- **Parity:** add/edit/delete/bulk delete, empty values semantics, listeners, unknown fragments, copy/paste, XML/save/reload parity; sidebar и XML не расходятся.

## 12. Decorations, overlays и V2 lifecycle — FOUND

- **Entry points:** `BpmnStage.jsx:1244-1653,4044-4365`, `src/features/process/bpmn/stage/decor/decorManager.js`, `src/features/process/bpmn/stage/overlay/useOverlayLifecycle.js`, `overlayLifecycleManager.js`, `v2OverlayCoordinator.js`.
- **Mode:** оба.
- **Dependencies:** bpmn-js canvas markers/overlays, DOM, React hooks, feature flags, `extractOverlaysFromBpmn`, content resolvers.
- **Direct host coupling:** draft interview/notes/AI/robot/camunda data; ProcessStage properties callbacks; module-global click/tooltip handlers; overlay visibility storage.
- **Reuse:** generic lifecycle, placement, visibility, teardown — **CORE**; content/data — **ADAPTER**.
- **PM-only:** interview, AI questions, notes/discussions, TO BE provenance/underlay, quality/coverage content.
- **Parity:** legacy vs V2 mutual exclusion, re-import/recovery/destroy, click does not start drag/pan, resize/zoom settle, no stale overlay ids. Сохранить pan optimization, но проверять реальный jank.

## 13. Subprocess navigation и preview — FOUND

- **Entry points:** `src/features/process/bpmn/stage/orchestration/bindSubprocessNavigationEvents.js`, `src/features/process/bpmn/stage/navigation/useSubprocessNavigation.js`, `BpmnStage.jsx:3582`, `src/features/process/bpmn/context-menu/BpmnSubprocessPreviewModal.jsx`.
- **Mode:** оба для drilldown; modeler для expanded/collapsed edit.
- **Dependencies:** bpmn-js drilldown module, overlays `.bjs-drilldown`, host callback, breadcrumbs.
- **Direct host coupling:** навигация между ProcessMap sessions, parent/child save/flush, App routing, cache/viewport return.
- **Reuse:** event binding, subprocess ancestor/expand helpers — **CORE**; session navigation — **ADAPTER**.
- **PM-only:** parent/child sessions, breadcrumbs state и backend synchronization.
- **Parity:** CallActivity/SubProcess, expanded/collapsed planes, return with viewport/selection, no transient empty save, child data survives import/export.

## 14. XML editor и structure view — FOUND

- **Entry points:** `src/components/process/bpmnXmlEditor/BpmnXmlEditor.jsx`, `BpmnXmlCodeEditor.jsx`, `BpmnXmlStructureView.jsx`.
- **Mode:** modeler-backed XML mode; save подключается host.
- **Dependencies:** React, CodeMirror 6 packages, DOMParser, lazy imports, CSS.
- **Direct host coupling:** parent callbacks `onChange/onSave/onReset`; current save ведёт в ProcessMap persistence. Существующий duplicate removal использует `window.confirm` (`BpmnXmlEditor.jsx:154-159`).
- **Reuse:** editor, history/search/keymap, formatting, duplicate detection, structure navigation — **CORE** после инъекции save/readOnly.
- **PM-only:** session save/status wording.
- **Parity:** typing/debounce/echo, Mod+S, format/reset, invalid XML, duplicate scan/remove, structure line navigation, destroy/recreate CodeMirror, readOnly.

## 15. BPMN lint и validation — FOUND

- **Entry points:** `src/components/process/bpmnXmlEditor/xmlLinter.js`, `src/features/process/bpmn/lint/bpmnLint.js:154`, `bpmnStagePureHelpers.validateBpmnXmlText`.
- **Mode:** XML lint доступен в XML mode; semantic lint — ProcessStage quality UI поверх modeler XML.
- **Dependencies:** CodeMirror lint, DOMParser, `buildBpmnLogicHints`, interview/nodes projections.
- **Direct host coupling:** semantic profiles и auto-fix ops связаны с interview/quality orchestration.
- **Reuse:** XML well-formedness/root lint и pure lint profiles — **CORE**; interview-aware checks — **ADAPTER/PM**.
- **Not found:** в `package.json` нет `bpmnlint`/`bpmn-js`-lint plugin; нельзя заявлять стандартный bpmnlint ruleset.
- **Parity:** malformed XML, missing definitions, missing start/end, dangling flows, labels/gateway rules; одинаковые issues и safe auto-fix preview.

## 16. Snapshots и persistence — FOUND

- **Entry points:** `src/features/process/bpmn/snapshots/bpmnSnapshots.js`, `src/features/process/bpmn/persistence/createBpmnPersistence.js:486`, `src/features/process/bpmn/stage/cache/bpmnXmlCache.js`.
- **Mode:** modeler mutations; viewer потребляет загруженный XML.
- **Dependencies:** IndexedDB + localStorage fallback, quota eviction, in-memory App cache, draft/backend precedence.
- **Direct host coupling:** session/project keys, REST GET/PUT, global `saveCoordinator`, `casVersionTracker`, session liveness, runtime cache timers.
- **Reuse:** snapshot model/dedup/pruning — **CORE** как optional storage mechanism; storage/backend selection — **ADAPTER**.
- **PM-only:** server-authoritative conflict/CAS policy и existing storage keys/migration.
- **Parity:** save→reload, backend empty fallback, local draft recovery, quota failure, snapshot dedup/pin/label/clear, no stale overwrite.

## 17. Manual/autosave, delta outbox и conflict handling — FOUND

- **Entry points:** `src/features/process/bpmn/coordinator/createBpmnCoordinator.js`, `src/features/process/bpmn/save/opsOutbox/createSaveOutbox.js`, `src/features/session/saveCoordinator.js`, `src/components/processStage/useManualSave.js`, `useSaveConflictResolution.js`.
- **Mode:** modeler.
- **Dependencies:** commandStack capture, drag/directEditing lifecycle, debounce/retry/keepalive, IndexedDB journal, SSE remote apply, REST operations/full XML.
- **Direct host coupling:** это основной ProcessMap host contour: sessions, CAS, 409, 404, `X-PM-Client-Id`, presence, conflict modal, telemetry.
- **Reuse:** generic coordinator/staging/retry concepts — **ADAPTER**, не безусловный CORE.
- **PM-only:** REST contract, delta operation schema, LWW proposed panel, server reconciliation, revision UI.
- **Parity:** manual/autosave, drag-end, direct editing, offline/online, timeout possibly-committed, disjoint 409 silent rebase, overlap 409 modal, page exit; Observer local-only не создаёт такой network traffic.

## 18. Template packs — FOUND

- **Entry points:** `src/features/process/bpmn/stage/template/templatePackAdapter.js:560`, `templateBpmnXmlTransfer.js`, `templateSemanticPayload.js`, `src/features/templates/services/useTemplatesStageBridge.js`.
- **Mode:** modeler.
- **Dependencies:** selection, modeling, native copy tree, moddle, coordinates, host template catalog.
- **Direct host coupling:** shared template store, saveLocal, Camunda companion seed/persist, ProcessMap placement UI.
- **Reuse:** capture/insert/remap/offset layout — **CORE**; catalog, permissions, immediate save — **ADAPTER**.
- **PM-only:** shared template service/provenance/TO BE catalog.
- **Parity:** selection/subprocess capture, insert after/between/at point, ID remap, extensions, undo, save/reopen; unsupported types дают diagnostics, не silent loss.

## 19. Playback — FOUND

- **Entry points:** `src/features/process/bpmn/stage/playbackAdapter.js`, `src/features/process/playback/playbackEngine.js`, `buildExecutionGraph.js`, `src/components/processStage/usePlaybackWiring.js`.
- **Mode:** оба для отображения frames; orchestration находится в ProcessStage.
- **Dependencies:** canvas markers/overlays/camera, execution graph, timeline, gateway decisions, reduced-motion.
- **Direct host coupling:** interview/execution plan/auto-pass data, playback controller, AI semantics.
- **Reuse:** graph/markers/frame rendering — **CORE**; timeline provider и decisions — **ADAPTER**.
- **PM-only:** auto-pass orchestration и execution-plan persistence.
- **Parity:** prepare/start/next/prev/gateway/stop/clear, auto camera, reduced motion, repeated play после re-import/destroy.

## 20. Semantic and positional diff — FOUND

- **Entry points:** `src/features/process/bpmn/diff/semanticDiff.js:262,393`, `xmlLineDiff.js`, `src/components/processStage/useVersionCompare.js`.
- **Mode:** read-only analysis обоих XML; визуальный host UI не является runtime requirement.
- **Dependencies:** pure JS regex/XML extraction; ProcessStage version/snapshot selection.
- **Direct host coupling:** versions/merge modal и server history.
- **Reuse:** `buildSemanticBpmnDiff`, `buildBpmnPositionDiff`, summaries — **CORE**.
- **PM-only:** версии, authors, merge decisions.
- **Parity:** добавления/удаления/изменения tasks, lanes, subprocess, flows/conditions, move/resize/waypoints; fixture vectors одинаковы в обоих hosts.

## 21. Camunda, Zeebe, robotmeta и PM-specific extensions — FOUND

- **Entry points:** `src/features/process/camunda/camundaModdleDescriptor.js`, `zeebeModdleDescriptor.js`, `camundaExtensions.js`, `src/features/process/robotmeta/pmModdleDescriptor.js`, `robotMeta.js`, `src/features/process/tobe/xml/tobeV04ModdleDescriptor.js`.
- **Mode:** оба для parse/display; modeler для mutation.
- **Dependencies:** bpmn-moddle descriptors, XML/state converters, host metadata.
- **Direct host coupling:** `bpmn_meta` projections, session patches, properties UI, execution plans/TO BE.
- **Reuse:** descriptors и non-destructive XML conversion — **CORE** как configurable extension pack; session projection — **ADAPTER**.
- **PM-only:** robot execution semantics, TO BE operation catalog, execution plans.
- **Parity:** namespace divergence/priority, unknown extension preservation, property CRUD, template/copy/paste, export/import без потери полей.

## 22. Keyboard interactions — FOUND

- **Entry points:** `BpmnStage.jsx:6471` (Esc), `:6494` (Ctrl/Cmd+C/V), `BpmnXmlCodeEditor.jsx:129-176`, ProcessStage undo/save/search hotkeys.
- **Mode:** modeler + XML; viewer Esc/selection.
- **Dependencies:** global window keydown, editable-target guards, CodeMirror keymaps.
- **Direct host coupling:** clipboard adapter, ProcessStage save/search state.
- **Reuse:** canvas shortcuts и editable guards — **CORE/ADAPTER**.
- **PM-only:** application-level Ctrl+S ownership и search routing.
- **Parity:** Windows/Linux Ctrl и macOS Meta, inputs/contenteditable не перехватываются, repeat/Alt guards, две mounted canvas не получают один глобальный shortcut дважды.

## 23. File drop и file picker — FOUND

- **Entry points:** `src/components/processStage/useBpmnImport.js:46,187-232`, `src/features/process/bpmn/import/bpmnFileDrop.js`, `ProcessStage.jsx:6240-6247`.
- **Mode:** modeler import.
- **Dependencies:** File/FileReader, drag events, window dragover/drop prevention.
- **Direct host coupling:** выбранная session, persist-first `bpmnSync.importXml`, interview/actors/drawio projection, session CAS patch, UI toast/tab.
- **Reuse:** file validation и DOM decision helpers — **CORE**; import command — **ADAPTER**.
- **PM-only:** interview/drawio projection и backend save.
- **Parity:** picker и реальный drop, non-BPMN reject, no session/readOnly reject, external file не открывается browser'ом, imported XML доступен после reopen.

## 24. CSS, fonts и static assets — FOUND

- **Entry points:** `BpmnStage.jsx:180-186` imports bpmn-js diagram/font CSS и PM overlay CSS; `src/components/process/bpmnXmlEditor/*.css`; `src/styles/app/02/02-02-bpmn-viewer-core.css`, `02-06-bpmn-dark-theme.css`, `src/styles/legacy/legacy_bpmn.css`, `src/styles/tailwind.css`.
- **Mode:** оба.
- **Dependencies:** bpmn-js bundled assets/fonts, global PM CSS variables/Tailwind layers, DOM class contract `.bpmnStage`, `.bpmnStageHost`, `.bpmnCanvas`, `.bjs-*`, `.djs-*`, `.fpc-*`.
- **Direct host coupling:** большая часть визуальных правил находится вне BPMN feature и подключается приложением; возможны global selectors/dark theme.
- **Reuse:** package-owned CSS/assets должны быть явно exported и scoped — **ADAPTER**; upstream bpmn-js assets — **CORE dependency**.
- **PM-only:** application tokens/chrome/TO BE styling.
- **Parity:** computed styles, fonts loaded, no missing asset URLs, light/dark, overlay z-index/pointer-events, production bundle содержит ресурсы.

## 25. E2E hooks и performance instrumentation — FOUND

- **Entry points:** `src/features/process/bpmn/stage/profiling/panProfiler.js`, `patchOverlayPanPerf.js`, `stageRuntimePerformance.js`, `LowFpsCanvasGuard.jsx`, `src/features/telemetry/canvasEventFeed.js`, `src/features/telemetry/canvasEventCapture.js`, `createBpmnRuntime.js:41,599`.
- **Mode:** оба; mutation instrumentation преимущественно modeler.
- **Dependencies:** RAF, PerformanceObserver/longtask, DOM prototypes, fetch/XHR/EventTarget monkey patches, window globals, REST telemetry.
- **Direct host coupling:** `profilePan=1`, `window.__fpcPanProfile`, `__FPC_E2E_MODELER__`, `__FPC_E2E_RUNTIME__`, `__FPC_E2E_DELAY_IMPORT_MS__`, `__PM_DIFF_CALLS__`, `__FPC_E2E_VIEWPORT_RESTORE_ATTEMPTS__`, `__FPC_CANVAS_FEED_*`; telemetry читает auth token из localStorage и отправляет `/api/telemetry/canvas-events`.
- **Reuse:** opt-in metrics и E2E probe contract — **ADAPTER** с явным sink; instrumentation не должна активироваться просто от host URL без разрешения.
- **PM-only:** telemetry endpoint/auth и admin telemetry surface.
- **Parity:** сравнение одинаковых probe names и значений до/после; profiling полностью восстанавливает prototypes; destroy/recreate не оставляет RAF/observers/listeners.

## 26. Geometry apply/unify, search и presence — FOUND, смешанные возможности

- **Entry points:** `src/features/process/bpmn/layout/canvasGeometryApplyInstance.js`, `canvasGeometryUnify.js`, `BpmnStage.jsx:2342-2542` (search), `src/features/process/stage/presence/softLockBus.js`.
- **Mode:** geometry modeler; search оба; presence overlays modeler.
- **Dependencies:** modeler services, pure geometry modules, feature config API, softLock singleton, presence heartbeat.
- **Direct host coupling:** `apiCanvasPolish` LLM в ProcessStage, canvas geometry settings API, AI/interview search data, users/presence.
- **Reuse:** pure geometry/search over registry — **CORE/ADAPTER**.
- **PM-only:** LLM polish orchestration, quality/coverage, multi-user presence.
- **Parity:** geometry golden fixtures, command undo/persist, search highlight/navigation, presence teardown и host isolation.

## 27. Дополнительные viewer factories и TO BE layers — FOUND

- **Entry points:** `src/features/process/bpmn/viewer/createOverlayViewers.js`, `src/features/process/bpmn/stage/tobeOverlayMock/`, `tobeOverlayUnderlay/`, `tobeOverlayProvenance/`.
- **Mode:** viewer pair + modeler/viewer session layers.
- **Dependencies:** dynamic NavigatedViewer, descriptors, DOM containers, feature flags, source session XML/meta.
- **Direct host coupling:** AS IS/TO BE session identity, source fetch, provenance sidecar, global stores.
- **Reuse:** `createSingleOverlayViewer` — **CORE** после descriptor/container injection.
- **PM-only:** вся AS IS/TO BE/provenance orchestration для Observer по умолчанию.
- **Parity:** mounted pair destroy, inert hit testing, opacity без reimport, отсутствие session mutations. Не требуется в первом Observer vertical slice.

## Явные NOT_FOUND / ограничения поиска

- `src/features/notation/bpmn/`: **NOT_FOUND** в исследованном canonical frontend root; Glob по `src/features/notation/bpmn/**/*` вернул 0. Фактический код находится в `src/features/process/bpmn/`.
- Стандартный `bpmnlint` package/integration: **NOT_FOUND** в `package.json` и обнаруженных lint entry points; существуют собственные проверки, перечисленные выше.
- Observer watcher/MCP/tray/desktop lifecycle: **NOT_FOUND** в canvas SOURCE и не должны выводиться из canvas API. TARGET на момент аудита содержит только baseline docs/planning.
- Runtime-backed подтверждение текущей производительности: **NOT_MEASURED** в этом контуре; runtime не запускался.

## Исторические пользовательские/performance факты, влияющие на приёмку

Источник — доступный historical Obsidian mirror, не canonical code:

- `server-backup/srv/obsidian/project-atlas/ProcessMap/Audits/Diagram Baseline No Overlays Canvas Profile.md:12`: после пяти performance-fix контуров canvas всё ещё ощущался медленным даже без property overlays. Формальный `REVIEW_PASS` этого аудита не равен принятой пользователем производительности.
- Там же `:16-19`: selection исторически вызывал DOM/SVG inflation и O(n) `fpcFocusDim`; текущий `BpmnStage` всё ещё содержит focus plan/markers, поэтому pointer/selection performance обязателен.
- `.../Audits/Diagram Property Overlays Performance Audit.md:16-24`: исторически подтверждены DOM inflation от property overlays и лишние versions head-checks. Скриншот/import не обнаружат такой регресс.
- Текущий `contract-suite/manifest.json:676-695` содержит quarantined `todo` контракты для context-pad drag harness и React render loop после TextAnnotation create. Это baseline gaps, которые нельзя скрыть при parity.
