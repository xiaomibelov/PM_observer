# PLAN — audit/canvas-reuse-boundary

## Цель и статус контура

Read-only аудит существующего ProcessMap canvas и доказательный план его переиспользования отдельной программой через общий пакет и явный `HostAdapter`, без копирования реализации и без продуктовых изменений. Этот PLAN разрешает только документы аудита; execution последующих контуров требует отдельного approve.

## Исходное состояние и доступ

- `TARGET`: `/Users/mac/agents_place/canvas`; realpath совпадает; Git branch `main`; HEAD `UNBORN`; remote отсутствует. Baseline-файлы `.gitignore`, `AGENTS.md`, `README.md` и `.planning/contours/feature/canvas-workspace-bootstrap/**` уже существуют как untracked и не входят в file map этого контура.
- `SOURCE`: `/Users/mac/agents_place/kimi_PM`; realpath совпадает; корень не является Git-репозиторием. Актуальный исследуемый checkout: `/Users/mac/agents_place/kimi_PM/.canonical/corp/processmap-frontend`, branch `feature/browser-run-contract`, HEAD `8f92f5cb1bc2b424b493c04ab8e5b885f1031727`, remote `origin` указывает на corp GitLab. До аудита tracked diff пуст; существуют untracked `tools/browser-run/**`, не относящиеся к canvas baseline. Выводы о canvas относятся к HEAD и совпадающему с ним локальному содержимому; untracked browser tooling, если используется, маркируется отдельно.
- TARGET и SOURCE существуют, realpath различны, неожиданной вложенности нет.
- `READ_ROOTS`: SOURCE canonical frontend и непосредственно связанные canvas-контракты/docs; `/Users/mac/agents_place/kimi_PM/AGENTS.md`; доступные Obsidian notes; TARGET baseline/AGENTS. Назначение — правила, фактический код, зависимости, тестовые и эксплуатационные контракты.
- `WRITE_ROOT`: только `/Users/mac/agents_place/canvas/.planning/contours/audit/canvas-reuse-boundary/`. Создание этого `PLAN.md` подтверждает доступ на запись штатным Write tool.
- `OBSIDIAN_NOTES`: обязательный `/srv/obsidian/project-atlas/ProcessMap` на момент PLAN отсутствует; доступный исторический mirror внутри SOURCE используется только как supplemental context.
- `MIRROR`: только штатный `tools/pm-agent-mirror-report.sh` после проверки интерфейса; SOURCE не изменять.
- `processmap-agent` отсутствует в runtime skill registry; `./tools/pm-skill-check.sh` завершился с `OK: all required ProcessMap skills are present.`
- RAG preflight завершился exit `2`: configured RAG index отсутствует. Это `DEGRADED`, не повод для исправления RAG.

## Точная file map

Разрешено создать и впоследствии обновить только:

1. `PLAN.md` — scope, доказательства доступа, критерии и STOP-условия.
2. `RAG_PREFLIGHT.md` — фактические команды, exit codes, stdout/stderr и ограничения контекста.
3. `CANVAS_CAPABILITY_INVENTORY.md` — возможности, входные точки, зависимости, границы и проверка паритета.
4. `CANVAS_DEPENDENCY_MAP.md` — `CANVAS_CORE`, `HOST_DEPENDENT`, `PROCESSMAP_ONLY`, `OBSERVER_ONLY`, singleton/side effects.
5. `HOST_ADAPTER_CONTRACT.md` — draft-контракт и поведение ProcessMap/Observer адаптеров.
6. `EXTRACTION_OPTIONS.md` — сравнение вариантов A/B/C и рекомендация.
7. `IMPLEMENTATION_PLAN.md` — последующие bounded contours, зависимости, acceptance, STOP и rollback.
8. `PARITY_TEST_PLAN.md` — функциональный и performance parity, включая реальный pointer drag.
9. `HANDOFF.md` — выводы, риски, Git-proof, mirror и следующий контур.
10. `STATE.json` — машиночитаемый статус, файлы, проверки, ограничения и следующий шаг.

Новая потребность вне этого списка является STOP-условием.

## Метод

1. Зафиксировать preflight и Git-proof до исследования; сохранить ошибку RAG дословно.
2. Прочитать применимые AGENTS и доступные релевантные Obsidian notes, отделяя актуальные факты кода от исторических решений и пользовательских отклонений.
3. Пройти от `BpmnStage.jsx`, `ProcessStage.jsx`, BPMN feature/notation modules, sidebar, styles/assets, package/Vite config к фактическим импортам и тестам. Не считать название директории доказательством возможности.
4. Для каждой возможности зафиксировать source path/entry point, режимы, host-связанность и способ parity-проверки.
5. Спроектировать только документируемый `HostAdapter`, сравнить варианты выделения и декомпозировать последующую реализацию.
6. Проверить file map, JSON, локальные Markdown-ссылки, отсутствие продуктовых файлов/запрещённых binding и неизменность SOURCE; затем выполнить mirror, если штатный интерфейс доступен.

## STOP-условия

- TARGET/SOURCE совпали, исчезли или обнаружилась неожиданная вложенность.
- Для подтверждения границы требуется запись в SOURCE, продуктовый код, dependency/binding, remote, install или команда с артефактами в SOURCE.
- Нужен файл вне file map либо запись вне WRITE_ROOT.
- Обнаружены секреты или требуется обход отказа доступа.
- Canvas baseline имеет неизолированные изменения, делающие выводы непроверяемыми; такие изменения сначала перечисляются и маркируются `MIXED_WORKING_TREE`.
- Проверка противоречит заявленному результату или повторная попытка не даёт нового evidence.

## Критерии приёмки

- Все 10 файлов созданы только в разрешённой директории и перечислены в `STATE.json`.
- Inventory покрывает все возможности из задания; отсутствующие явно маркированы `NOT_FOUND` с фактическими search roots либо `NOT_VERIFIED` с причиной.
- Dependency map содержит четыре класса и все обнаруженные API/session/storage/flags/hooks/routing/assets/DOM-связанности, singleton и import side effects.
- HostAdapter описывает обязательность, оба host-варианта, отсутствие метода и запрет скрытого ProcessMap fallback для каждого метода.
- Сравнены A/B/C по всем заданным критериям; одна рекомендация связана с фактической картой зависимостей.
- Implementation plan начинается с characterization tests и заканчивает vertical slice до watcher/MCP/tray; каждый контур имеет paths, запреты, inputs, artifacts, acceptance, STOP и rollback.
- Parity plan включает реальные pointer-сценарии, jank/frame drops, destroy/recreate и измерение baseline до выделения; не присваивает неизмеренные значения.
- `STATE.json` валиден; локальные Markdown-ссылки разрешаются; итоговый Git-proof подтверждает отсутствие продуктовых и Git-мутаций.
- Ошибки RAG/Obsidian/mirror, если останутся, отражены как `DEGRADED`/`MIRROR_BLOCKED` с точной причиной.
