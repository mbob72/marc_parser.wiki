# Эксплуатация асинхронного сервиса

[Полная Docker-инструкция](https://github.com/mbob72/marc_parser/blob/main/docs/Docker.md)
содержит сценарий запуска и end-to-end проверки. Здесь описана
эксплуатационная модель.

## Состав Compose

| Сервис | Роль | Порт с хоста |
| --- | --- | --- |
| `api` | HTTP API | `3000` |
| `worker` | Consumer и конвертация | — |
| `postgres` | Состояние jobs | — |
| `rabbitmq` | Основная и dead-letter queues | Management `15672` |
| `minio` | Входы и результаты | S3 `9000`, Console `9001` |

```bash
docker compose up --build -d
docker compose ps
```

## Конфигурация

Все значения читаются в
[`service-config.ts`](https://github.com/mbob72/marc_parser/blob/main/src/service-config.ts).

| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `HOST` | `0.0.0.0` | Адрес API |
| `PORT` | `3000` | Порт API |
| `DATABASE_URL` | локальный PostgreSQL | Connection string |
| `RABBITMQ_URL` | локальный RabbitMQ | AMQP URL |
| `RABBITMQ_QUEUE` | `marc.convert` | Основная queue |
| `WORKER_CONCURRENCY` | `2` | Prefetch и concurrency worker |
| `JOB_MAX_ATTEMPTS` | `3` | Максимум попыток |
| `MINIO_ENDPOINT` | `localhost` | Storage host |
| `MINIO_PORT` | `9000` | Storage port |
| `MINIO_USE_SSL` | `false` | TLS для storage |
| `MINIO_ACCESS_KEY` | `marc` | Access key |
| `MINIO_SECRET_KEY` | `marc-secret` | Secret key |
| `MINIO_BUCKET` | `marc-jobs` | Bucket |
| `MAX_UPLOAD_BYTES` | `5368709120` | Лимит загрузки |

Числовые значения должны быть положительными целыми. `MINIO_USE_SSL`
принимает только `true` или `false`.

## Масштабирование

Вертикальная настройка — `WORKER_CONCURRENCY`. Горизонтальное масштабирование:

```bash
docker compose up -d --scale worker=4
```

RabbitMQ распределяет deliveries между consumers. При выборе concurrency нужно
учитывать CPU и temp disk: каждое активное задание хранит локальные копии входа
и выхода.

## Диагностика

1. `GET /health` проверяет API и PostgreSQL.
2. `GET /jobs/<id>` показывает статус и последнюю ошибку.
3. RabbitMQ показывает ready, unacknowledged и dead-letter messages.
4. MinIO подтверждает наличие `inputs/...` и `outputs/...`.
5. `docker compose logs api worker` показывает process errors.

```bash
docker compose logs --tail=100 api worker
docker compose exec -T rabbitmq \
  rabbitmqctl list_queues name messages_ready messages_unacknowledged
docker compose exec -T postgres \
  psql -U marc -d marc_parser -c \
  "SELECT id, status, direction, input_format, error, updated_at FROM conversion_jobs ORDER BY updated_at DESC LIMIT 20;"
```

| Симптом | Где смотреть | Типичная причина |
| --- | --- | --- |
| API unhealthy | API logs, PostgreSQL | Неверный URL или БД не готова |
| Job долго `queued` | Worker logs, ready queue | Нет consumer |
| Job долго `processing` | Worker logs, unacked, disk | Большой файл или I/O/temp space |
| Job снова `queued` с error | Worker logs | Промежуточная попытка завершилась ошибкой |
| Job `failed` | `error`, dead-letter queue | Исчерпаны попытки или не опубликована первая |
| Result отвечает `409` | Job status | Job ещё не `completed` |

## Production checklist

- credentials передаются через secrets, не из Compose defaults;
- API стоит за TLS и аутентификацией;
- PostgreSQL, MinIO и RabbitMQ Management не опубликованы в интернет;
- настроены network policies, backup и retention;
- мониторятся queue depth, failed jobs, latency, temp disk и bucket size;
- определены TTL для входов, результатов и jobs;
- retries получают backoff, poison messages — отдельную процедуру;
- схема БД управляется версионируемыми миграциями;
- graceful shutdown проверен под нагрузкой.
