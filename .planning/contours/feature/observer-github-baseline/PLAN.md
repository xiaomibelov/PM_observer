# PLAN — feature/observer-github-baseline

## Цель и статус

Подключить GitHub `https://github.com/xiaomibelov/PM_observer.git` как canonical remote только для PM Observer, проверить доступ и состояние remote, затем при пустом remote обновить локальные source-truth документы. Первый commit/push не входит в контур.

Параллельный C1 `feature/canvas-characterization-baseline` остаётся `BLOCKED`: corp GitLab SSL error сохраняется, `APPROVED_BASELINE=null`. Corp fetch, C1 worktree/tests и C2 запрещены.

## Исходное состояние и доступ

- Стартовый и основной cwd: `/Users/mac/agents_place/canvas`; realpath совпадает.
- `LOCAL_ROOT`: `/Users/mac/agents_place/canvas`, branch `main`, HEAD `UNBORN`, remote отсутствует, tracked/cached diff пуст. Существующие untracked baseline-файлы сохраняются.
- `ProcessMap SOURCE`: `/Users/mac/agents_place/kimi_PM`; frontend realpath `/Users/mac/agents_place/kimi_PM/.canonical/corp/processmap-frontend`, branch `feature/browser-run-contract`, HEAD `8f92f5cb1bc2b424b493c04ab8e5b885f1031727`. Realpath LOCAL_ROOT и SOURCE различны.
- `READ_ROOTS`: LOCAL_ROOT `AGENTS.md`, `README.md`, `.git/info/exclude`, предыдущий audit HANDOFF; ProcessMap workspace `AGENTS.md` и frontend Git state. Назначение — правила, baseline и доказательство неизменности SOURCE.
- `WRITE_ROOTS`: только перечисленные ниже файлы LOCAL_ROOT и локальная Git-конфигурация `origin`. ProcessMap read-only.
- `OBSIDIAN_NOTES`: не требуются для GitHub baseline.
- `MIRROR`: только штатный `/Users/mac/agents_place/kimi_PM/tools/pm-agent-mirror-report.sh`, проверка на финальной стадии.
- RAG preflight выполнен из bounded subshell с возвратом в LOCAL_ROOT; exit `2` из-за отсутствующего configured index. Это `DEGRADED`, RAG не исправляется.
- Создание этого PLAN через Write подтверждает `WRITE_OK` для contour root.

## Точная file map

1. `.git/config` — только добавление `origin=https://github.com/xiaomibelov/PM_observer.git`, если remote отсутствует; существующий отличающийся URL является STOP.
2. `.git/info/exclude` — добавить отдельную строку `.worktrees/` только при пустом remote и отсутствии записи.
3. `AGENTS.md` — Observer canonical root/remote/cwd/planning/worktrees, ProcessMap donor boundary, owner gates и запрет вывода credentials/изменения global Git settings.
4. `README.md` — название PM Observer, GitHub URL, локальная разработка и существующий статус `workspace prepared, product not implemented`.
5. `.planning/contours/feature/observer-github-baseline/PLAN.md` — этот bounded scope.
6. `.planning/contours/feature/observer-github-baseline/GITHUB_SYNC.md` — фактические GitHub/Git-proof результаты.
7. `.planning/contours/feature/observer-github-baseline/RAG_PREFLIGHT.md` — команда, cwd, exit code и sanitized stdout/stderr.
8. `.planning/contours/feature/observer-github-baseline/HANDOFF.md` — итог, ограничения и следующий owner gate.
9. `.planning/contours/feature/observer-github-baseline/STATE.json` — машиночитаемый статус, файлы, C1/C2 gates и mirror.

Новая потребность вне file map является STOP. Директорию `.worktrees/` не создавать.

## Порядок и gates

1. Зафиксировать исходный Git-proof LOCAL_ROOT и ProcessMap frontend без fetch.
2. Добавить отсутствующий `origin`; существующий совпадающий URL оставить, отличающийся — `BLOCKED`.
3. Выполнить `GIT_TERMINAL_PROMPT=0 git ls-remote origin`. При успехе — `git fetch origin` и `git ls-remote --symref origin HEAD`. Не повторять одинаковые неуспешные вызовы.
4. Если remote непустой: не менять README/AGENTS/exclude, зафиксировать default branch, HEAD, корневое remote tree и пересечения; завершить `BLOCKED` до решения о согласовании историй.
5. Если remote пустой: обновить exclude и документы, создать evidence, повторить Git-proof и проверить file map.
6. Commit, push, pull, merge, rebase, force push, PR/MR, deploy, worktree и продуктовая реализация запрещены.

## Критерии приёмки

- `origin` имеет точный разрешённый URL; GitHub access gate имеет фактический результат без интерактивной авторизации.
- Remote refs/default branch и совместимость с локальным `UNBORN main` зафиксированы.
- При пустом remote `.worktrees/` присутствует одной строкой только в `.git/info/exclude`, а AGENTS/README содержат требуемую Observer source truth без выдуманных команд или release claims.
- Созданы только пять разрешённых planning-файлов; STATE валиден и содержит `c1_status=BLOCKED`, `c1_approved_baseline=null`, `c2_started=false`.
- Финальный Git-proof подтверждает прежний branch/HEAD, отсутствие запрещённых операций, неизменность ProcessMap и отсутствие C1 worktree/tests.
- RAG и mirror ошибки отражены фактически; основной результат не выдаётся за полный DONE при `MIRROR_BLOCKED`.

## STOP-условия

- Отличающийся существующий `origin`, ошибка GitHub access или непустой remote с коммитами.
- Совпадение realpath LOCAL_ROOT/SOURCE, неожиданные чужие изменения или необходимость выйти за file map.
- Запрос credentials, интерактивная авторизация, необходимость менять SSL/global Git/credential settings.
- Необходимость pull/merge/rebase/commit/push, создание worktree или запуск C1/C2.
- Проверка противоречит заявленному результату либо повтор не даёт нового evidence.
