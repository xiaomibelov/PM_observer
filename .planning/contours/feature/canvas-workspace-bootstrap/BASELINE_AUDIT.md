# BASELINE AUDIT — feature/canvas-workspace-bootstrap

## Исходный git/file proof

### TARGET до изменений

- `pwd`: `/Users/mac/agents_place/canvas`.
- `realpath`: `/Users/mac/agents_place/canvas`.
- Git worktree: нет; `remote`, `branch`, `HEAD`, `status`, `diff`, `cached diff` не определены.
- Неотслеживаемые файлы: не применимо до `git init`; фактическое содержимое — пусто.
- Верхнеуровневая структура: только `.` и `..`; чужой проект и unrelated baseline отсутствуют.

### SOURCE до изменений

- `pwd`: `/Users/mac/agents_place/kimi_PM`.
- `realpath`: `/Users/mac/agents_place/kimi_PM`.
- Git worktree на верхнем уровне: нет; `remote`, `branch`, `HEAD`, `status`, `diff`, `cached diff` для SOURCE root не определены.
- Неотслеживаемые файлы Git на верхнем уровне: не применимо. Dirty-файлы Git SOURCE root не могут быть вычислены; вложенные репозитории не выбраны как baseline.
- Верхнеуровневая структура: `.agents`, `.canonical`, `.kimi`, `.kimi-code`, `.kimi-design`, `.planning`, `.superpowers`, `.tools`, `.worktrees`, `agent-settings`, `archives`, `graphify-out`, `rag-index`, `server-backup`, `tools`, служебные/отчётные файлы и runtime/cache-каталоги.
- Контрольные SHA-256 прочитанных baseline/contract-файлов:
  - `AGENTS.md`: `434de8920fff8c70ef3d678c888c6cf6c36d96beaa30c00a11f9ca6e669e8729`.
  - `.gitignore`: `fb2cec843fc00fe37282df1546f33fb1a6c791bccbd3e24f8021e5d933139acd`.
  - `.kimi/skills/processmap-agent/SKILL.md`: `ad795af42b8e095a4840eedd87992e17731d3b804a57c9c05e7334ec87b0b45e`.
  - `references/execution-budget.md`: `eb741ae6baf93d31f7dc071386f072f61e7f10a75f87db23334068548761577a`.
  - `references/evidence-discipline.md`: `50a784e84759dbafd237add6d9f23f7c978b91519ed4d03ada9596d25b30971b`.
  - `.canonical/corp/processmap/AGENTS.md`: `97cef58040c7098c2738c3f8312a3d389c5126877d8f1d4fa28572ab8aa77975`.
  - `tools/rag/pm-rag-agent-preflight.mjs`: `2a666517c04976bc7bcf78880cc3062513beb50bc70f32417b25dbe856678942`.

TARGET и SOURCE — разные, не вложенные директории. `BLOCKED` по realpath/чужому содержимому не требуется.

## Preflight

- Runtime skill `processmap-agent` недоступен для вызова через `Skill`; SOURCE-версия прочитана напрямую как контракт. `pm-skill-check.sh`: `OK: all required ProcessMap skills are present.`
- RAG: `DEGRADED`, exit `2`, отсутствует configured default index. Точная ошибка — [RAG_PREFLIGHT.md](RAG_PREFLIGHT.md).
- Обязательный Obsidian root `/srv/obsidian/project-atlas/ProcessMap`: `NOT_FOUND`, зафиксирован `PARTIAL_CONTEXT`.
- Доступные исторические зеркала `EPIC BOARD.md`, `ACTIVE TASKS.md` и Git/release contract прочитаны внутри SOURCE. Из них взяты только общие принципы bounded execution, source-of-truth и handoff; исторические задачи, SHA, remote и окружения не переносятся.
- Mirror entrypoint `/Users/mac/agents_place/kimi_PM/tools/pm-agent-mirror-report.sh` отсутствует; финальный статус будет `MIRROR_BLOCKED`, если до стадии MIRROR он не появится.

## Сравнительная матрица SOURCE → TARGET

| Компонент | SOURCE | TARGET до | Переносимая конвенция / адаптация | Сознательно не переносится | Причина |
|---|---|---|---|---|---|
| Canonical root | Workspace `/Users/mac/agents_place/kimi_PM` с собственной маршрутизацией | Нет | `AGENTS.md` объявит `/Users/mac/agents_place/canvas` единственным локальным root | Старые repo roots, remotes и адреса окружений | Новый проект самостоятелен |
| Agent contract | Корневой `AGENTS.md`, ProcessMap skill и references | Нет | Компактный автономный `AGENTS.md`: контуры, file map, git-proof, evidence, STOP, owner gates, SOURCE read-only | Продуктовый ProcessMap skill, prod/stage и deploy-регламенты | Нужна дисциплина без переноса продукта |
| Project README | В SOURCE root нет общего README новой программы | Нет | Минимальный `README.md` со статусом и границами | Команды запуска/сборки/тестов | Программа ещё не реализована |
| Git baseline | SOURCE root не Git worktree | Нет | Локальный `git init -b main`, без remote и commit | `.git` SOURCE, ветки и история | Чистая самостоятельная история |
| Ignore policy | Минимальный `.gitignore` для текущего workspace | Нет | Адаптированный `.gitignore` для будущего local desktop/web/MCP | Игнорирование исходников, контуров и фикстур | Сохранить будущий diff полным |
| Formatting config | `.editorconfig` не найден в SOURCE root и применимом corp checkout | Нет | Не создавать в этом контуре | `.editorconfig` и стеко-специфические конфиги | Нет подтверждённого эталона и необходимости |
| Contour structure | `.planning/contours/<type>/<name>` | Нет | Только `feature/canvas-workspace-bootstrap` и обязательные артефакты | Исторические контуры, STATE и отчёты SOURCE | Нужна структура, не история |
| GSD schemas/templates | Схемы registry/module map/locks/ledger; отдельные Markdown-шаблоны не найдены | Нет | Формат текущего PLAN/HANDOFF/STATE зафиксирован непосредственно в артефактах | Схемы и новые шаблоны | Для одного baseline-контура избыточны |
| Access evidence | `ACCESS_PREFLIGHT.md`, явные READ/WRITE roots | Нет | Создать текущий `ACCESS_PREFLIGHT.md` | Чужие access reports | Воспроизводимая граница записи |
| RAG | SOURCE tools, facts и индексы; обязательный preflight | Нет | Сохранить только фактический `RAG_PREFLIGHT.md` | Индексы, tools, facts, пересборка | Запрещены runtime-перенос и записи SOURCE |
| Handoff/state | PLAN, handoff, STATE и git/file proof | Нет | `PLAN.md`, `BASELINE_AUDIT.md`, `HANDOFF.md`, `STATE.json` | Исторические значения и lineage | Автономный handoff текущего контура |
| Obsidian | Внешний project atlas и исторические зеркала | Нет | Зафиксировать доступность и mirror verdict | Копии заметок, прямая запись в vault | Context read-only; mirror только штатным script |
| Product structure | Frontend/backend/canvas и другие реализации в проектных checkout | Нет | Только намерение будущего общего пакета и HostAdapter в тексте | `apps`, `packages`, `src`, canvas-файлы, package.json | Требуется отдельный approved contour |
| Dependencies/runtime | node_modules, indexes, caches, snapshots, DB и журналы | Нет | Ignore-правила для будущих локальных артефактов | Сами зависимости и runtime-артефакты | Автономность и чистый baseline |
| Delivery | Исторические release/deploy/CI-настройки | Нет | Owner gate в `AGENTS.md` | LICENSE, CI/CD, release/deploy, GitHub remote | Нет отдельного решения пользователя |

## Принятые решения

1. Создать ровно девять файлов из `PLAN.md` и локальную `.git/`; `ACCESS_PREFLIGHT.md` включён как обязательный контрактный evidence-файл.
2. Не создавать `.editorconfig`: проверка SOURCE root и применимого corp checkout не подтвердила его использование. Общий рекурсивный поиск по всему архивному SOURCE был ограничен по времени и не служит доказательством глобального отсутствия.
3. Не копировать GSD-схемы: они описывают инфраструктуру модулей и ledger, которой у нового пустого проекта пока нет.
4. Зафиксировать итоговый статус `DEGRADED` из-за RAG failure и недоступного актуального Obsidian root; разрешённый baseline всё равно проверяется полностью.
5. Не назначать remote и не делать commit/push/PR/merge/deploy.
