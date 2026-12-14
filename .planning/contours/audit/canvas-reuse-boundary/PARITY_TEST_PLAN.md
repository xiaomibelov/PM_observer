# PARITY_TEST_PLAN

## Статус

Это план, а не результат выполнения. В audit runtime не запускался; build/tests не выполнялись; performance values не измерялись. Первый execution contour C1 должен снять baseline до перемещения кода.

Source evidence: canonical frontend HEAD `8f92f5cb1bc2b424b493c04ab8e5b885f1031727`; существующие characterization tests, E2E и `contract-suite/manifest.json`.

## Принципы приёмки

1. ProcessMap и Observer выполняют одинаковый named scenario на идентичном BPMN fixture и с совместимой capability configuration.
2. Import XML или screenshot — только начальная проверка. Обязательны mutation, readback, events, persistence и lifecycle assertions.
3. Pointer drag выполняется через реальный browser mouse input; programmatic `modeling.moveShape` является отдельным unit/characterization test и не заменяет gesture.
4. Поддержка ProcessMap-only features не подменяется фиктивной Observer реализацией. Для невключённой capability ожидается явный `disabled/unsupported`, а не скрытый backend fallback.
5. Формальный unit/`REVIEW_PASS` не отменяет пользовательский опыт. Jank/frame drops и интерактивный проход обязательны.
6. Результат содержит source/package versions, commits, browser/OS, viewport, fixture hash, capability flags и raw evidence.

## Общая fixtures matrix

- `small.bpmn`: collaboration, two lanes, start/task/gateway/end, labels, sequence flows.
- `subprocess.bpmn`: expanded и collapsed SubProcess/CallActivity, nested elements.
- `extensions.bpmn`: Camunda, Zeebe, `pm:robotmeta`, unknown extension fragments, documentation.
- `annotations.bpmn`: TextAnnotation/Association внутри и вне pool.
- `heavy-250.bpmn`: существующий generator из `e2e/helpers/heavyEditingFixture.mjs`, ≥250 registry elements.
- `overlays-heavy.bpmn`: достаточное число property/V2 overlays для воспроизведения DOM/pan нагрузки.
- `invalid-xml.txt`: malformed XML; `non-bpmn.xml`: валидный XML без BPMN definitions.
- `real-regression.bpmn`: разрешённая не-секретная fixture из существующих layout tests, без пользовательских данных.

Для каждого test run фиксируются XML SHA-256, element count, overlay count и viewport. Fixture не должен меняться между before/after.

## Harness

### ProcessMap

- Запуск через declared project E2E flow (`npm run test:e2e` или конкретный spec) на изолированном local environment.
- Использовать существующие `window.__FPC_E2E_*` probes, network capture, console/pageerror и named canvas contracts.
- ProcessMapAdapter включается после characterization; before/after выполняются на одном environment.

### Observer

- Minimal local shell, один local XML document, ObserverAdapter.
- Network requests перехватываются и классифицируются; ProcessMap endpoints запрещены.
- Package version и source commit выводятся в evidence; dependency на SOURCE filesystem запрещена.
- Equivalent read-only probe API предоставляет registry/selection/viewport/status без прямого ProcessMap import.

### Evidence на каждый сценарий

- Видео или trace для pointer scenarios; screenshots только как дополнение.
- DOM/semantic assertions и exported XML.
- Console/pageerror, network requests, save/journal results.
- RAF frame intervals и PerformanceObserver long tasks.
- Runtime/instance ids до/после recreate; counts listeners/timers/observers, где доступно.

## Функциональная scenario matrix

### P01 — открытие XML

**Шаги:** выбрать `small.bpmn`; дождаться explicit ready; проверить registry, SVG, DI и document id.

**Одинаковый результат:** все ожидаемые элементы присутствуют, `defs=true`, нет pageerror, контейнер ненулевой. Observer не выполняет ProcessMap HTTP.

**Дополнительно:** повторный open того же файла не дублирует `.bjs-container`; invalid XML оставляет controlled error и не разрушает прежний runtime.

### P02 — selection и continuity

**Шаги:** кликнуть task мышью; multi-select; кликнуть empty canvas/root; вызвать same-XML re-import; повторить для lane/participant/annotation; Esc.

**Результат:** selection callback и runtime совпадают; выбранный id сохраняется после re-import, если существует; удалённый id очищается; root/empty behavior соответствует baseline; host sidebar получает тот же normalized selection.

**Performance:** измерить selection latency и DOM/SVG delta; исторический O(n) focus/dim inflation считается риском, а не невидимым side effect.

### P03 — реальный pointer drag

**Обязательный gesture:**

1. Найти видимый `g[data-element-id]` и получить bounding box.
2. `page.mouse.move` в центр, `mouse.down`.
3. Переместить мышь серией промежуточных шагов с реальным временем, а не одним мгновенным jump.
4. `mouse.up`; дождаться drag-end и save/journal settle.
5. Проверить registry coordinates, parent, selection, exported DI и outbox/save outcome.

Повторить для task, pool label, empty pool body (pan, не move), lane и annotation там, где capability включена. Сохранить видео/trace и frame log.

**Результат:** тот же координатный delta в допустимом bpmn-js rounding; parent не меняется неожиданно; selection не залипает; нет `NaN`; undo/redo видит одну пользовательскую команду; повторный drag работает.

**Jank:** считать frames >16.7/33.3/50 ms, longest frame, long tasks, средний/min FPS и субъективно видимые остановки. Отсутствие JS exception не означает отсутствие jank.

### P04 — pan, zoom, zoom-scroll

**Шаги:** реальный mouse drag пустой области; zoom buttons; wheel согласно текущей disabled zoomScroll policy; fit; zoom around element; переключение viewer/modeler.

**Результат:** viewbox меняется как в baseline; overlays не мерцают/не теряются; controls и callbacks не дублируются; zoomScroll не включается случайно после recreate; culling не включается без отдельного решения.

### P05 — resize и viewport recovery

**Шаги:** изменить browser/host size; скрыть/показать tab; same-hash re-import; выполнить subprocess return с restore snapshot; затем user pan и повторный resize.

**Результат:** canvas resized один раз за settle window; diagram видима; explicit/persisted viewport восстановлен только до user touch; нет ResizeObserver loop и forced-reflow storm.

### P06 — subprocess navigation

**Шаги:** открыть CallActivity/SubProcess через drilldown; expanded/collapsed preview; вернуться; повторить с unsaved edit и после export.

**ProcessMap:** child session, flush/CAS, breadcrumbs и cache/viewport сохраняют существующий контракт.

**Observer:** `embedded` navigation работает для локальных planes; при `off` действие явно недоступно; нет создания ProcessMap session.

**Общий инвариант:** child elements не теряются при import/export/return; transient empty modeler не сохраняется.

### P07 — properties и moddle

**Шаги:** открыть properties; add/edit/delete/bulk delete; изменить documentation/name/listener; выполнить save/reopen и copy/paste.

**Результат:** XML, live modeler и UI совпадают; empty/delete semantics соответствуют baseline; Camunda/Zeebe priority и unknown fragments сохраняются; Observer local save не вызывает ProcessMap.

### P08 — overlays/decorations/V2

**Шаги:** включить legacy/V2 по capability; select element; pan/zoom/resize; re-import; recover runtime; click card; destroy.

**Результат:** legacy и V2 не дублируются; content providers совпадают; click не запускает drag/pan; overlay ids не остаются stale; destroy очищает DOM/listeners. Пустой Observer provider даёт отсутствие host-only cards, а не ошибку.

### P09 — context menu

**Шаги:** правый клик на element/canvas/connection/pool; create task/gateway/event/subprocess/annotation; rename/direct editing; delete; open properties; navigation.

**Результат:** target/action matrix совпадает; menu ownership и exclusions работают; direct editing получает focus; ввод не теряется; нет document/global listener duplication.

### P10 — copy/paste

**Шаги:** Ctrl/Cmd+C/V и context menu; task, expanded/collapsed subprocess; paste at point; cross-document/local mode; backend mode только ProcessMap.

**Результат:** remap/position/selection/extensions совпадают; Observer `local` не читает другой host clipboard и не вызывает REST; `off` возвращает disabled/unsupported. ProcessMap сохраняет существующий backend/local fallback только внутри adapter.

### P11 — undo/redo и commandStack

**Шаги:** pointer move, create, rename, connect, delete; undo/redo каждый; проверить availability и subsequent save.

**Результат:** модель и XML восстанавливаются; одна команда не дублируется в operations; private `commandStack.execute` patch восстановлен после destroy; stale re-import не ломает stack без baseline-совпадающей причины.

### P12 — XML editing и structure view

**Шаги:** ввести текст, подождать debounce, format, reset, structure navigation, duplicate scan/remove, Mod+S, invalid XML; перейти Diagram→XML→Diagram.

**Результат:** нет echo/dirty race; lint line/message совпадает; save результат читается обратно; readOnly блокирует edit/save; CodeMirror destroy/recreate не оставляет handlers.

### P13 — lint и validation

**Шаги:** выполнить XML lint и semantic profiles на known fixtures; safe auto-fix preview; применить только разрешённые ops.

**Результат:** rule ids/severity/summary совпадают; нет заявления о стандартном bpmnlint, которого нет; interview-only checks не включаются в Observer без provider.

### P14 — export и semantic diff

**Шаги:** после pointer/properties edit выполнить `saveXML`; открыть экспорт повторно; сравнить before/after semantic/position diff.

**Результат:** XML содержит все mutations и extensions; DI соответствует modeler; diff added/removed/changed/moved/resized/waypoints совпадает. ProcessMap ZIP/sidecars проверяются только как PM host feature.

### P15 — повторное открытие и persistence

**Шаги:** edit→manual save/autosave→close/reopen; backend/local current XML; snapshot recovery; offline/conflict scenarios для ProcessMap.

**Результат:** прочитанный XML равен последнему acknowledged local/remote XML; no stale overwrite; Observer local journal/readback подтверждает фактическую запись. Snapshot failure не выдаётся за успешный save.

### P16 — destroy/recreate runtime

**Шаги:** mount→open→select/drag→unmount→mount same document→open; повторить минимум 10 циклов в lifecycle test.

**Результат:** один active runtime/container; нет прежних events, timers, RAF, ResizeObserver, global handlers или delayed writes; старый async import не применяется к новому document; E2E hooks очищены/переустановлены.

### P17 — template packs, playback и advanced optional features

**Template:** capture/insert selection/subprocess, after/between/at point, undo, extensions, save/reopen.

**Playback:** prepare/play/next/prev/gateway/stop/clear, auto camera/reduced motion, re-import/recreate.

**Geometry/search:** existing golden fixtures, apply/unify undo/persist, search highlight/focus.

**Результат:** совпадение с ProcessMap, если capability включена пользователем; иначе явный unsupported. Ни одна из этих возможностей не блокирует/не добавляется в minimal C6 без отдельного решения.

### P18 — file drop и keyboard

**Шаги:** picker и real file drop; invalid/non-BPMN; readOnly; Ctrl и Meta; editable target; two mounted instances.

**Результат:** валидный локальный файл импортируется через ObserverAdapter; browser не открывает file как navigation; shortcuts срабатывают один раз в активном instance и не перехватывают редактируемые поля.

## Performance baseline и non-regression

### До выделения — C1

Для каждого fixture и named scenario зафиксировать минимум 5 повторов после warm-up, отдельно cold start:

- Import-to-ready и create-to-ready.
- Selection callback latency и DOM/SVG node delta.
- Pointer drag: frame intervals, dropped-frame percentages, long tasks, max frame, input-to-visual latency.
- Pan/zoom: те же frame metrics плюс overlay rebuild/mount calls.
- Direct editing: open-to-focused и typing 25 chars. Существующий `canvas-heavy-editing.spec.mjs` задаёт бюджеты 2500 ms; C1 проверяет их фактически, audit не заявляет PASS.
- `window.__PM_DIFF_CALLS__` delta на одну правку; существующий E2E contract — ≤1.
- Полные saveXML calls, network counts по endpoint, save latency и retry counts.
- Runtime/listener/timer/observer counts после 10 destroy/recreate cycles.
- Browser trace и raw JSON, не только rounded summary.

### После каждого move и в Observer

- Тот же fixture, browser version, hardware profile, viewport, flags и повторы.
- Сравнить distribution/median/p95 и worst-case, а не один удачный run.
- До теста зафиксировать measurement variance/noise budget. Любое превышение baseline за пределами этого budget — regression gate; нельзя постфактуально расширять порог.
- Функциональный PASS при повторяемом jank ухудшении считается `DEGRADED` до пользовательского решения.
- ProcessMap не переключается на новый adapter при неразрешённой performance regression.

### Известные риски baseline

- `BpmnStage.jsx:4822-4824,4924-4926`: viewport culling отключён после shapes-disappearance regression; включение не является parity.
- `patchOverlayPanPerf.js`: prototype patch и global preference могут повлиять на другой host; требуется isolation/performance check.
- `panProfiler.js`: profiling патчит DOM/network/listener APIs; отдельный no-profiler control обязателен.
- `createBpmnRuntime.js` и wiring используют private bpmn-js internals; version upgrades в parity contour запрещены.
- Historical Obsidian `Diagram Baseline No Overlays Canvas Profile.md` фиксирует субъективную медлительность после нескольких fix контуров; её `REVIEW_PASS` не является пользовательским acceptance.
- `contract-suite/manifest.json:676-695` содержит quarantined context-pad drag и TextAnnotation render-loop scenarios. Они остаются видимыми baseline gaps и не превращаются в PASS после extraction без фактического evidence.

## Итоговый verdict format

Для каждого scenario: `PASS`, `FAIL`, `BASELINE_GAP`, `NOT_SUPPORTED_BY_CAPABILITY`, `BLOCKED` или `DEGRADED`. Обязательные поля:

- ProcessMap before/after result и Observer result.
- Exact source/package commits и fixture hash.
- Functional evidence links внутри execution contour.
- Performance summary + raw evidence.
- Known baseline gaps и пользовательские решения.
- Нет итогового `PARITY_PASS`, пока обязательные сценарии имеют неразрешённые `FAIL/BLOCKED/DEGRADED` или pointer/performance evidence отсутствует.
