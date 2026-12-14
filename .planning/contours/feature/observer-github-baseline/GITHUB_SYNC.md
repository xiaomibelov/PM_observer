# GitHub sync evidence — feature/observer-github-baseline

## Canonical remote

- Observer local root: `/Users/mac/agents_place/canvas`.
- Remote name: `origin`.
- Remote URL: `https://github.com/xiaomibelov/PM_observer.git`.
- До контура remote отсутствовал. `git remote add origin https://github.com/xiaomibelov/PM_observer.git` завершился с exit `0`.
- После добавления `git remote -v` и `git config --local --get remote.origin.url` подтвердили точный URL для fetch и push.
- Этот remote относится только к Observer. Corp GitLab ProcessMap не заменяется.

## GitHub access gate

Все команды выполнялись из `/Users/mac/agents_place/canvas` с `GIT_TERMINAL_PROMPT=0` для сетевых операций:

| Команда | Exit | Фактический результат |
|---|---:|---|
| `git ls-remote origin` | 0 | Пустой stdout/stderr; remote refs отсутствуют |
| `git fetch origin` | 0 | Пустой stdout/stderr; remote пуст, fetched refs отсутствуют |
| `git ls-remote --symref origin HEAD` | 0 | Пустой stdout/stderr; remote HEAD не объявлен |

Интерактивная авторизация не запускалась. Credentials, credential helpers и приватные конфиги не выводились. SSL/global Git/credential settings не изменялись.

## Состояние remote и совместимость историй

- Remote содержит ноль refs; репозиторий пуст.
- Remote default branch: отсутствует, потому что remote HEAD и refs отсутствуют.
- `origin/main`: отсутствует; `refs/remotes/origin/main` не создан.
- Другие remote branches/tags: отсутствуют.
- Remote root tree: отсутствует, поскольку нет коммитов.
- Локальный branch `main` с `UNBORN` HEAD совместим с пустым remote. Расхождений историй и пересечений с remote-файлами нет.
- Pull, merge, rebase, commit и push не выполнялись.

## Локальный Git-proof

### До

- cwd/realpath: `/Users/mac/agents_place/canvas`.
- Branch: `main`; HEAD: `UNBORN`; remote: отсутствует.
- `git status -sb`: `## No commits yet on main`, существующие untracked `.gitignore`, `.planning/`, `AGENTS.md`, `README.md`.
- Tracked diff, cached diff и diffstat пусты.
- Полный исходный untracked inventory: `.gitignore`, `AGENTS.md`, `README.md`, десять файлов audit `canvas-reuse-boundary` и шесть файлов `canvas-workspace-bootstrap`.
- `.git/info/exclude` содержал только шесть исходных comment lines; `.worktrees/` отсутствовала.

### После

- Branch остаётся `main`; HEAD остаётся `UNBORN`.
- `origin` имеет разрешённый URL; tracked/cached diff и diffstat пусты.
- Исходный untracked inventory сохранён; добавлены ровно пять planning-файлов текущего контура.
- `.worktrees/` присутствует отдельной седьмой строкой только в `.git/info/exclude`. Каталог `/Users/mac/agents_place/canvas/.worktrees` не создан.
- `/Users/mac/agents_place/canvas-worktrees/canvas-characterization-baseline` не существует.

## Документные изменения

- `AGENTS.md`: PM Observer canonical root/origin/cwd/planning/worktrees, ProcessMap donor/SOURCE boundary, owner gates, запрет вывода credentials и изменения global Git settings.
- `README.md`: название PM Observer, GitHub URL, локальная разработка, planning root и статус `workspace prepared, product not implemented`. Команды build/test/run и release claims не добавлялись.
- `.git/info/exclude`: добавлена `.worktrees/`.
- Созданы `PLAN.md`, `GITHUB_SYNC.md`, `RAG_PREFLIGHT.md`, `HANDOFF.md`, `STATE.json` только в текущем contour root.

## ProcessMap и параллельные gates

ProcessMap frontend остаётся на `feature/browser-run-contract`, HEAD `8f92f5cb1bc2b424b493c04ab8e5b885f1031727`, с прежним corp `origin`, пустым tracked diff и девятью исходными untracked `tools/browser-run/**`. Corp fetch не повторялся.

C1 остаётся `BLOCKED`, `APPROVED_BASELINE=null`; C1 tests/worktree не создавались. C2 не запускался.

## Следующий owner gate

Локальный baseline готов к отдельному явному owner approve на первый commit/push. Этот контур сам approve не открывает и не выполняет публикацию.
