# HOST_ADAPTER_CONTRACT — draft

## Назначение и владельцы

Это документируемый контракт для последующего implementation-контура. Код адаптера в текущем контуре не создаётся.

`@processmap/canvas` владеет BPMN runtime, interactions, XML model, generic overlays и lifecycle. `HostAdapter` владеет документами, permissions, persistence и host data. `ProcessMapAdapter` живёт на стороне ProcessMap; `ObserverAdapter` — на стороне Observer. Ни один не входит в core package.

Исходные seams: `src/features/process/bpmn/runtime/createBpmnRuntime.js`, `stage/wiring/bpmnWiring.js`, `stage/imperative/` и host orchestration `src/components/process/BpmnStage.jsx` в canonical frontend HEAD `8f92f5cb1bc2b424b493c04ab8e5b885f1031727`.

## Базовая модель вызова

Draft-сигнатуры иллюстрируют обязательные поля, а не фиксируют синтаксис реализации:

```ts
type DocumentContext = {
  documentId: string;
  workspaceId?: string;
  projectId?: string;
  clientInstanceId: string;
};

type LoadResult = {
  ok: boolean;
  xml?: string;
  revision?: string | number | null;
  metadata?: Record<string, unknown>;
  error?: { code: string; message: string; status?: number };
};

type SaveInput = {
  documentId: string;
  xml: string;
  reason: string;
  baseRevision?: string | number;
  metadata?: Record<string, unknown>;
  signal?: AbortSignal;
};

type Capabilities = {
  viewer: boolean;
  modeler: boolean;
  canEdit: boolean;
  canSave: boolean;
  canDeleteDocument: boolean;
  xmlEditor: boolean;
  properties: boolean;
  overlays: boolean;
  contextMenu: boolean;
  clipboard: "off" | "local" | "backend";
  snapshots: boolean;
  autosave: boolean;
  deltaOperations: boolean;
  templates: boolean;
  playback: boolean;
  semanticDiff: boolean;
  subprocessNavigation: "off" | "embedded" | "host";
  performanceInstrumentation: boolean;
  moddleExtensions: string[];
};
```

`documentId` является обязательным stable identity. ProcessMap заполняет его текущим `sessionId`; Observer — идентификатором локального документа. `revision` opaque для core; numeric CAS comparison остаётся в ProcessMapAdapter. Observer не получает фиктивную revision `0`.

Все optional operations при отсутствии возвращают/ведут к явному `unsupported`, соответствующий control скрыт или disabled. Нет вызова ProcessMap API, ProcessMap storage или global runtime в качестве fallback.

## Методы документа и lifecycle

### `getDocumentContext(): DocumentContext`

- **Обязательность:** обязателен при mount.
- **Зависимые возможности:** загрузка, cache/snapshot namespace, selection/navigation identity, telemetry, clipboard, save.
- **ProcessMapAdapter:** возвращает `sessionId`, `activeProjectId`, workspace/org context и per-tab client id из существующих props/`getOrCreateClientId`.
- **ObserverAdapter:** возвращает stable local document/workspace ids и отдельный runtime instance id; не создаёт ProcessMap session.
- **Отсутствие:** mount завершается controlled `missing_document_context`; runtime не загружает arbitrary URL/localStorage.
- **Fallback guard:** package не вызывает `getOrCreateClientId` и не читает URL `session` сам.

### `getCapabilities(): Capabilities`

- **Обязательность:** обязателен; вычисляется до создания runtime и при explicit host update.
- **Зависимые возможности:** viewer/modeler, editing, save, XML, overlays, clipboard, templates, playback, instrumentation, extensions.
- **ProcessMapAdapter:** объединяет `useFeatureFlag`, `locked` и server/user permissions на host side; сохраняет текущие defaults после characterization.
- **ObserverAdapter:** первый vertical slice объявляет viewer+modeler по выбранному режиму, local XML, core interactions; server-only flags выключены.
- **Отсутствие:** fail-closed read-only viewer; modeler/save/backend features не включаются молча.
- **Fallback guard:** нет arbitrary `window[flag]`; instrumentation не активируется по `profilePan=1` без `performanceInstrumentation=true`.

### `loadXml({ context, signal, reason }): Promise<LoadResult>`

- **Обязательность:** обязателен для существующего документа; новый пустой документ может явно выбрать `createNewDiagram`.
- **Зависимые возможности:** открытие, reopen, subprocess return, remote refresh, file drop после host read.
- **ProcessMapAdapter:** вызывает `apiGetBpmnXml`; на orchestration side сохраняет draft/runtime-cache/App-cache precedence и `forceRemote`. Возвращает XML, revision и нужные metadata.
- **ObserverAdapter:** возвращает содержимое выбранного локального BPMN XML и optional local journal metadata.
- **Отсутствие:** controlled empty/error state; не читается `fpc_bpmn_xml_*`, `/api` или другой document.
- **Fallback guard:** core не импортирует `bpmnApi`; stale response отбрасывается по document/runtime token.

### `saveXml(input: SaveInput): Promise<SaveResult>`

- **Обязательность:** optional, требуется только если `canSave=true`.
- **Зависимые возможности:** manual/autosave, XML save, properties, templates, drag/direct-edit persistence, subprocess return.
- **ProcessMapAdapter:** использует существующий `createBpmnPersistence`/saveCoordinator path и `apiPutBpmnXml`; передаёт base CAS, source action, viewport/metadata и client id. Возвращает ack revision и structured conflict.
- **ObserverAdapter:** концептуально записывает локальный XML и добавляет локальный journal entry; watcher/MCP здесь не проектируются.
- **Отсутствие:** document остаётся dirty, save disabled/`unsupported`; core не выполняет PUT и не объявляет сохранение успешным.
- **Fallback guard:** `canSave=true` без метода — mount configuration error; нет localStorage/backend fallback без явной capability.

### `createNewDiagram({ context, template? }): Promise<LoadResult> | LoadResult`

- **Обязательность:** optional host factory; core всегда имеет local `runtime.createDiagram()` для пустого BPMN document.
- **Зависимые возможности:** новая диаграмма, seed/reset с явным host template.
- **ProcessMapAdapter:** при отсутствии template использует существующий modeler create; отдельный ProcessMap `seedFromActors` подключается только как explicit host template.
- **ObserverAdapter:** создаёт пустой локальный BPMN document или возвращает выбранный локальный template.
- **Отсутствие:** используется только core empty diagram; нет ProcessMap actor/pool seed.
- **Fallback guard:** host factory не вызывается повторно при каждом render; создание и persist — разные операции.

### `removeDocument({ context, revision? }): Promise<Result>`

- **Обязательность:** optional; отличается от `resetCanvas`.
- **Зависимые возможности:** удаление BPMN document на host. `resetCanvas` остаётся local model operation и не требует этого метода.
- **ProcessMapAdapter:** вызывает `apiDeleteBpmnXml` только после существующего explicit user action.
- **ObserverAdapter:** удаляет/очищает локальный document только по explicit Observer action; первый slice может не поддерживать.
- **Отсутствие:** delete control disabled/`unsupported`; `clear/reset` не маскируется под удаление.
- **Fallback guard:** core не вызывает `apiDeleteBpmnXml`, не удаляет localStorage key и не очищает snapshots неявно.

### `dispose({ context, runtimeId }): Promise<void> | void`

- **Обязательность:** обязателен для HostAdapter cleanup; core runtime имеет собственный обязательный `destroy()`.
- **Зависимые возможности:** все subscriptions/timers/network/observer resources.
- **ProcessMapAdapter:** отписывает session/SSE/presence/outbox/telemetry и освобождает runtime registries по существующему teardown.
- **ObserverAdapter:** освобождает локальные subscriptions и journal flush; watcher/tray lifecycle сюда не переносится.
- **Отсутствие:** отсутствие считается configuration error при mount; core всё равно вызывает собственный best-effort destroy.
- **Fallback guard:** dispose идемпотентен, scoped по `runtimeId`, не сбрасывает singleton другого host.

## Snapshots

### `loadLatestSnapshot({ context }): Promise<SnapshotResult>`

- **Обязательность:** optional при `snapshots=true`.
- **Зависимые возможности:** recovery/fallback, reopen, snapshot restore.
- **ProcessMapAdapter:** делегирует `getLatestBpmnSnapshot`, сохраняя project/session aliases и server-priority policy на host side.
- **ObserverAdapter:** читает последний snapshot из Observer-owned local journal/storage, если возможность отдельно включена.
- **Отсутствие:** snapshot recovery отключён; основной `loadXml` остаётся единственным источником, нет чтения ProcessMap snapshots.
- **Fallback guard:** snapshot применяется только по явной policy; nonempty remote/local current XML не затирается молча.

### `saveSnapshot({ context, xml, revision?, reason, label?, pinned?, limit? }): Promise<Result>`

- **Обязательность:** optional при `snapshots=true`.
- **Зависимые возможности:** autosave/manual checkpoint и post-save local recovery.
- **ProcessMapAdapter:** делегирует `saveBpmnSnapshot`/overwrite policy, включая dedup/quota/pruning.
- **ObserverAdapter:** концептуальная локальная snapshot/journal запись; формат принадлежит Observer.
- **Отсутствие:** snapshot control disabled; основной save result не фальсифицируется из-за недоступного best-effort snapshot.
- **Fallback guard:** storage namespace приходит из context; core не использует `fpc_bpmn_snapshots` по умолчанию.

Для полного snapshots UI последующий contour должен добавить list/get/updateMeta/clear как отдельный optional snapshot surface; minimal vertical slice этого не требует.

## Clipboard

### `copyElement({ context, elementId, semanticSnapshot? }): Promise<Result>`

- **Обязательность:** optional при `clipboard="backend"`; local clipboard реализуется core instance store.
- **ProcessMapAdapter:** `backendBpmnClipboardController.copyElement`; companion snapshot создаётся тем же current modeler path.
- **ObserverAdapter:** не вызывается при `local`; local snapshot остаётся в Observer runtime namespace.
- **Отсутствие:** backend copy disabled; если выбран `local`, работает только явный local path.
- **Fallback guard:** отсутствует текущий «backend error → unexpected local/global» fallback; выбор mode виден в result/trace.

### `readClipboard({ context? })`, `pasteElement({ context, placement? })`, `clearClipboard({ context? })`

- **Обязательность:** optional как единый backend surface; каждая operation проверяется отдельно.
- **Зависимые возможности:** context menu и Ctrl/Cmd+V, cross-document paste.
- **ProcessMapAdapter:** использует GET/POST paste/DELETE из `backendBpmnClipboardApi`; после paste вызывает host refresh с `forceRemote`, затем восстанавливает selection/overlays.
- **ObserverAdapter:** `local` использует instance-scoped snapshot и modeler paste, без REST; `off` возвращает `unsupported`.
- **Отсутствие:** paste/copy controls disabled при пустом поддерживаемом source; нет чтения `window.__FPC_BPMN_ELEMENT_CLIPBOARD__` другого host.
- **Fallback guard:** ProcessMap 404/empty local fallback сохраняется только внутри ProcessMapAdapter после characterization; core о нём не знает.

## Selection, navigation и host actions

### `onSelectionChange({ context, selection, source })`

- **Обязательность:** optional callback; core всегда обновляет собственный selection state.
- **Зависимые возможности:** properties/sidebar, search, presence, AI panels.
- **ProcessMapAdapter:** передаёт существующий `onElementSelectionChange`; notes/AI enrichment добавляется host provider, не core.
- **ObserverAdapter:** обновляет minimal local selection display и пишет optional local journal event.
- **Отсутствие:** canvas selection полностью работает без sidebar.
- **Fallback guard:** отсутствие callback не вызывает ProcessMap store/global presence bus.

### `onNavigate({ context, targetElementId, kind, viewport, signal })`

- **Обязательность:** optional при `subprocessNavigation="host"`; `embedded` может использовать core plane navigation.
- **Зависимые возможности:** CallActivity/SubProcess drilldown, breadcrumbs/return.
- **ProcessMapAdapter:** вызывает текущий `onNavigateToSubprocess`; host владеет child session, flush и cache.
- **ObserverAdapter:** разрешает только local embedded plane или явно зарегистрированный local document link.
- **Отсутствие:** drilldown control disabled/без host mutation; runtime остаётся на текущей диаграмме.
- **Fallback guard:** core не меняет URL, не создаёт child session и не вызывает ProcessMap API.

### `runHostAction({ context, actionId, payload })`

- **Обязательность:** optional; только для действий, которые нельзя выразить core modeling operation.
- **Зависимые возможности:** product-specific insert-between, AI/interview actions, TO BE operations.
- **ProcessMapAdapter:** подключает существующие ProcessStage callbacks/propertyCrudBoundary после их instance scoping.
- **ObserverAdapter:** не регистрирует ProcessMap actions.
- **Отсутствие:** соответствующий context action отсутствует в action matrix; core create/edit/delete продолжают работать напрямую.
- **Fallback guard:** unknown action возвращает `unsupported_action`, нет default ProcessMap executor.

## Overlay data и properties

### `getOverlayData({ context, elementIds, kinds, signal })`

- **Обязательность:** optional; требуется только для host-backed content.
- **Зависимые возможности:** V2 cards, notes/AI/robot/camunda previews, presence/playback decorations.
- **ProcessMapAdapter:** возвращает проекции из draft/session metadata и соответствующих providers; текущие flag gates сохраняются.
- **ObserverAdapter:** возвращает данные, извлечённые из локального XML/local journal, либо пустые collections.
- **Отсутствие:** generic overlays и XML-derived descriptors работают; host-only cards скрыты без stale content.
- **Fallback guard:** нет чтения глобального ProcessMap draft/store; ответы scoped по document и отбрасываются после dispose/stale token.

### `getPropertiesModel({ context, elementId })` / `applyPropertiesChange({ context, elementId, change })`

- **Обязательность:** optional pair для editable host properties; pure read model может быть local.
- **Зависимые возможности:** sidebar, properties modal, Camunda/Zeebe/robotmeta CRUD.
- **ProcessMapAdapter:** читает live XML/modeler, применяет через существующий property boundary и сохраняет через `saveXml`; instance scope обязателен.
- **ObserverAdapter:** изменяет local XML/model и journal entry, если editing включён.
- **Отсутствие:** properties read-only или hidden; unknown extension всё равно сохраняется при XML round-trip.
- **Fallback guard:** нет singleton `propertyCrudBoundary` без явной регистрации текущего runtime; save errors не скрываются.

## Diagnostics и errors

### `emitEvent({ context, name, payload, level? })`

- **Обязательность:** optional, synchronous и non-throwing.
- **Зависимые возможности:** trace feed, E2E probes, performance measurements, save status.
- **ProcessMapAdapter:** sanitizes и передаёт в `createCanvasEventFeed` только при включённой capability; REST transport остаётся в host.
- **ObserverAdapter:** концептуально добавляет sanitized event в локальный журнал; никакого ProcessMap endpoint.
- **Отсутствие:** feature behavior не меняется; probe API возвращает empty/disabled.
- **Fallback guard:** core не читает auth token и не вызывает fetch для telemetry; XML, labels, property values, coordinates и credentials следуют redaction policy.

### `reportError({ context, error, operation, recoverable })`

- **Обязательность:** optional reporting callback; core всегда возвращает/отображает structured error локально.
- **Зависимые возможности:** import/save/conflict/runtime recovery.
- **ProcessMapAdapter:** связывает session diagnostics, save conflict UI и telemetry без подмены результата.
- **ObserverAdapter:** локальный error event/journal и inline error.
- **Отсутствие:** controlled local error; нет silent success и нет remote reporting.
- **Fallback guard:** callback exceptions не ломают command/save path; stack/raw XML не отправляются без sanitization.

### Performance opt-in

`startProfiler({ context, kind })` / `stopProfiler(...)` могут быть отдельным optional instrumentation surface. Они обязаны восстанавливать все DOM/fetch/XHR/EventTarget patches. Их отсутствие отключает profiling, но не canvas. E2E read-only probe names версионируются независимо от host.

## ProcessMapAdapter composition

ProcessMapAdapter отвечает за существующие контракты:

1. `BpmnStage` props и session/draft/cache orchestration.
2. `createBpmnPersistence`, `saveCoordinator`, CAS, conflict resolution и outbox.
3. Existing sidebar, properties, templates, playback и subprocess callbacks.
4. Existing telemetry и E2E probes под explicit flags.
5. TO BE/AI/interview/presence providers как optional modules.

Старый 59-методный imperative facade остаётся compatibility boundary до завершения migration; Observer не обязан реализовывать все его методы.

## ObserverAdapter composition

Только концептуальный minimal local host:

1. Выбранный локальный BPMN XML → `loadXml`.
2. Stable local `documentId` и explicit capabilities.
3. Local XML save/snapshot и sanitized local journal, если включены пользователем.
4. Local selection/navigation callbacks.
5. Никаких ProcessMap API, session CAS, backend clipboard, AI/interview/TO BE или remote telemetry.

Watcher, MCP, tray, desktop lifecycle и schema generation не реализуются и не описываются здесь как adapter methods.

## Обязательные contract guards для реализации

- Static import guard: core не содержит `lib/api`, ProcessMap session/auth/store imports.
- Import purity: import package не создаёт network/timers/DOM/prototype patches.
- Missing-method matrix: каждый optional method имеет проверенный `unsupported`/disabled path.
- Observer network guard: перехваченные fetch/XHR показывают ноль ProcessMap calls во время vertical slice.
- Isolation: два документа и два host instances не делят selection/clipboard/CAS/flags/overlays/telemetry.
- Lifecycle: dispose снимает listeners, RAF, observers, timers, pending writes и global registrations только текущего instance.
- Capability mismatch: `canSave`, `canEdit`, backend clipboard и `snapshots` не могут быть включены без соответствующих ports.
- Performance: identical pointer suite и baseline comparison обязательны до переключения ProcessMap на новый adapter.
