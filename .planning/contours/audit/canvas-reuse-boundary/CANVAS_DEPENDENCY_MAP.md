# CANVAS_DEPENDENCY_MAP

## Source и метод

Root всех source links ниже: `/Users/mac/agents_place/kimi_PM/.canonical/corp/processmap-frontend`, HEAD `8f92f5cb1bc2b424b493c04ab8e5b885f1031727`. Аудит выполнен по импортам и реализации, включая смежные `src/lib`, `src/features/process`, `src/features/session`, `src/features/telemetry`, `src/components/sidebar`, styles и `contract-suite`.

`CANVAS_CORE` здесь означает целевую границу после выделения, а не утверждение, что текущий файл уже имеет чистый публичный API. Смешанные файлы требуют seams, а не копирования целиком.

## 1. CANVAS_CORE

### Runtime и BPMN model

- `src/features/process/bpmn/runtime/createBpmnRuntime.js` — dynamic viewer/modeler, init/load/create/getXml/destroy, status/change subscriptions, viewport basics. Сейчас связан с diagnostics и E2E globals; в пакет переносится через trace/test ports.
- `src/features/process/bpmn/runtime/modules/{moveRetargetRules,forceTaskResizeRules,participantBodyDragHit,annotationContextPadProvider}.js` — bpmn-js custom mechanics.
- `src/features/process/bpmn/runtime/{zoomScrollLifecycle,positionalSnapshot,commandContextCapture,eventBusErrorGuard,importDiHeal,resolveCanvasCreateParent}.js` — interaction/serialization support.
- `src/features/process/bpmn/dialect/messageFlowDialect.js`, `di/diFiniteness.js`, `bpmnIdentity.js`, `lib/bpmnXmlHash.js` — pure BPMN/XML helpers.
- `src/features/process/bpmn/layout/` — geometry and annotation DI logic; API/LLM orchestration остаётся снаружи.
- Moddle descriptors: `src/features/process/{camunda/camundaModdleDescriptor,camunda/zeebeModdleDescriptor,robotmeta/pmModdleDescriptor,tobe/xml/tobeV04ModdleDescriptor}.js`. Включаются как versioned extension pack, а не скрытая host metadata policy.

### Interaction и read models

- `src/features/process/bpmn/stage/orchestration/wireBpmnStageRuntimeEvents.js` — generic selection/viewport/drag/contextmenu events; product callbacks вынимаются.
- `src/features/process/bpmn/stage/orchestration/{bpmnRenderRuntimeLifecycle,bindSubprocessNavigationEvents,viewboxOverlayRebuildGate}.js`.
- `src/features/process/bpmn/stage/viewport/{useViewportResizeController,viewportRecovery}.js`; `cullBpmnViewport.js` существует, но в текущем `BpmnStage` отключён и не должен silently включиться.
- `src/features/process/bpmn/stage/decor/`, `stage/overlay/` — generic marker/overlay/V2 lifecycle; content providers остаются за host.
- `src/features/process/bpmn/context-menu/` — target resolution/action executors; application menu presentation и product actions отделяются.
- `src/features/process/bpmn/copy-paste/bpmnElementClipboard.js` — native/semantic mechanics; storage становится instance/adapter-scoped.
- `src/features/process/bpmn/stage/template/` — capture/transfer/insert mechanics без template service.
- `src/features/process/bpmn/diff/`, `lint/`, `import/bpmnFileDrop.js`, `documentation/` — pure/read-only helpers.
- `src/features/process/playback/{buildExecutionGraph,playbackEngine}.js` и `bpmn/stage/playbackAdapter.js` — reusable graph/frame mechanics; scenario data поставляет host.
- `src/components/process/bpmnXmlEditor/` — reusable React/CodeMirror editor после readOnly/save port.

### Composition candidates

- `src/features/process/bpmn/store/createBpmnStore.js` — instance store.
- `src/features/process/bpmn/coordinator/` — generic mutation staging/coordination, но persistence и ProcessMap ops подключаются через ports.
- `src/features/process/bpmn/stage/imperative/` — существующий compatibility facade. Его 59-методная поверхность слишком широка для нового minimal public contract; сначала сохранить внутри ProcessMap adapter, затем публиковать узкий typed facade.
- `src/components/process/BpmnStage.jsx` содержит reusable composition, но не является CORE-файлом: 6729 lines и прямые host imports требуют последовательного разделения.

## 2. HOST_DEPENDENT

### Composition/orchestration

- `src/components/process/BpmnStage.jsx` — session identity, draft, load/save, backend cache, snapshots, outbox, telemetry, properties, subprocess, TO BE, feature flags.
- `src/features/process/bpmn/stage/wiring/bpmnWiring.js` — уже имеет dependency-injection seams для runtime/store/coordinator/persistence и API, но defaults по-прежнему ведут к ProcessMap implementations.
- `src/features/process/stage/ui/ProcessDiagramOverlayLayers.jsx` — объединяет BpmnStage, context menu, template ghost, Draw.io и Hybrid layers. Observer не должен наследовать эту композицию.
- `src/components/ProcessStage.jsx` и `src/components/processStage/**` — внешний host orchestration: tabs, sessions, revisions, AI, interview, playback controls, import projections, conflicts, navigation.

### Persistence/save

- `src/features/process/bpmn/persistence/createBpmnPersistence.js` — REST/local draft/runtime cache/snapshot precedence, CAS, global saveCoordinator.
- `src/features/process/bpmn/snapshots/bpmnSnapshots.js` — browser IndexedDB/localStorage snapshots keyed by project/session.
- `src/features/process/bpmn/save/opsOutbox/**` — delta operations, durable journal, retries, reconciliation, remote apply.
- `src/features/session/{saveCoordinator,saveDiagnosticsTrail,sessionLiveness,gatewayLane}.js`, `src/lib/{casVersionTracker,crossTabVersionSync,clientId,localStorageQuota}.js`.
- `src/features/process/propertyCrudBoundary.js` — optimistic property mutation и durable save.

### Host data и UI services

- Feature flags через `src/features/config/featureFlagsContext.jsx`; canvas geometry settings через `apiGetCanvasGeometry`.
- `src/features/telemetry/{canvasEventFeed,canvasEventCapture}.js` — event capture и REST transport.
- `src/components/sidebar/**` только в BPMN properties/canvas integration части: selection draft, quick pins, dictionary, global save.
- Templates catalog/shared persistence через `src/features/templates/**`; reusable pack mechanics остаются CORE.
- Subprocess navigation требует host resolver, если диаграмма является ProcessMap child session; local Observer может вместо этого разрешать embedded plane/document link.
- Overlay content требует providers для Camunda/robotmeta/notes/AI/interview/playback; пустой provider должен быть валиден.

## 3. PROCESSMAP_ONLY

Эти части не включаются в автономный Observer по умолчанию:

- `src/components/AppShell.jsx`, `src/components/ProcessStage.jsx`, `src/features/process/stage/ui/ProcessStageShell*` и application chrome/routing.
- Session/project/workspace/org/auth models, permissions UI, presence heartbeat и multi-user proposed/LWW panels.
- Interview, PROCESSMAN/AI executor, auto-pass, quality/coverage/DoD, notes/discussions и их persistence.
- AS IS/TO BE product model, underlay/provenance, Draw.io/Hybrid companion layers и TO BE catalog.
- BPMN versions/revisions/merge UI, backend export ZIP с sidecars, revision author semantics.
- Server operation schema, REST save/CAS/reconciliation и backend clipboard implementation. В общем пакете остаются только абстрактные optional ports и client mechanics, если они включены хостом.
- `src/features/telemetry/canvasEventFeed.js` default REST transport и admin telemetry UI. Observer event sink — локальный журнал, без ProcessMap endpoint.
- Vite/nginx delivery, build metadata, deploy fingerprints и corp CI configuration.

## 4. OBSERVER_ONLY

Это отдельный TARGET contour после successful vertical slice:

- Directory watcher и file-event debounce/ordering.
- Local XML file selection/open/save policy и Observer-owned local journal.
- MCP tools/resources/transport, tray, desktop windows и application lifecycle.
- Observer schema generation и derived artifacts.
- Observer preferences/storage paths и local permissions.

Ничто из этого не должно находиться внутри `@processmap/canvas`; canvas получает уже прочитанный XML и эмитит document/selection/runtime events через adapter. В исследованном SOURCE таких Observer modules не найдено; это граница проектирования, а не инвентаризация существующего кода.

## 5. Точки host coupling

### HTTP/API

| Точка | Использование | Требуемая граница |
|---|---|---|
| `src/lib/api.js:1809` `apiGetBpmnXml` | GET session BPMN, in-flight dedupe, raw/cacheBust/includeOverlay | `HostAdapter.loadXml` |
| `src/lib/api.js:1968` `apiPutBpmnXml` | PUT XML, rev, base_diagram_state_version, source_action, bpmn_meta, client id | optional `saveXml`; revision metadata only for CAS hosts |
| `src/lib/api.js:2111` `apiDeleteBpmnXml` | DELETE BPMN | optional `removeDocument`, отдельно от local `resetCanvas` |
| `apiGetSessionMeta`, `apiPatchSession` | version/meta/viewport/extensions/session projection | document metadata/revision ports |
| `src/lib/api.js:2053` `apiPostSessionOperations` | delta ops, keepalive, own-client semantics | optional operations port; не часть minimal Observer |
| `src/features/process/bpmn/clipboard/backendBpmnClipboardApi.js` | POST copy/paste, GET/DELETE clipboard | optional clipboard port |
| `apiGetFeatureFlags` / `apiGetCanvasGeometry` | feature/configuration delivery | `capabilities`/settings, без default ProcessMap request |
| `apiGetBpmnVersions`, restore/meta/export ZIP | history/revision/export sidecars | ProcessMap host, не core |
| `/api/telemetry/canvas-events` | telemetry batch с auth из storage | optional `eventSink`, Observer local journal |
| AS IS underlay/provenance GET XML/meta | второй source session | optional named overlay provider; не generic load fallback |

Все HTTP implementations должны жить в host adapter. Общий пакет не импортирует `src/lib/api*` и не выполняет URL fallback.

### Session identity, revision/CAS, permissions

- `sessionId`, `activeProjectId`, `draft`, `reloadKey`, `bpmnXmlCacheRef` — обязательные props текущего `BpmnStage`.
- `getBaseDiagramStateVersion`, `rememberDiagramStateVersion`, `casVersionTracker` — монотонная CAS state и cross-tab sync.
- `getOrCreateClientId` хранит per-tab id в `sessionStorage` под `pm-client-id`; используется `X-PM-Client-Id` и own-event filtering.
- `locked` принадлежит `ProcessStage`; reusable package должен получать нормализованные `mode`, `canEdit`, `canSave`, `canDelete`, `canUseBackendClipboard`.
- Observer identity — stable local `documentId`; revision/CAS может отсутствовать. Пустая revision не должна случайно превращаться в ProcessMap base `0`.

### Feature flags и capabilities

Найдены `useBpmnExtensionOverlays`, `tobe_overlay_mock`, `tobe_overlay_underlay`, `tobe_sidebar_catalog`; ProcessStage также читает `bpmn_fps_meter_enabled`, `canvas_profiler_enabled`. `useFeatureFlag` при loading/missing key читает arbitrary `window[key]` (`featureFlagsContext.jsx:32-51`). Общий пакет должен получить explicit immutable capability set; ProcessMap adapter вычисляет flags, Observer объявляет только поддерживаемые возможности.

### Browser storage

- `fpc_bpmn_xml_<sid>` — authoritative local-session XML.
- `fpc_bpmn_runtime_cache:<sid>` — last-known-good XML, timers и quota eviction.
- `fpc_bpmn_snapshots:` + IndexedDB `fpc_bpmn_snapshots_db/session_snapshots` — snapshots.
- `fpc_debug_bpmn`, `fpc_debug_packs`, `fpc_debug_snapshots`, `DEBUG_PLAYBACK` — debug switches.
- `processmap_quick_pins` — user property pins в sidebar.
- Overlay pan/V2/ghost opacity preferences в `stage/utils/*Storage.js` и TO BE stores.
- `pm-client-id` в sessionStorage; auth token key читается telemetry/API infrastructure. Значения credentials в аудит не копировались.
- Outbox/journal/sync state используют IndexedDB в `save/opsOutbox/persistence/`.

Общий пакет должен получать storage namespace и lifecycle; Observer не должен читать ProcessMap keys как fallback.

### window/global hooks

- Runtime/E2E: `__FPC_E2E_MODELER__`, `__FPC_E2E_RUNTIME__`, `__FPC_E2E__`, `__FPC_E2E_DELAY_IMPORT_MS__`, `__FPC_E2E_VIEWPORT_RESTORE_ATTEMPTS__`, `__FPC_CHANGE_ELEMENT_LOG__`.
- Performance: `__PM_DIFF_CALLS__`, `__fpcPanProfile`, `__fpcPanProfileSummary`, `__fpcOverlayPanPatchActive`, `__FPC_BPMNWIRING_FANOUT_PERF__`.
- Save/debug: `__FPC_LAST_PERSIST_OK__`, `__FPC_DEBUG_BPMN__`, `__FPC_CANVAS_FEED__`, `__FPC_CANVAS_FEED_OFF__`.
- Clipboard: `__FPC_BPMN_ELEMENT_CLIPBOARD__` плюс module-global snapshot.
- Global custom events: `DIAGRAM_FLASH_EVENT`, `pm:bpmn-save-template-stripped`; drag/state buses и session events.
- `window.history.pushState`, `PopStateEvent`, URL `project`/`session` принадлежат App/host routing; canvas получает navigation callback.
- `profilePan=1` читается при import `BpmnStage`; reusable package должен требовать explicit opt-in, а не запускать profiler из чужого URL.

### Routing и subprocess

- `onNavigateToSubprocess`, breadcrumbs и return callbacks находятся в App/ProcessStage.
- `bindSubprocessNavigationEvents` сам по себе generic; переход id→child session является host operation.
- Current soft return использует App-level `bpmnXmlCacheRef` и pending viewport snapshot. Observer vertical slice не требует ProcessMap URL/session routing.

### Camunda, Zeebe, robotmeta, PM extensions

- Descriptors регистрируются как `pm`, `camunda`, `zeebe`, `pmv4` в обоих constructors.
- `camundaExtensions.js`/`robotMeta.js` смешивают pure XML preservation с `draft.bpmn_meta` precedence и session sync.
- `propertyCrudBoundary` автоматически сохраняет через ProcessMap. Для Observer нужен local document mutation + optional local journal; отсутствие save port оставляет документ dirty локально и показывает это, без HTTP.
- PM-specific semantic content не должен определять core schema validity; unknown extensions должны survive round-trip.

### Backend clipboard

- Copy сначала вызывает backend, затем пишет local snapshot; ошибка backend copy прерывает действие.
- Paste предпочитает backend; только 404/empty при существующем local snapshot разрешает local fallback (`executeBpmnContextMenuAction.js:901-939`).
- Это критический hidden fallback: в общем пакете выбор `local`/`backend` должен задаваться capability и adapter, отсутствие backend не вызывает ProcessMap API и не использует чужой global snapshot.

### AI/interview/playback

- `ProcessStage` владеет interview projection, PROCESSMAN, auto-pass, execution plans, quality/coverage и playback timeline.
- Canvas core предоставляет selection, markers, graph building и frame rendering; semantic decisions остаются host features.
- Observer initial slice получает нет таких providers; последующие read-only decorations допускаются через data provider.

### Environment variables и build

Из `package.json`, `vite.config.js`, README:

- Runtime API base: `VITE_API_BASE`, runtime override `window.__ENV__` в host.
- Dev/proxy: `VITE_API_PROXY_TARGET`, `VITE_PORT`, `VITE_HMR_PORT`, `VITE_PREVIEW_PORT`, `VITE_ALLOWED_HOSTS`.
- Host build/deploy metadata: `VITE_BUILD_ID/TIME/BRANCH/ENV`, `VITE_DEPLOY_*`.
- Прочие `VITE_*` feature flags принадлежат приложению. Общий пакет не должен читать ProcessMap env напрямую.
- Node `20.x`, Vite 5, React 18, ESM. Это peer/build constraints для последующего package contour, а не разрешение устанавливать зависимости сейчас.

### npm dependencies

Минимально подтверждённые canvas dependencies:

- `bpmn-js@^18.12.0`, `diagram-js@^15.9.1`, `bpmn-moddle@^10.0.0`.
- `react`/`react-dom@^18.3.1` для текущих stage/editor/menu components.
- CodeMirror 6: `view`, `state`, `commands`, `lang-xml`, `language`, `search`, `autocomplete`, `lint`.
- Dev/test: Vite 5, Vitest 2, Playwright 1.58, Testing Library, jsdom/happy-dom.

`jazz-tools`, `@tanstack/react-query`, `marked`, `swagger-ui-react`, application Tailwind и Draw.io/Hybrid dependencies не доказаны как необходимые minimal canvas core и не включаются по умолчанию.

### CSS/assets и DOM containers

- Upstream CSS/fonts: `bpmn-js/dist/assets/diagram-js.css`, `bpmn-js.css`, `bpmn-font/css/{bpmn,bpmn-embedded}.css`.
- PM styles распределены между `BpmnStage.jsx` imports, `src/styles/app/**`, `src/styles/legacy/legacy_bpmn.css`, `src/styles/tailwind.css` и feature-local CSS. Package extraction должен явно перечислить owned styles и asset URLs.
- Required containers: viewer/editor `.bpmnCanvas` с ненулевым layout; parent `.bpmnStage`, host `.bpmnStageHost`; runtime ожидает `.bjs-container`/`.djs-container` и SVG internals.
- `resolveContextMenuModalPortalRoot.js` создаёт `#fpc-context-menu-modal-root` в `document.body`.
- `ProcessStage` дополнительно поставляет `processmanSlotEl` для React portal и host rect для templates; это host UI, не core requirement.
- Global document listeners используются для direct editing, V2 clicks/tooltips, file drop и keyboard. Package API должен поддерживать несколько isolated instances и полный cleanup.

## 6. Singleton, import side effects и monkey patches

| Место | Эффект | Риск для двух приложений/нескольких instances |
|---|---|---|
| `BpmnStage.jsx:227-229` | `patchOverlaysPrototype()` и `maybeStartPanProfilerFromUrl()` при import | глобальный patch и profiler по URL ещё до mount |
| `stage/patches/patchOverlayPanPerf.js` | module-global `patchedGlobal`, `showOverlaysDuringPan`; меняет `Overlays.prototype` | preference одного host влияет на другой; нет общего unpatch |
| `stage/profiling/panProfiler.js` | singleton profiler в `window`; patches DOM/fetch/XHR/EventTarget | межhost contamination, обязателен explicit start/stop и restore proof |
| `createBpmnRuntime.js:339-358` | wraps instance `commandStack.execute` | private API dependency; restore строго при unbind/destroy |
| `wireBpmnStageRuntimeEvents.js:96-149` | временно wraps `eventBus.on` для listener recording | nested patch/order риск; cleanup test обязателен |
| `createBpmnPersistence.js:277` | регистрирует `rawXml` pipeline при import | side effect в global saveCoordinator ещё до выбора host adapter |
| `features/session/saveCoordinator.js` | global pipeline/queue/conflict registry | два host могут разделить sessions и pipelines |
| `lib/casVersionTracker.js` | module-global Map/listeners/diagnostic recorder | version leakage без namespace |
| `stage/diagramDragState.js` | global Set subscribers и dragging ref | один canvas влияет на autosave другого |
| `stage/presence/softLockBus.js` | global targets/getter | wrong user/session badge в другом instance |
| `save/opsOutbox/opsRemoteApply.js` | global runtime/proposed listeners | remote event может попасть в неправильный host |
| `save/opsOutbox/persistence/reconciliation.js` | global runtime/default journal/sync state | shared mutable host state |
| `features/process/propertyCrudBoundary.js:411` | singleton runtime/cache/timers/subscribers | properties одного document могут сохраниться в другой |
| `copy-paste/bpmnElementClipboard.js:284-325` | module singleton + window mirror | copy/paste leakage между hosts |
| `snapshots/bpmnSnapshots.js:29` | module-global `dbPromise` | shared origin DB, lifecycle не закрывается |
| `createBpmnPersistence.js:349` | module-global runtime cache timers | delayed write после dispose/session change |
| `stage/overlay/overlayLifecycleManager.js` | global click handler/listener flags и tooltip listener | handler replacement и listener lifetime не instance-scoped |
| `features/config/featureFlagsContext.jsx` | API config side effects при provider mount; arbitrary window flag read | hidden network/global fallback при missing flag |

**Архитектурное следствие:** сначала characterization и instance/namespace seams для этих точек, затем Observer. Наличие `createBpmnRuntime` не доказывает безопасность одновременного использования двух приложений.

## 7. Проверочная карта границы

После каждого перемещения статические guards должны доказывать:

1. В package source нет импортов `lib/api`, `features/session`, `features/auth`, ProcessMap `components/ProcessStage`/`AppShell`.
2. Нет неявных URL/storage reads/writes без переданного host port.
3. Import package не меняет DOM/prototypes/window и не запускает network/timers.
4. Два runtime в одном browser и ProcessMap+Observer builds не делят selection, clipboard, CAS, overlays, flags или telemetry.
5. Observer production build может открыть локальный XML с пустым optional host surface и нулём ProcessMap HTTP requests.
6. ProcessMap продолжает проходить `canvas-*` contract manifest и real pointer parity, включая известные quarantined baseline gaps, явно перенесённые в отчёт.
