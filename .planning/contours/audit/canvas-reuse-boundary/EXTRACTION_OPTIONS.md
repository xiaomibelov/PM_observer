# EXTRACTION_OPTIONS

## Исходные ограничения

- Общий результат должен быть одним versioned implementation source для ProcessMap и Observer; копия реализации не считается переиспользованием.
- TARGET не получает symlink/submodule/`file:`/runtime binding на `/Users/mac/agents_place/kimi_PM`.
- Текущий canvas тесно связан с ProcessMap: см. `CANVAS_DEPENDENCY_MAP.md`; `BpmnStage.jsx` содержит 6729 lines и прямые API/session/outbox/telemetry imports.
- Низкоуровневый seam уже существует: `src/features/process/bpmn/runtime/createBpmnRuntime.js`; wiring имеет injectable defaults, но defaults ведут к ProcessMap.
- ProcessMap contract suite и characterization tests находятся рядом с кодом в `processmap-frontend`; их сохранение и запуск после каждого move критичны.
- Локальный baseline для этого сравнения: frontend HEAD `8f92f5cb1bc2b424b493c04ab8e5b885f1031727`. Live remote freshness не проверялась.

## Вариант A — общий пакет внутри SOURCE

Пример целевого пути: `processmap-frontend/packages/processmap-canvas`, публичное имя `@processmap/canvas`. ProcessMap импортирует workspace package; Observer использует версионированный npm/tarball artifact, произведённый из зафиксированного commit.

| Критерий | Оценка |
|---|---|
| Отсутствие форка | Полное: один source в существующем owner repo; Observer не хранит копию. |
| Сохранение возможностей | Наилучший шанс: move маленькими slices, существующие fixtures/tests остаются рядом, ProcessMap adapter можно вводить по одному seam. |
| Риск регрессий ProcessMap | Наименьший из допустимых вариантов при move-only изменениях и parity после каждого slice. Глобальные patches/singletons остаются риском до изоляции. |
| Автономная сборка Observer | Да, только через versioned package artifact с dependencies/metadata. Локальный путь к SOURCE запрещён. |
| Версионирование/commit | Package version + source commit + lockfile Observer. Текущий HEAD можно использовать как audited reference, но release baseline должен быть отдельно approved. |
| Сложность HostAdapter | Высокая по предметной области, но адаптер можно строить постепенно рядом с существующими ProcessMap call sites. |
| Воспроизводимая сборка | Хорошая при lockfile, package tarball с deterministic contents и CI provenance. Текущий canonical remote — corp GitLab; GitHub-specific delivery не предполагается. Observer GitHub CI должен получать pinned artifact через явно выбранный канал. |
| Количество изменений ProcessMap | Умеренное и поэтапное: package manifests/workspace config, moves, import rewrites и adapters. Нет необходимости одновременно создавать новый repo. |
| Будущие обновления | Observer обновляет pinned version после parity; ProcessMap развивает тот же package. Возможен поздний переход к B без смены public API. |

**Условие автономности:** до Observer vertical slice нужен отдельно approved distribution channel (registry или versioned tarball/release artifact). Просто наличие каталога в SOURCE каналом не является.

## Вариант B — независимый canvas repo / публикуемый пакет

| Критерий | Оценка |
|---|---|
| Отсутствие форка | Полное при одном назначенном owner repo и отсутствии vendored copies. |
| Сохранение возможностей | Возможно, но первый move переносит код и тестовую инфраструктуру в новый контекст; больше шансов потерять implicit CSS/global/session behavior. |
| Риск регрессий ProcessMap | Выше на начальном cutover: ProcessMap сразу зависит от внешнего versioned package; characterization сначала придётся связать с другим repo. |
| Автономная сборка Observer | Наилучшая: обычная package dependency без ProcessMap checkout. |
| Версионирование/commit | Стандартные package versions/tags и lockfiles; совместимость ProcessMap фиксируется явно. |
| Сложность HostAdapter | Такая же предметная сложность, плюс необходимость сразу определить standalone test/build/release contract. |
| Воспроизводимая сборка | Наилучшая для GitHub/CI при публичном или доступном registry; release provenance проще. |
| Количество изменений ProcessMap | Больше: новый owner/repo/CI/release, package extraction, затем ProcessMap dependency cutover. |
| Будущие обновления | Чёткая независимая ownership и semver, но координация двух repos обязательна с первого дня. |

B рационален после доказанной стабильности package API или если владелец отдельно решит, что canvas не должен принадлежать ProcessMap repo. Это отдельная организационная и delivery decision, не требование текущего кода.

## Вариант C — direct source import, submodule, symlink или копирование

| Критерий | Оценка |
|---|---|
| Отсутствие форка | Копирование создаёт fork сразу; submodule/symlink создают source coupling и разные согласованные checkout states. |
| Сохранение возможностей | Копия быстро устареет; direct source import тянет ProcessMap internals и не формирует проверяемый public API. |
| Риск регрессий ProcessMap | Может быть скрыт до несовпадающих версий Observer; shared working tree создаёт непредсказуемые изменения. |
| Автономная сборка Observer | Нет: требуется SOURCE/конкретный filesystem layout либо поддерживаемая копия. |
| Версионирование/commit | Symlink вообще не фиксирует содержимое; submodule фиксирует repo commit, но не решает host coupling; копия теряет общую lineage. |
| Сложность HostAdapter | Скрывает необходимость адаптера вместо её решения. |
| Воспроизводимая сборка | Не соответствует ограничениям TARGET и требует дополнительных checkout/dependency assumptions. |
| Количество изменений ProcessMap | Может выглядеть минимальным, но переносит стоимость в расхождения и потерю возможностей. |
| Будущие обновления | Ручной re-copy/merge и дрейф; нет безопасного update contract. |

**Вердикт:** неприемлем и прямо запрещён TARGET contract.

## Рекомендация — A с publishable boundary

Рекомендуется **вариант A: `@processmap/canvas` внутри `processmap-frontend/packages/processmap-canvas`, с независимым версионированным artifact для Observer**.

Причины связаны с фактической картой, а не с скоростью:

1. Reusable runtime уже существует, но главный риск — не constructor, а потеря save/selection/overlays/performance behavior при разрыве implicit contracts. Локальные tests и fixtures в SOURCE позволяют двигаться маленькими проверяемыми slices.
2. ProcessMap может перейти на пакет через `ProcessMapAdapter` без одновременной организационной миграции в новый repo. Это уменьшает blast radius, сохраняя единый source.
3. Observer получает нормальный versioned package, а не filesystem binding. Public API и HostAdapter остаются независимыми от того, где находится owner repo.
4. Вариант A не блокирует B: после стабилизации API и autonomous test suite пакет можно выделить в отдельный repo как целый unit, без переписывания consumers.

## Обязательные условия рекомендации

- Назначен владелец пакета и минимальный public API; `BpmnStage` не публикуется как единый black box.
- Package имеет собственные manifest, exports, CSS/assets, characterization/unit/browser tests и compatibility matrix.
- ProcessMapAdapter реализует все включённые ProcessMap capabilities; Observer получает только явно включённые local capabilities.
- Каждый move сопровождается ProcessMap parity и performance baseline comparison.
- Observer фиксирует package version и исходный commit в lockfile/provenance; никаких `file:`, symlink, submodule или copied source.
- До vertical slice выбран воспроизводимый artifact channel. Если это невозможно разрешить, выполнение останавливается на package/ProcessMap parity gate; обход через SOURCE path запрещён.
