# API и модель заданий

Базовый локальный адрес: `http://localhost:3000`. Реализация находится в
[`src/api.ts`](https://github.com/mbob72/marc_parser/blob/main/src/api.ts).

## Endpoints

### `GET /health`

Проверяет PostgreSQL запросом `SELECT 1` и при успехе возвращает:

```json
{ "status": "ok" }
```

Проверка не включает RabbitMQ и MinIO.

### `POST /jobs`

Принимает `multipart/form-data`:

| Поле | Обязательность | Значение |
| --- | --- | --- |
| `file` | Да, ровно одно | MARC-файл |
| `encoding` | Нет | Кодировка `TextDecoder`, по умолчанию `utf-8` |

Ограничения: один файл, до 10 полей, до 11 частей, размер до
`MAX_UPLOAD_BYTES`.

Успешный ответ `202`:

```json
{
  "jobId": "59d9dbe3-9179-47a3-ac79-66e46458b8f8",
  "status": "queued",
  "filename": "records.mrc",
  "encoding": "utf-8",
  "inputBytes": 12345,
  "summary": null,
  "error": null,
  "createdAt": "2026-08-21T10:00:00.000Z",
  "updatedAt": "2026-08-21T10:00:00.000Z"
}
```

- `400` — нет файла, файлов больше одного, неверное поле или кодировка;
- `413` — превышен лимит загрузки;
- `503` — job создан, но первая публикация в RabbitMQ не удалась; статус
  становится `failed`;
- `500` — внутренняя ошибка с нейтральным публичным сообщением.

### `GET /jobs/:jobId`

Возвращает публичное представление job; для `completed` добавляет `resultUrl`.
Ответы: `400` для неверного UUID, `404` для отсутствующего job, иначе `200`.

### `GET /jobs/:jobId/result`

Потоково отдаёт результат из MinIO с JSON content type и безопасным именем в
`Content-Disposition`. Возвращает `409`, пока job не `completed`.

## Жизненный цикл job

```mermaid
stateDiagram-v2
    [*] --> queued: POST /jobs
    queued --> processing: worker получил сообщение
    processing --> completed: JSON и summary сохранены
    processing --> queued: ошибка, остались попытки
    processing --> failed: попытки исчерпаны
    queued --> failed: publish первой попытки не удался
```

Статусы определены в
[`job.ts`](https://github.com/mbob72/marc_parser/blob/main/src/job.ts).
PostgreSQL хранит идентификатор, статус, метаданные входа, ключи MinIO,
JSONB-summary, последнюю ошибку и timestamps.

## Статистика результата

| Поле | Значение |
| --- | --- |
| `recordsProcessed` | Всего обработанных записей |
| `validRecords` | Записи без ошибок validation и parsing |
| `recordsWithValidationErrors` | Разобранные записи с нарушениями |
| `recordsWithParsingErrors` | Записи, заменённые целиком |
| `validationErrors` | Общее число validation violations |
| `inputBytes` | Сумма длин обработанных записей |
| `durationMilliseconds` | Время работы converter |

Локальный `outputPath` в БД не сохраняется.

## Queue contract

```json
{
  "jobId": "59d9dbe3-9179-47a3-ac79-66e46458b8f8",
  "attempt": 1
}
```

Файл не проходит через RabbitMQ. Worker получает метаданные по `jobId` из
PostgreSQL и вход из MinIO. Messages persistent, queue durable, publisher ждёт
confirm, consumer использует manual ack.

## Объекты MinIO

| Key | Содержимое |
| --- | --- |
| `inputs/<jobId>.mrc` | Исходная загрузка |
| `outputs/<jobId>.json` | Готовый результат |

Имя скачиваемого файла строится из basename исходного имени, расширение
заменяется на `.json`, а CR, LF и кавычки — на `_`.
