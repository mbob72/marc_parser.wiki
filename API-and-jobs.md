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
| `file` | Да, ровно одно | ISO 2709, Aleph sequential или маркированный NDJSON |
| `encoding` | Нет | Кодировка MARC-данных, по умолчанию `utf-8` |
| `direction` | Нет | `iso-to-json` (по умолчанию) или `json-to-iso` |
| `format` | Нет | Контейнер прямого входа: `aleph-sequential` (по умолчанию) или `iso2709` |

Сервис намеренно использует актуальный формат выгрузок РГБ Aleph sequential
как default. Для прямой конвертации ISO 2709 клиент обязан передать
`format=iso2709`. В обратном направлении контейнер по-прежнему задаётся
маркером `.iso.json` или `.aleph.json` в имени файла, а поле `format`
игнорируется.

Ограничения: один файл, до 10 полей, до 11 частей, размер до
`MAX_UPLOAD_BYTES`.

Успешный ответ `202`:

```json
{
  "jobId": "59d9dbe3-9179-47a3-ac79-66e46458b8f8",
  "status": "queued",
  "filename": "rsl06_z00.dat",
  "encoding": "utf-8",
  "direction": "iso-to-json",
  "format": "aleph-sequential",
  "inputBytes": 12345,
  "summary": null,
  "error": null,
  "createdAt": "2026-08-21T10:00:00.000Z",
  "updatedAt": "2026-08-21T10:00:00.000Z",
  "expiresAt": "2026-08-22T10:00:00.000Z"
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

Потоково отдаёт результат из MinIO с безопасным именем в
`Content-Disposition`. Для NDJSON используется
`application/x-ndjson; charset=utf-8`, для ISO — `application/marc`, для
Aleph `.dat` — `application/octet-stream`.
Возвращает `409`, пока job не `completed`.

### `DELETE /jobs/:jobId`

Явно удаляет завершённое или упавшее задание, его входной объект и результат
из MinIO. Успешный ответ не содержит тела и имеет статус `204`.

- `400` — `jobId` не является UUID;
- `404` — задание не найдено;
- `409` — задание находится в `queued` или `processing`;
- `500` — MinIO или PostgreSQL не удалось выполнить удаление.

Активные задания намеренно не удаляются: endpoint не является механизмом
отмены worker-задачи.

### `POST /maintenance/cleanup`

Вне расписания запускает проход сборщика мусора. Тело запроса не требуется.
Ответ показывает результат прохода:

```json
{
  "scanned": 12,
  "deleted": 11,
  "failed": 1
}
```

`scanned` — число найденных просроченных заданий, `deleted` — полностью
удалённых, `failed` — оставленных для следующей попытки из-за ошибки. Если
проход уже выполняется в этом процессе API, повторный вызов ожидает тот же
проход и возвращает его результат.

## Жизненный цикл job

```mermaid
stateDiagram-v2
    [*] --> queued: POST /jobs
    queued --> processing: worker получил сообщение
    processing --> completed: результат и summary сохранены
    processing --> queued: ошибка, остались попытки
    processing --> failed: попытки исчерпаны
    queued --> failed: publish первой попытки не удался
    completed --> [*]: DELETE или TTL cleanup
    failed --> [*]: DELETE или TTL cleanup
```

Статусы определены в
[`job.ts`](https://github.com/mbob72/marc_parser/blob/main/src/job.ts).
PostgreSQL хранит идентификатор, статус, `direction`, `input_format`, метаданные
входа, ключи MinIO, JSONB-summary, последнюю ошибку и timestamps, включая
`expires_at`. Новая запись получает `expires_at = created_at + 24 hours`.
Старые строки получают `direction=iso-to-json`,
`input_format=aleph-sequential` и срок хранения сутки от `created_at` при
идемпотентной инициализации схемы.

## Срок хранения и сборка мусора

Сборщик реализован в
[`job-garbage-collector.ts`](https://github.com/mbob72/marc_parser/blob/main/src/job-garbage-collector.ts).
API запускает проход при старте, а затем каждые 12 часов. Поэтому
`expires_at` задаёт момент, после которого job разрешено удалить, а фактическое
удаление по расписанию может произойти в течение следующих 12 часов.

Автоматически выбираются только `completed` и `failed`. Для каждого задания
сначала удаляется `input_object_key`, затем `output_object_key`, если он есть,
и только после этого строка PostgreSQL. Если MinIO вернул ошибку, строка
остаётся в БД и следующий проход повторяет попытку. `GET`-методы состояние не
меняют.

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
| `inputs/<jobId>` | Исходная загрузка обоих направлений |
| `outputs/<jobId>.iso.json` | Результат ISO → NDJSON |
| `outputs/<jobId>.aleph.json` | Результат Aleph → NDJSON |
| `outputs/<jobId>.mrc` | Результат `.iso.json` → ISO |
| `outputs/<jobId>.dat` | Результат `.aleph.json` → Aleph |

Имя скачиваемого файла строится из basename исходного имени. Прямое
преобразование добавляет `.iso.json` или `.aleph.json`; обратное создаёт
`.mrc` или `.dat`. CR, LF и кавычки заменяются на `_`.

## Примеры направлений

```bash
# Aleph sequential → маркированный NDJSON (default сервиса)
curl -F file=@rsl06_z00.dat -F encoding=utf-8 \
  -F direction=iso-to-json http://localhost:3000/jobs

# ISO 2709 → маркированный NDJSON
curl -F file=@records.mrc -F encoding=utf-8 -F format=iso2709 \
  -F direction=iso-to-json http://localhost:3000/jobs

# .iso.json → ISO 2709 (.aleph.json аналогично вернёт .dat)
curl -F file=@records.iso.json -F encoding=utf-8 \
  -F direction=json-to-iso http://localhost:3000/jobs
```

Немаркированное имя JSON отклоняется: worker выбирает обратный контейнер
только по суффиксу `.iso.json`/`.aleph.json`.

Точный байтовый алгоритм и источник `format` описаны на странице
[Алгоритм MARC РГБ](RSL-conversion).
