# PLAN — feature/canvas-workspace-bootstrap

> **For agentic workers:** выполнять как один bounded workspace-контур; продуктовая реализация требует отдельного approved PLAN.md.

**Goal:** подготовить автономную рабочую директорию `/Users/mac/agents_place/canvas` с минимальной инженерной дисциплиной и доказуемым read-only отношением к `/Users/mac/agents_place/kimi_PM`.

**Architecture:** новый проект имеет локальный canonical root только в TARGET. SOURCE поставляет соглашения об организации работы, но не код, зависимости, Git-метаданные или продуктовые настройки; будущий canvas планируется к переиспользованию через общий пакет и HostAdapter после отдельного аудита.

**Tech Stack:** Markdown, JSON, Git без remote; продуктовый стек в этом контуре не выбирается и не устанавливается.

**Spec:** пользовательское задание `feature/canvas-workspace-bootstrap` от 2026-12-14.

## ACCESS BOUNDARIES

- `ACTIVE_WORKTREE`: `/Users/mac/agents_place/canvas`.
- `CONTOUR_DIR`: `/Users/mac/agents_place/canvas/.planning/contours/feature/canvas-workspace-bootstrap`.
- `READ_ROOTS`: `/Users/mac/agents_place/kimi_PM` — эталон инженерной организации; `/srv/obsidian/project-atlas/ProcessMap` — запрошенный project context; историческое зеркало `/Users/mac/agents_place/kimi_PM/server-backup/srv/obsidian/project-atlas/ProcessMap` — только supplemental context.
- `WRITE_ROOTS`: только `/Users/mac/agents_place/canvas`; обязательный mirror — исключительно через доступный штатный script после чтения его интерфейса.
- `OBSIDIAN_NOTES`: `/srv/obsidian/project-atlas/ProcessMap`, read-only.
- `MIRROR`: `/Users/mac/agents_place/kimi_PM/tools/pm-agent-mirror-report.sh`, запуск только если файл доступен и поддерживает TARGET.
- `FORBIDDEN`: запись в SOURCE, секреты, продуктовый код, зависимости, symlink/submodule/subtree на SOURCE, внешние Git-операции и любые deploy/production/stage-действия.

## Исходное состояние

- TARGET `/Users/mac/agents_place/canvas`: существует, realpath совпадает с заданным, пуст, не является Git worktree, чужих файлов нет.
- SOURCE `/Users/mac/agents_place/kimi_PM`: существует, realpath отличается от TARGET, не является Git worktree на верхнем уровне; поэтому `remote`, `branch`, `HEAD`, `status` и `diff` для самого SOURCE не определены.
- Вложенные репозитории SOURCE не используются как baseline этого контура.
- TARGET и SOURCE не вложены друг в друга.
- Обязательный `/srv/obsidian/project-atlas/ProcessMap` недоступен; прочитаны исторические зеркала `EPIC BOARD.md`, `ACTIVE TASKS.md` и Git/release contract из SOURCE с пометкой `PARTIAL_CONTEXT`.
- RAG preflight завершился с `RAG_CONFIG_ERROR` из-за отсутствующего индекса; итоговый статус контура будет `DEGRADED`, без продуктовых изменений.
- `processmap-agent` отсутствует в runtime skill registry; его SOURCE-версия и применимые references прочитаны как контракт. `./tools/pm-skill-check.sh` вернул успех.

## Разрешённая file map

- [x] Создать `.planning/contours/feature/canvas-workspace-bootstrap/PLAN.md` — границы, исходное состояние, file map, STOP-условия и приёмка.
- [x] Создать `.planning/contours/feature/canvas-workspace-bootstrap/BASELINE_AUDIT.md` — git/file proof, матрица SOURCE → TARGET, решения и ограничения контекста.
- [x] Создать `.planning/contours/feature/canvas-workspace-bootstrap/RAG_PREFLIGHT.md` — фактическая команда, exit code и ошибка.
- [x] Создать `.planning/contours/feature/canvas-workspace-bootstrap/ACCESS_PREFLIGHT.md` — фактические read/write результаты обязательных roots.
- [x] Создать `AGENTS.md` — автономные правила проекта, контуров, git-proof, доступа и owner gates.
- [x] Создать `README.md` — назначение, локальность, отделение от ProcessMap, текущий статус и границы.
- [x] Создать `.gitignore` — локальные зависимости, артефакты, кэши, журналы, временные файлы, OS-файлы и секреты.
- [x] Создать `.planning/contours/feature/canvas-workspace-bootstrap/HANDOFF.md` — проверенный итог и следующий разрешённый шаг.
- [x] Создать `.planning/contours/feature/canvas-workspace-bootstrap/STATE.json` — машиночитаемый статус, файлы, проверки и ограничения.
- [x] Выполнить `git init -b main` в TARGET после инвентаризации; `.git/` — локальная служебная метаинформация, без remote, commit, push, PR, merge и deploy.

Никакие другие файлы и продуктовые каталоги не разрешены. `.editorconfig`, отдельные GSD-шаблоны, схемы, `package.json`, LICENSE и CI/CD не создаются: в применимом SOURCE root/corp contract `.editorconfig` не подтверждён, а остальное не требуется для воспроизведения этого bounded baseline.

## Порядок

1. Зафиксировать PLAN и ACCESS_PREFLIGHT, затем сравнительную матрицу в BASELINE_AUDIT.
2. Сохранить фактический RAG failure и инициализировать локальный Git в пустом TARGET.
3. Создать только перечисленные baseline-файлы.
4. Проверить структуру, JSON, локальные ссылки, запрещённые переносы, отсутствие remote и неизменность контрольных SHA-256 SOURCE.
5. Заполнить HANDOFF и STATE фактическими результатами; выполнить mirror только штатным доступным script либо зафиксировать `MIRROR_BLOCKED`.

## STOP-условия

- TARGET или SOURCE исчезли, совпали по realpath или оказались неожиданно вложенными.
- В TARGET появились чужие/непонятные файлы либо незакоммиченные изменения вне file map.
- Обнаружен dirty Git baseline, затрагивающий файлы, которые предполагается переносить.
- Требуется файл или действие вне разрешённой file map без предварительного обновления PLAN и обоснования.
- Требуется продуктовый код, перенос canvas, зависимость на SOURCE, секреты, внешний remote или deploy.
- Доступ к обязательному root утрачен; `LOCK_BUSY`; повторный цикл исправления не даёт нового evidence.
- Бюджет: не более 120k роста контекста и 100 LLM/tool steps; превышение требует отдельного approve.

## Критерии приёмки

- Созданы ровно заявленные baseline-файлы и `.git/`; remote отсутствует, commit не создавался.
- TARGET и SOURCE остаются разными realpath; контрольные SHA-256 прочитанных файлов SOURCE совпадают до/после.
- `AGENTS.md` объявляет canonical root `/Users/mac/agents_place/canvas`, задаёт SOURCE read-only и запрещает merge/deploy/PR/push без отдельного approve.
- `README.md` сообщает `workspace prepared, product not implemented` и не содержит выдуманных команд продукта.
- `.gitignore` не исключает исходники, `.planning`, контракты или тестовые фикстуры.
- В TARGET нет продуктовых каталогов, canvas-кода, секретов, зависимостей, runtime/build-артефактов, symlink и старых canonical/deploy-путей.
- Все относительные Markdown-ссылки разрешаются в существующие файлы либо явно помечены как будущие; `STATE.json` валиден.
- Финальные branch/HEAD/status/diffstat и полный список файлов зафиксированы. Build/tests не заявляются: продуктовых проверок ещё нет.
- Mirror выполнен со статусом `MIRROR_OK` либо точно зафиксирован `MIRROR_BLOCKED`.

## Риски и откат

- Ошибочная запись вне TARGET предотвращается ограничением команд и последующим сравнением контрольных хэшей SOURCE.
- Новые файлы TARGET полностью принадлежат этому контуру; откат возможен удалением только перечисленных новых файлов и `.git/` после отдельного решения владельца. Деструктивные команды в этом контуре не выполняются.
