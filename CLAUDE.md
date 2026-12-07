# pylibinfra — гайд для агентов

Набор инфраструктурных Python-библиотек («китов») для сервисов `stit-core`: наблюдаемость,
аутентификация, Postgres, NATS/JetStream, Redis, объектное хранилище, аудит, HTTP/gRPC
и Telegram-боты. Структурный аналог `golibinfra` для Python-стека: те же имена китов,
те же переменные окружения и метрики. Не сервис и не стек — пакет, который
бизнес-репозитории подключают из git по тегу (`[tool.uv.sources]`, `rev = "vX.Y.Z"`).

Этот файл (`CLAUDE.md`, симлинк `AGENTS.md`) — **ядро (always-on) + роутер** для агентов
(`Claude Code, Codex, Antigravity`). Документация для людей — корневой `README.md` и
`README.md` каждого кита рядом с кодом (`src/pylibinfra/<kit>/README.md`, у крупных китов —
`docs/`). Контекстные правила — `.claude/rules/` (`.agents/rules/`). Скиллы —
`.claude/skills/` (`.agents/skills/`). Планы — `.claude/plans/` (скилл `/plan`).

## Место в проекте

В стандарте `stit-core` проект живёт в единой папке `~/git/<org>/` (корень проекта из
`harness-template`, проектирование до кода в `strategy/`, программы и выкатка через хаб
`infra/`). Рядом с форкаемыми шаблонами развиваются две общие библиотеки — `golibinfra` (Go)
и парная `pylibinfra` (Python). `pylibinfra` не форкается: `telegram-bot-template`, его
форки `<org>/<bot>` и Python-сервисы тянут пакет из git по тегу. Отсюда уходит только
релизный тег (`/release`): обновление ревизии и миграцию по аннотации тега делает
потребитель своей обвязкой, выкатку образа через хаб — `<org>/infra` (`make bump`).

Сюда приходят сопровождать библиотеку напрямую или переносить переиспользуемый
инфраструктурный примитив из сервис-репо (например, по `/infra-handoff` из бота). Гейт
репозитория — `make check`. Канон экосистемы — `docs/reference/ecosystem.md` в
`project-infra-template-compose`.

## Маршрут задачи

Маршрут определяется первой подходящей строкой сверху.

| Задача | Маршрут | Пример |
|---|---|---|
| Упало или баг | регрессионный тест, воспроизводящий дефект → фикс до первопричины одним коммитом | красный `make check`, утечка таска, дефолт не по доке |
| Больше одного коммита; breaking для потребителя (сигнатуры, поля и `validation_alias`, дефолты, имена метрик); миграция кита; фаза программы из хаба | `/plan` — план в `.claude/plans/` (бэклог — `backlog.md`), шаги идут по этой же таблице | смена сигнатуры `Server`; новая колонка в `outbox` |
| Новый кит | `/add-kit` — scaffold по конвенциям: `dishka.Provider`, `KitSettings`, наблюдаемость, health-проба, тесты, сабпакет `testkit`, `README.md` кита, строка в корневом `README.md` | «нужен переиспользуемый кит для X» |
| Выпуск версии | `/release` — `make gate-clean` → bump `version` в `pyproject.toml` и `uv lock` → аннотированный тег с release notes → `push` → инструкция потребителю | «релизим vX.Y.Z» |
| Точечная правка существующего кита в один коммит | напрямую; меняется поведение — сначала тест | опция конструктора, уточнение `README.md` кита |

## Команды и гейт

```bash
make check        # fmt-check + lint (ruff) + typecheck (mypy strict) + unit-тесты + envdoc-check + plan-check
make test-full    # + testcontainers (Postgres/NATS/Redis/MinIO), нужен Docker
make gate-clean   # make check в чистом worktree от HEAD — перед тегом
make hooks        # core.hooksPath=.githooks: pre-push гоняет make check
make coverage     # покрытие полного прогона; отдельно есть make vuln (pip-audit, нужна сеть)
```

Зелёный `make check` обязателен перед заявлением о готовности. Перед выпуском тега
запускаются `make gate-clean` (проверяет зафиксированное в git состояние без локальных
неотслеживаемых файлов) и, для китов с внешним вводом-выводом, `make test-full` (нужен Docker).

## Карта пакетов

Полный индекс — `README.md § Киты`; единый источник истины по каждому киту — его
собственный `src/pylibinfra/<kit>/README.md` (и `docs/` у крупных китов). Кратко:

- **Фундамент:** `logkit` (`Logger` + PII-redact + `trace_id`/`request_id`, JSON/text в
  `stdout` + OTel Logs sink), `telemetry` (opt-in OTel bootstrap: провайдеры +
  OTLP-экспортёры; требует в контейнере `logkit.Config`), `config` (композиция источников
  App-конфига), `clockkit` (`now`/`since`/`sleep` + фейки), `timerkit` (периодические
  задачи, кортеж `timerkit.Jobs`), `flagkit`, `idkit` (UUID v7 + `validate`/`is_v7`),
  `bizmetric` (конвенция `biz_*`), `healthkit` (`Probe(name, check)` + `with_timeout`,
  кортеж `healthkit.Probes`).
- **Транспорт:** `httpkit` (FastAPI/uvicorn + цепочка middleware), `httpclient` (`httpx` +
  повторы + circuit breaker на хост + безопасные редиректы + SSE + `ApiClient`), `grpckit`
  (`grpc.aio`-сервер; extra `[grpckit]`), `tgbotkit` (`aiogram`-bootstrap; extra `[tgbotkit]`).
- **Данные и шина:** `pgkit` (`asyncpg` pool + миграции `yoyo` с версией на источник +
  `Transactor`), `natskit` (NATS/JetStream), `outboxkit` (transactional outbox), `cachekit`
  (Redis ≥ 7.0 + `IdempotencyStore`), `storagekit` (S3/MinIO через `aioboto3`), `auditkit`,
  `bruteforcekit`.
- **Аутентификация:** `authnkit` (Argon2id, HS256 JWT, TOTP, RBAC).
- **Тесты:** `testkit` (`testcontainers`: `start_postgres`, `start_nats`, `start_redis`,
  `start_minio`, `require_docker`; extra `[testkit]`) + сабпакеты `testkit/<name>test`
  (`audittest`, `authntest`, `bottest`, `bruteforcetest`, `grpctest`, `handlertest`,
  `logtest`, `natstest`, `outboxtest`, `pgtest`, `storagetest`).
- **Служебное:** `_internal/otelkit` (scope `pylibinfra.<kit>`, версия инструментации,
  `meter`/`tracer`, шкалы `DURATION_BUCKETS` и `LONG_DURATION_BUCKETS`,
  `duration_histogram`), `_internal/requestid` (`contextvar` идентификатора запроса),
  `_internal/configkit` (`KitSettings`, `settings_config`, `ConfigError`, `build`). Наружу
  не экспортируются.

## Инварианты наблюдаемости

Киты эмитят метрики и спаны через глобальные провайдеры (`otelkit.meter`/`otelkit.tracer`);
без зарегистрированного SDK сигналы работают как no-op (см. `README.md § Принципы и гигиена`).

- Имена метрик — `<kit_prefix>_<what>_<unit|total>`, метки — конечные множества (шаблон маршрута, а не путь; хост, а не URL).
- Инструменты создаются в конструкторах объектов китов, а не на уровне модулей.
- **`biz_<domain>_<event>_total|_seconds|<gauge>`** — единственная схема бизнес-метрик, принудительно проверяемая функциями `bizmetric` (исключение при нарушении).
- Гистограммы длительности — в секундах через `otelkit.duration_histogram` (`DURATION_BUCKETS`, для многоминутных операций — `long=True` / `LONG_DURATION_BUCKETS`). Своих границ киты не заводят.
- Health-пробы — `healthkit.Probe` из фабрики `<kit>.probe(...)`; потребитель собирает их в кортеж `healthkit.Probes` для `/ready` в `httpkit` и health-loop в `grpckit`.
- DI-группы (аналог `fx` value-groups) — типизированные кортежи `<kit>.<Things>` (`healthkit.Probes`, `timerkit.Jobs`, `pgkit.MigrationSources`, `grpckit.Services`), которые собирает `AppProvider` потребителя.

## Стиль и конвенции кода

- **`ruff format` + `ruff check`** (`pyproject.toml`), **`mypy --strict`**, полная типизация и маркер `py.typed`.
- **`dishka-first` и без дефолтов для чужих типов.** Каждый ресурсный кит отдаёт `<Kit>Provider` (`Scope.APP`) с async-generator `@provide` (fail-fast старт до `yield`, закрытие после). Провайдер кита не регистрирует дефолтов для общих чужих типов (`logkit.Logger`, `clockkit.Clock` принадлежат `LogkitProvider` и `ClockProvider`). Свои опциональные точки расширения кит выражает кортежами или `Optional*`-ключами, которые `AppProvider` перекрывает последним в `make_async_container`.
- **Конфиг передаёт вызывающий код.** `Provider` не читает ENV сам — потребитель регистрирует `<kit>.new_config()`. Все конфиги наследуют `configkit.KitSettings` (ENV читается строго по `validation_alias`, без `.env`), кросс-полевые инварианты — в `@model_validator`, ошибки переводятся в `<kit>.ConfigError` без значений секретных полей. Zero-value `Config` либо безопасен, либо отвергается валидацией.
- **Поля и `validation_alias` — часть публичного API.** Длительности задаются в секундах (`float`), размеры — в байтах (`int`), секреты — `SecretStr`.
- **Документация и язык.** Однострочный русский docstring обязателен на каждом публичном модуле, классе, функции и методе (`ruff D100–D106`); комментарии внутри функций — только короткие пояснения WHY (`.claude/rules/comments.md`). Тексты ошибок и логов — на английском с префиксом кита (`"pgkit: …"`, `"outboxkit/pgstore: …"`).
- **`async-first` и минимум зависимостей.** Весь ввод-вывод — `asyncio`, тяжёлые CPU-операции — `asyncio.to_thread`, проброс контекста — `contextvars`, каждый исходящий вызов — с таймаутом. Любая новая зависимость в `pyproject.toml` предварительно согласуется с владельцем.

## Дотошность и гигиена

- **Глубокое многошаговое мышление до действий:** краткость относится только к ответам человеку, никогда — к внутреннему размышлению (`thinking`); перед планом, правкой провайдера и тестами прокручивать систему целиком, альтернативы, контрпримеры, гонки корутин и крайние случаи до полной непротиворечивости.
- **Верификация реального поведения и граничных режимов:** не останавливаться на первой правдоподобной гипотезе или формально зелёном `mypy`. Проверять киты на живых контейнерах (`testcontainers`) и в граничных режимах: холодный старт и битый конфиг, таймауты и отмена корутин (`asyncio.CancelledError`), повторы и идемпотентность, конкурентные корутины, корректное закрытие ресурсов после `yield` провайдера.
- **Сверка сквозь слои до первопричины:** при расхождении или падении сверять контракт сквозь весь контур (код кита и паритет с `golibinfra` ↔ SQL-миграции ↔ `validation_alias` и дефолты ↔ документация кита и корневая таблица ↔ тесты потребителя), устраняя первопричину, а не симптом.
- **Чистая архитектура без хвостов:** не оставлять мёртвый код, лишние обёртки, устаревшие поля и выполненные пункты планов/бэклога — при замене решения старый код и хвосты удаляются тем же коммитом; ручные правки в обход Git и гейта запрещены.
- **Чистота логов и уборка ресурсов:** проверять тестовые и фоновые прогоны на отсутствие тихих `WARN`/`ERROR`, лишних ретраев, утечек `asyncio.Task` и незакрытых соединений/пулов; гарантированно убирать за собой временные файлы, контейнеры и отработанные `git worktree` (в том числе при ошибке).

## Git-процесс

- **Conventional Commits:** `feat|fix|refactor|docs|test|chore` в формате `<type>(<scope>)?: <subject>` (subject ≤ 72 символов, breaking — `!` вместе с футером `BREAKING CHANGE:`).
- **Версионирование:** линейная история; версия синхронно фиксируется полем `version` в `pyproject.toml` (и `uv.lock`) и аннотированным тегом `vX.Y.Z` (секции `Breaking`, `Поведение`, `Изменения`, `Гейт`). Внутри `v1` breaking-изменения выходят в minor-релизе; patch содержит только обратно совместимые исправления.
- Коммит и `push` выполняются только по явному поручению пользователя; `pre-push` (`.githooks`) прогоняет `make check`.

## Границы

### Делать всегда
- Перед сдачей задачи — зелёный `make check`; перед тегом — `make gate-clean` (и `make test-full` при наличии Docker).
- Новый кит заводить через `/add-kit` с собственным `README.md`, строкой в `README.md § Киты` и записью в карте пакетов.
- При изменении конфигов, метрик или атрибутов спанов обновлять документацию кита и корневую таблицу `README.md § Конфигурация и многохостовые подключения` (`make envdoc-check`).
- Каждый багфикс сопровождать регрессионным тестом, а каждый `Provider` — тестом сборки контейнера `dishka`.

### Сначала спросить пользователя
- Изменение конвенции бизнес-метрик (`bizmetric`, `biz_*`).
- Добавление новой зависимости или extra в `pyproject.toml`.
- Удаление кита или изменение его публичных границ.
- Любая правка, ослабляющая гейт (`Makefile`, `pyproject.toml`, `scripts/`, `.githooks/`, `.claude/settings.json`).

### Не делать
- Тег `:latest` у образов контейнеров в примерах и тестах.
- Вызовы `print()` или `logging.getLogger()` напрямую в коде китов в обход `logkit.Logger`.
- Продуктовую бизнес-логику конкретного сервиса внутри общей библиотеки.
- Вызовы клиентов без таймаута, а также прямые `datetime.now()` / `asyncio.sleep()` там, где время контролируется через `clockkit.Clock`.
- Обход git-хуков и гейта (`--no-verify`, подмена `core.hooksPath`, правка хуков).

## Forward-only

Все тексты и комментарии в репозитории описывают только актуальное устройство без конструкций «было/стало» и исторических ремарок (`.claude/rules/forward-only.md`). История живёт в `git log` и аннотациях релизных тегов.
