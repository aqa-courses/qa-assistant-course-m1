# Курс в GitLab и Jira

Курс построен на GitHub: Actions, Issues, PR, вебхуки и GitHub MCP. Если у вас в компании GitLab CI и Jira, устройство ассистента остаётся тем же. Меняются адреса API, формат событий и пара особенностей платформы. Таблицы ниже показывают, что на что заменить. Они составлены по документации GitLab и Jira: вживую курс на них мы не запускали, поэтому сверяйтесь с документацией своей версии.

## Где что меняется

| Модуль | В курсе (GitHub) | В GitLab |
|---|---|---|
| 1 | `GET /repos/{repo}/actions/runs?status=failure` | `GET /projects/:id/pipelines?status=failed` |
| 1 | `GET /repos/{repo}/actions/runs/{run_id}/jobs` | `GET /projects/:id/pipelines/:pipeline_id/jobs` |
| 1 | лог задания (job) `GET /repos/{repo}/actions/jobs/{job_id}/logs`, ошибка в строке `##[error]` | `GET /projects/:id/jobs/:job_id/trace`; разметки `##[error]` нет, лог делится строками `section_start` и `section_end` |
| 1 | файл `GET /repos/{repo}/contents/{path}?ref=` | `GET /projects/:id/repository/files/:file_path/raw?ref=`, путь передаётся в URL-кодировке |
| 1 | заголовок `Authorization: Bearer <токен>` | `PRIVATE-TOKEN: <токен>` или `Authorization: Bearer <токен>`; `:id` это номер проекта или путь `group%2Fproject` |
| 2 | Issues: поиск и создание | `GET /projects/:id/issues?search=` и `POST /projects/:id/issues`; задачи в Jira описаны ниже |
| 3 | GitHub MCP только для чтения, запасной REST | у новых версий GitLab есть свой MCP-сервер; включён ли он и что отдаёт, смотрите в документации вашей версии. Запасной путь через REST из модуля 3 работает в любом случае |
| 4 | ветка через `git/refs`, файлы по одному через Contents API, PR в `work` | один коммит с несколькими файлами: `POST /projects/:id/repository/commits` с `branch`, `start_branch` и списком `actions`; merge request: `POST /projects/:id/merge_requests`; черновик помечается префиксом `Draft:` в заголовке |
| 5 | вебхук `workflow_run`, подпись HMAC в `X-Hub-Signature-256` | событие Pipeline Hook (`X-Gitlab-Event`), статус в `object_attributes.status`; секрет приходит как есть в `X-Gitlab-Token`, сравнивайте его через `hmac.compare_digest`. Подписи тела нет, поэтому секрет защищает слабее: не раскрывайте адрес вебхука |
| 5 | комментарий к PR или коммиту | `POST /projects/:id/merge_requests/:iid/notes` или `POST /projects/:id/repository/commits/:sha/comments` |
| 5 | артефакт `e2e-results` | `GET /projects/:id/jobs/:job_id/artifacts` отдаёт zip-архив артефактов задания |
| 6 | событие `issues`, комментарий к Issue | Issue Hook, `POST /projects/:id/issues/:iid/notes` |
| 6 | постраничное чтение через `page` и `per_page` | те же параметры; номер следующей страницы в заголовке `x-next-page` |
| 8 | вход через GitHub OAuth | OAuth-приложение GitLab: `/oauth/authorize`, `/oauth/token`, логин из `GET /api/v4/user`, область (scope) `read_user` |
| 9 | `safe_markdown` против картинок и упоминаний | то же самое: GitLab тоже показывает картинки из markdown и уведомляет по `@логину` |

При превышении лимита запросов GitLab отвечает кодом 429. Права токена задаются областями (scopes): для чтения хватит `read_api`, для задач, комментариев и merge request нужен `api`.

> **В продакшене иначе.** Область `api` нужна для записи, но с ней токен получает полный доступ к API на чтение и запись во всех группах и проектах, доступных его владельцу. Разделите права: агентам, которые только читают (модули 1, 3, 5 и 6), отдайте токен с `read_api`, а запись (задачи, комментарии, merge request) делайте отдельным токеном с `api`, выпущенным на один проект с минимальной ролью (project access token, если он есть на вашем тарифе). Область `write_repository` открывает только git по HTTP: коммит через API из модуля 4 (`POST /projects/:id/repository/commits`) с ней не сделать, для него нужна `api`.

## Задачи в Jira

`issues_agent` из модуля 2 и `file_bug_from_draft` из модуля 5 заводят задачи в Issues. Для Jira меняются три вызова:

| Что | Jira Cloud |
|---|---|
| поиск похожих задач | поиск по JQL: `GET /rest/api/3/search/jql?jql=...` |
| создание задачи | `POST /rest/api/3/issue`, поля `project`, `issuetype`, `summary`, `description` |
| комментарий | `POST /rest/api/3/issue/{key}/comment` |

У Jira Server и Data Center адреса начинаются с `/rest/api/2/`. Описание задачи в Jira Cloud передаётся в Atlassian Document Format. Простой markdown туда не подходит. Подтверждение человека (`require_confirmation`) переносится как есть: оно живёт в ADK, и Jira о нём не знает.
