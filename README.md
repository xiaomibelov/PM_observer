# PM Observer

Локальная самостоятельная программа PM Observer для дальнейшей разработки canvas-рабочего пространства.

- Canonical GitHub-репозиторий: https://github.com/xiaomibelov/PM_observer.git
- Локальная разработка: `/Users/mac/agents_place/canvas`
- Planning root: `/Users/mac/agents_place/canvas/.planning/contours/`

**Текущий статус:** `workspace prepared, product not implemented`.

Проект отделён от ProcessMap. В будущем предполагается переиспользовать существующий canvas через общий пакет `@processmap/canvas` и явный `HostAdapter`, без копирования реализации. Выделение пакета и его контракта требует отдельного аудита и approved PLAN.

Сейчас подготовлены только правила работы агентов, локальный Git с canonical GitHub remote, ignore-политика и артефакты начальных контуров. UI, desktop/web/MCP-реализация, зависимости, команды запуска, сборка и тесты ещё не созданы.

## Границы текущего контура

- Разрешена только базовая организация рабочей директории и подключение Observer GitHub remote.
- Перенос canvas и продуктовый код требуют следующих отдельных approved контуров.
- `/Users/mac/agents_place/kimi_PM` используется только как read-only donor/SOURCE инженерных конвенций и будущего аудита.
- Commit, push, PR/MR, merge и deploy требуют отдельного явного approve пользователя.

Правила работы: [AGENTS.md](AGENTS.md).

Итог начального контура: [HANDOFF.md](.planning/contours/feature/canvas-workspace-bootstrap/HANDOFF.md).
