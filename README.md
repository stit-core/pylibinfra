<div align="center">

# pylibinfra

### Инфраструктурные Python-киты с наблюдаемостью из коробки

Общая Python-библиотека стандарта `stit-core`: аутентификация, Postgres, NATS/JetStream, Redis, S3-хранилище, HTTP/gRPC, Telegram-боты, аудит и фоновые задачи. Каждый ресурсный кит отдаёт `dishka.Provider` (`Scope.APP`), работает асинхронно и инструментирован OpenTelemetry по умолчанию; парная библиотека для Go-сервисов — [`golibinfra`](https://github.com/stit-core/golibinfra) с теми же именами китов, переменными окружения и метриками. Репозиторий оснащён мультиагентной обвязкой (`Claude Code, Codex, Antigravity`), строгим гейтом типизации и стандартом инженерной дотошности и чистоты ресурсов.

[![License](https://img.shields.io/badge/license-Apache--2.0-2563eb)](LICENSE)
[![Часть stit](https://img.shields.io/badge/stit-открытые_шаблоны-6366f1)](https://github.com/stit-core)
[![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB)](#использование-в-проекте)
[![Observability](https://img.shields.io/badge/observability-OTel_by_default-8b5cf6)](#наблюдаемость-opentelemetry)

</div>

```python
from pylibinfra import healthkit, httpkit, pgkit, testkit
```

## Место в проекте и подключение

В стандарте `stit-core` проект живёт в единой папке `~/git/<org>/`: корень проекта `<org>/harness` (из [`harness-template`](https://github.com/stit-core/harness-template)) объединяет вложенные папки репо, проектирование до кода ведётся в `strategy/` ([`business-strategy-template`](https://github.com/stit-core/business-strategy-template)), а сквозные программы и выкатку координирует хаб `infra/` ([`project-infra-template-compose`](https://github.com/stit-core/project-infra-template-compose)). Библиотека `pylibinfra` не форкается: её подключают по тегу `vX.Y.Z` боты на базе [`telegram-bot-template`](https://github.com/stit-core/telegram-bot-template) и Python-сервисы на FastAPI/gRPC, тогда как Go-сервисы на [`go-backend-template`](https://github.com/stit-core/go-backend-template) используют парную [`golibinfra`](https://github.com/stit-core/golibinfra). Вместе с клиентскими поверхностями ([`spa-frontend-template`](https://github.com/stit-core/spa-frontend-template), [`seo-frontend-template`](https://github.com/stit-core/seo-frontend-template), [`mobile-template`](https://github.com/stit-core/mobile-template)) они образуют единый контур — см. канон [`docs/reference/ecosystem.md`](https://github.com/stit-core/project-infra-template-compose/blob/main/docs/reference/ecosystem.md), витрину [`stit-core`](https://github.com/stit-core) и живое приложение [`stit-core-app`](https://github.com/stit-core-app).

### Использование в проекте

Разработка ведётся в Gitea (`git.stit.tech/stit-core/pylibinfra`), публичное зеркало — [`github.com/stit-core/pylibinfra`](https://github.com/stit-core/pylibinfra). Внутри контура `git.stit.tech` настройте доступ по SSH-ключу (`git config --global url."git@git.stit.tech:".insteadOf "https://git.stit.tech/"`) или токену в `~/.netrc` и зафиксируйте тег в `pyproject.toml`:

```toml
[project]
dependencies = [
  "pylibinfra[tgbotkit]",  # опциональные extras: [tgbotkit], [grpckit], [testkit]
]

[dependency-groups]
dev = [
  "pylibinfra[testkit]",
]

[tool.uv.sources]
pylibinfra = { git = "https://git.stit.tech/stit-core/pylibinfra.git", rev = "vX.Y.Z" }
```

Установка и обновление: `uv lock && uv sync`. Требуется Python ≥ 3.12.

### Сборка вне контура stit (с GitHub)

Для сборки внешнего проекта без доступа к `git.stit.tech` укажите публичное зеркало GitHub в `[tool.uv.sources]` (или в локальном `uv.toml` override) и обновите окружение:

```toml
[tool.uv.sources]
pylibinfra = { git = "https://github.com/stit-core/pylibinfra.git", rev = "vX.Y.Z" }
```

```bash
uv lock && uv sync
```

## Принципы и гигиена

- **Никакой продуктовой специфики.** Доменные роли, сущности и бизнес-сценарии живут в сервис-репо.
- **Без скрытых зависимостей и `dishka-first`.** Пакеты подключаются независимо; каждый ресурсный кит отдаёт `Provider` (`Scope.APP`). Конфиг передаёт вызывающий код (`new_config()`), поэтому невалидное окружение останавливает старт с `<kit>.ConfigError` без утечки значений секретных полей.
- **Асинхронность и безопасные дефолты.** Весь ввод-вывод неблокирующий (`asyncio`: `asyncpg`, `nats-py`, `redis.asyncio`, `httpx`, `FastAPI`, `grpc.aio`, `aioboto3`), тяжёлые CPU-операции (`Argon2id`) выполняются через `asyncio.to_thread`. Таймауты обязательны на каждом исходящем вызове, повторы — только для идемпотентных операций, авторизация в `httpkit` закрыта по умолчанию, секреты маскируются в логах и текстах ошибок.
- **Инженерная дотошность и ресурсная гигиена.** Киты проверяются на живых контейнерах (`testcontainers`), со строгой типизацией (`mypy --strict`) и в граничных режимах: холодный старт, таймауты, отмена `asyncio`-задач, ретраи, конкурентные корутины и корректное освобождение пулов/соединений после `yield` провайдера без утечек тасков и тихих `WARN`/`ERROR` в логах.

### Наблюдаемость (OpenTelemetry)

Киты с вводом-выводом эмитят метрики и спаны через глобальные провайдеры (`_internal/otelkit`, scope `pylibinfra.<kit>`), а `logkit` пишет структурный лог в `stdout` и, при подключённом `telemetry`, в OTLP. Без зарегистрированного SDK инструменты работают как **no-op**. Инструменты создаются в конструкторах объектов китов, а не на уровне модулей.

Собираемый пример DI-графа приложения (проверяется тестом `tests/test_readme_example.py`):

```python
from dishka import Provider, Scope, make_async_container, provide

from pylibinfra import (
    cachekit,
    clockkit,
    healthkit,
    httpkit,
    logkit,
    natskit,
    outboxkit,
    pgkit,
    telemetry,
    timerkit,
)
from pylibinfra.outboxkit import pgstore

# Конфиги китов читает приложение: new_config() валидирует ENV и останавливает старт на ошибке.
configs = Provider(scope=Scope.APP)
configs.provide(telemetry.new_config)  # OTEL_*
configs.provide(logkit.new_config)  # LOG_*
configs.provide(httpkit.new_config)  # HTTP_*
configs.provide(pgkit.new_pool_config)  # PG_*
configs.provide(pgkit.new_migrate_runner_config)  # PG_MIGRATIONS_PATH, PG_MIGRATE_TIMEOUT
configs.provide(natskit.new_config)  # NATS_*
configs.provide(cachekit.new_config)  # REDIS_*
configs.provide(outboxkit.new_config)  # OUTBOX_*
configs.provide(pgstore.new_config)  # OUTBOX_RETENTION_MONTHS, OUTBOX_REQUIRE_TX


class AppProvider(Provider):
    """Пробы для /ready, миграции и периодические задачи приложения."""

    scope = Scope.APP

    @provide
    def migrations(self) -> pgkit.MigrationSources:
        return (pgstore.MIGRATIONS,)

    @provide
    def probes(self, db: pgkit.DB, conn: natskit.Conn, cache: cachekit.Cache) -> healthkit.Probes:
        return (pgkit.probe(db), natskit.probe(conn), cachekit.probe(cache))

    @provide
    def jobs(self, outbox: outboxkit.Outbox, store: pgstore.Store) -> timerkit.Jobs:
        return (outbox.job(), pgstore.partition_keeper_job(store))


container = make_async_container(
    configs,
    logkit.LogkitProvider(),
    telemetry.TelemetryProvider(),
    clockkit.ClockProvider(),
    httpkit.HttpProvider(),
    pgkit.PgProvider(),
    pgkit.PgMigrateProvider(),
    natskit.NatsProvider(),
    cachekit.CachekitProvider(),
    pgstore.OutboxPgstoreProvider(),
    outboxkit.OutboxProvider(),
    timerkit.TimerkitProvider(),
    AppProvider(),  # последним: перекрывает пустые дефолты Probes / Jobs / MigrationSources
)
```

На старте приложение явно резолвит `telemetry.Providers` (`await telemetry.start(container)`), `pgkit.Migrated`, `httpkit.Server` и `timerkit.Runner`, поскольку `dishka` инициализирует зависимости лениво.

Имена метрик следуют схеме `<kit_prefix>_<what>_<unit|total>` с конечными множествами значений меток (шаблон маршрута, хост, инстанс, результат). Гистограммы длительности измеряются в секундах по единым шкалам `DURATION_BUCKETS` (`0.005 … 30`) и `LONG_DURATION_BUCKETS` (`0.005 … 600`). Продуктовые метрики создаются через `bizmetric` с проверкой схемы `biz_<domain>_<event>_total|_seconds|<gauge>`:

```python
from pylibinfra.bizmetric import counter

logins = counter(meter, "auth", "login_attempts")  # → biz_auth_login_attempts_total
logins.add(1, {"result": "ok"})
```

Точный перечень метрик, меток и спанов каждого пакета ведётся в его `README.md` (или `docs/observability.md`).

### Стабильность API

Экспортируемые типы, сигнатуры функций, а также публичные конфиг-классы китов на базе `configkit.KitSettings` (их поля и `validation_alias`) входят в публичный контракт. Конфиги читают окружение строго по `validation_alias` без автоподхвата `.env`, длительности задаются в секундах (`float`), размеры — в байтах (`int`), секреты — через `SecretStr`. Полный список переменных описан в документации каждого кита и автоматически сверяется с кодом командой `make envdoc-check`.

## Киты

У каждого кита рядом с кодом лежит собственный `README.md` (`src/pylibinfra/<kit>/README.md`), а у крупных пакетов (`authnkit`, `grpckit`, `httpkit`, `natskit`, `outboxkit`, `pgkit`, `tgbotkit`) — каталог `docs/`. Таблица ниже служит компактным индексом всех пакетов.

| Пакет | Ответственность |
|---|---|
| [`pgkit`](src/pylibinfra/pgkit/) | Пул `asyncpg` с сессионными таймаутами, `Transactor` на `contextvars`, миграции `yoyo` под advisory-lock, опциональная read-replica и health-пробы. |
| [`storagekit`](src/pylibinfra/storagekit/) | S3/MinIO-хранилище поверх `aioboto3`: `Storage`, `Presigner`, `URLBuilder`, multipart-загрузка, `MemoryStorage` и health-проба. |
| [`httpkit`](src/pylibinfra/httpkit/) | HTTP-сервер на FastAPI/uvicorn: цепочка защитных и телеметрических middleware, `/health` и `/ready`, идемпотентность и контракт ошибок `APIError`. |
| [`grpckit`](src/pylibinfra/grpckit/) | `grpc.aio`-сервер (TCP и UDS) с цепочкой интерсепторов (request-id, access-log, RED-метрики, recovery, auth) и `grpc.health.v1` по пробам `healthkit` (extra `[grpckit]`). |
| [`natskit`](src/pylibinfra/natskit/) | Pub/sub поверх NATS Core и JetStream: дедупликация, durable-подписки, ретраи с backoff, DLQ, backpressure и graceful drain. |
| [`httpclient`](src/pylibinfra/httpclient/) | Исходящий HTTP-клиент поверх `httpx`: повторы идемпотентных запросов с учётом `Retry-After`, circuit breaker на хост, безопасные редиректы, чтение SSE и типизированный `ApiClient`. |
| [`cachekit`](src/pylibinfra/cachekit/) | Клиент Redis ≥ 7.0 поверх `redis.asyncio` (`Cache`, JSON-хелперы, теги, `IdempotencyStore` для `httpkit`) и совместимый по контракту `MemoryCache`. |
| [`healthkit`](src/pylibinfra/healthkit/) | Именованные пробы готовности `Probe(name, check)` и DI-кортеж `healthkit.Probes` для `/ready` в `httpkit` и health-loop в `grpckit`. |
| [`flagkit`](src/pylibinfra/flagkit/) | Строгий разбор feature-флагов из `FEATURE_FLAGS` с fail-fast валидацией на старте. |
| [`timerkit`](src/pylibinfra/timerkit/) | Периодические фоновые задачи на `asyncio` (`Job`, кортеж `Jobs`, `Runner`) с джиттером, таймаутами, метриками и ожиданием завершения при остановке. |
| [`telemetry`](src/pylibinfra/telemetry/) | Opt-in инициализация OTel SDK: провайдеры, OTLP HTTP-экспортёры и системные метрики процесса; без него инструментация китов работает в режиме no-op. |
| [`logkit`](src/pylibinfra/logkit/) | Структурный логгер (JSON/text в `stdout` + OTel Logs sink) с маскированием PII/секретов, `request_id`/`trace_id` из контекста и перехватом стандартного `logging`. |
| [`authnkit`](src/pylibinfra/authnkit/) | Примитивы аутентификации и авторизации: Argon2id (`Hasher`), HS256 JWT, TOTP с защитой от повтора кода и реестр RBAC. |
| [`bizmetric`](src/pylibinfra/bizmetric/) | Конструкторы бизнес-метрик (`counter`, `histogram`, `gauge`, `up_down_counter`), принудительно проверяющие конвенцию имён `biz_<domain>_<event>_*`. |
| [`outboxkit`](src/pylibinfra/outboxkit/) | Transactional outbox поверх Postgres и JetStream: режимы `batch` и `ordered`, управление партициями и сроком хранения, backoff, перевод сбойных сообщений в `dead` и `revive_dead`. |
| [`auditkit`](src/pylibinfra/auditkit/) | Append-only журнал аудита (`Entry`/`Logger`) с валидацией полей, записью в текущей транзакции из `contextvars` и защитой от модификации строк. |
| [`bruteforcekit`](src/pylibinfra/bruteforcekit/) | Защита от перебора по паре `(subject, IP)`: атомарный учёт попыток, расчёт блокировки `LockState` и периодическая очистка старых записей. |
| [`clockkit`](src/pylibinfra/clockkit/) | Интерфейс часов `Clock` (`now`, `since`, `sleep`) и детерминированные фейки (`Fixed`, `Tickable`) для тестирования логики, зависящей от времени. |
| [`idkit`](src/pylibinfra/idkit/) | Генерация монотонно возрастающих идентификаторов UUID v7 (`new_v7`) и проверка канонического формата (`validate`, `is_v7`). |
| [`config`](src/pylibinfra/config/) | Композиция источников переменных окружения поверх `pydantic-settings` для корневого конфига приложения со сводной ошибкой `ConfigError` без утечки секретов. |
| [`tgbotkit`](src/pylibinfra/tgbotkit/) | Bootstrap Telegram-ботов на `aiogram`: дедупликация и троттлинг апдейтов, лимитер исходящих вызовов, режимы polling и webhook, i18n, уведомления, платежи и WebApp `initData` (extra `[tgbotkit]`). |
| [`testkit`](src/pylibinfra/testkit/) | Окружения `testcontainers` (`start_postgres`, `start_nats`, `start_redis`, `start_minio`) и тестовые сабпакеты `audittest`, `authntest`, `bottest`, `bruteforcetest`, `grpctest`, `handlertest`, `logtest`, `natstest`, `outboxtest`, `pgtest`, `storagetest` (extra `[testkit]`). |

Внутренние служебные модули `pylibinfra._internal` (`otelkit` — обёртки OTel и шкалы бакетов, `requestid` — общий `contextvar` идентификатора запроса, `configkit` — база `KitSettings` и `ConfigError`) наружу не экспортируются.

## Конфигурация и многохостовые подключения

Каждый кит читает адрес своей зависимости из собственной переменной окружения: разное значение означает отдельный хост, поэтому Postgres, NATS, Redis и объектное хранилище разносятся по серверам без правки кода (топологию и отказоустойчивость ведёт хаб `<org>/infra`). Полноту таблицы и соответствие переменным в коде всех китов проверяет `make envdoc-check`.

### Инфраструктура

| Env | Кит | Дефолт | Назначение |
|---|---|---|---|
| `PG_DSN` | `pgkit` | — (обязателен) | Основной Postgres; таймаут стартового подключения — `PG_CONNECT_TIMEOUT` (`10`) |
| `PG_REPLICA_DSN` | `pgkit` | — (опц.) | Read-replica Postgres (`ReadWriteDB`); пусто — реплика не используется |
| `NATS_URL` | `natskit` | `nats://localhost:4222` | NATS / JetStream; учётные данные в URL маскируются в логах |
| `REDIS_URL` | `cachekit` | `redis://localhost:6379/0` | Redis ≥ 7.0 (кэш и идемпотентность); проверку версии снимает `REDIS_SKIP_VERSION_CHECK=true` |
| `STORAGE_S3_ENDPOINT` | `storagekit` | — (обязателен) | S3 / MinIO: `host[:port]` или `scheme://host[:port]` |
| `STORAGE_PUBLIC_BASE_URL` | `storagekit` | — (опц.) | Базовый URL публичных ссылок (CDN или хост бакета); пусто — относительный `/<bucket>/<key>` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `telemetry` | `http://localhost:4318` | OTLP HTTP-коллектор (`/v1/{traces,metrics,logs}`); токен — `OTEL_TOKEN` |
| `OTEL_SDK_DISABLED` | `telemetry` | `false` | Выключатель OTel SDK: `true` переводит провайдеры в no-op без запуска экспортёров |

### Адреса самого сервиса

| Env | Кит | Дефолт | Назначение |
|---|---|---|---|
| `HTTP_ADDR` | `httpkit` | `:8080` | Адрес HTTP-сервера (`:0` — свободный порт ОС, `Server.addr()`) |
| `GRPC_ADDR` | `grpckit` | `:9090` | Адрес gRPC-сервера (`:0` — свободный порт ОС) |
| `GRPC_UDS_PATH` | `grpckit` | — (опц.) | Дополнительный Unix-сокет для локальных межпроцессных вызовов |

### Внешние API и интеграции

| Env | Кит | Дефолт | Назначение |
|---|---|---|---|
| `HTTPCLIENT_BASE_URL` | `httpclient` | — (опц.) | Базовый URL upstream-сервиса по умолчанию; именованные бэкенды — `HTTPCLIENT_BACKENDS` |
| `BOT_WEBHOOK_BASE_URL` | `tgbotkit` | — (обязателен в webhook-режиме) | Публичный `https`-адрес самого бота для регистрации вебхука |

У `outboxkit` собственного эндпоинта нет: таблица outbox разделяет базу `PG_DSN`, чтобы события записывались атомарно в одной транзакции с доменными данными.

## Команды, гейты и релиз

```bash
make sync         # установить зависимости и dev-инструменты (uv sync --frozen)
make hooks        # включить git-хуки .githooks (pre-push запускает make check)
make check        # fmt-check + lint (ruff) + typecheck (mypy --strict) + unit-тесты + envdoc-check + plan-check
make test-full    # полный прогон с интеграционными тестами на testcontainers (Postgres/NATS/Redis/MinIO; нужен Docker)
make gate-clean   # прогон make check в чистом worktree от HEAD (перед релизом)
```

Дополнительные цели вне основного гейта: `make coverage` (покрытие полного прогона) и `make vuln` (`pip-audit --strict` по графу зависимостей, требует сети).

### Локальная разработка

При одновременной отладке кита и сервиса в соседней рабочей копии используйте локальное editable-подключение (не коммитить; перед слиянием убрать и поднять ревизию по тегу):

```bash
uv add --editable ../pylibinfra
```

### Версионирование

Версия синхронно фиксируется полем `version` в `pyproject.toml` и аннотированным git-тегом `vX.Y.Z`:
- **minor** — новая функциональность и breaking-изменения (пока библиотека развивается синхронно с потребителями внутри `stit-core`, несовместимые правки выходят в minor-релизе с `!` в коммите и пошаговой миграцией в секции `Breaking` аннотации тега);
- **patch** — исправления без смены публичных сигнатур, дефолтов, имён метрик и `validation_alias`;
- **major** — зарезервирована на случай раздельного цикла обновлений с потребителями.

Выпуск версии ведёт скилл `/release` (`make gate-clean` → обновление `version` в `pyproject.toml` и `uv lock` → аннотированный тег с секциями `Breaking`, `Поведение`, `Изменения`, `Гейт` → `git push`), после чего потребители поднимают `rev` в `[tool.uv.sources]` и выполняют `uv lock && uv sync`.

Лицензия — **Apache-2.0** (см. [`LICENSE`](LICENSE)). Вопросы по стандарту и шаблонам — [витрина `stit-core`](https://github.com/stit-core) и Telegram [`@gommgo`](https://t.me/gommgo).
