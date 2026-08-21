# Архитектура

## Контекст системы

```mermaid
flowchart LR
    User[Пользователь или система] -->|локальный файл| CLI[CLI]
    User -->|HTTP multipart| API[Fastify API]
    CLI --> Core[Потоковое ядро конвертации]
    API --> PG[(PostgreSQL)]
    API --> MQ[(RabbitMQ)]
    API --> S3[(MinIO)]
    MQ --> Worker[Worker]
    Worker --> PG
    Worker --> S3
    Worker --> Core
    Core --> NDJSON[NDJSON]
    Core --> ISO[ISO 2709]
    Core --> ALEPH[Aleph sequential]
```

Репозиторий содержит одно доменное ядро и два адаптера запуска. CLI передаёт
ядру локальные пути. API и worker добавляют над ним очередь, постоянное
состояние и объектное хранилище.

## Слои

| Слой | Ответственность | Основные модули |
| --- | --- | --- |
| Точки входа | Аргументы CLI, HTTP, жизненный цикл worker | [`cli.ts`](https://github.com/mbob72/marc_parser/blob/main/src/cli.ts), [`api.ts`](https://github.com/mbob72/marc_parser/blob/main/src/api.ts), [`worker.ts`](https://github.com/mbob72/marc_parser/blob/main/src/worker.ts) |
| Прикладная оркестрация | Сборка конвейеров, временный и итоговый файл | [`marc-file-converter.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-file-converter.ts), [`marc-json-file-converter.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-json-file-converter.ts) |
| MARC-домен | Framing, parsing, модель и validation rules для ISO/Aleph | [`marc-record-splitter.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-record-splitter.ts), [`aleph-sequential-record-splitter.ts`](https://github.com/mbob72/marc_parser/blob/main/src/aleph-sequential-record-splitter.ts), [`marc-parser.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-parser.ts), [`aleph-sequential-parser.ts`](https://github.com/mbob72/marc_parser/blob/main/src/aleph-sequential-parser.ts), [`marc-record.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-record.ts), [`marc-validator.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-validator.ts) |
| Представление | NDJSON/ISO/Aleph-форма, деградация повреждённых данных, статистика и логи | [`marc-json-transform.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-json-transform.ts), [`marc-json-serializer.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-json-serializer.ts), [`marc-iso-serializer.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-iso-serializer.ts), [`marc-aleph-sequential-serializer.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-aleph-sequential-serializer.ts), [`marc-processing-logger.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-processing-logger.ts) |
| Инфраструктура | PostgreSQL, RabbitMQ, MinIO, TTL cleanup, env-конфигурация | [`job-database.ts`](https://github.com/mbob72/marc_parser/blob/main/src/job-database.ts), [`job-queue.ts`](https://github.com/mbob72/marc_parser/blob/main/src/job-queue.ts), [`object-store.ts`](https://github.com/mbob72/marc_parser/blob/main/src/object-store.ts), [`job-garbage-collector.ts`](https://github.com/mbob72/marc_parser/blob/main/src/job-garbage-collector.ts), [`service-config.ts`](https://github.com/mbob72/marc_parser/blob/main/src/service-config.ts) |

Зависимости направлены от точек входа к ядру и инфраструктурным адаптерам.
Потоковое ядро не знает о Fastify, RabbitMQ, PostgreSQL или MinIO.

## Конвейер преобразования

```mermaid
flowchart LR
    A[ReadStream<br/>64 KiB по умолчанию]
    B[MarcRecordSplitter]
    C[MarcParserValidator]
    D[MarcJsonTransform]
    E[Iso2709MarcParser]
    F[MarcRecordValidator]
    G[MarcJsonSerializer]
    H[WriteStream<br/>временный файл]
    I[Атомарный rename]
    A --> B
    B -. проверка границ .-> C
    B --> D
    D --> E
    D --> F
    D --> G
    D --> H
    H --> I
```

[`convertMarcFile`](https://github.com/mbob72/marc_parser/blob/main/src/marc-file-converter.ts)
— composition root конвейера. Он создаёт реализации зависимостей и соединяет
Node.js streams через `pipeline`.

Обратный composition root —
[`convertMarcJsonFile`](https://github.com/mbob72/marc_parser/blob/main/src/marc-json-file-converter.ts):

```mermaid
flowchart LR
    A[ReadStream UTF-8<br/>.iso.json / .aleph.json]
    B[MarcJsonToIsoTransform]
    C[JSON.parse и проверка]
    D[ISO или Aleph serializer]
    E[Выбор по маркеру имени]
    F[WriteStream temp]
    G[Атомарный rename]
    A --> B --> C --> D --> E --> F --> G
```

### Гарантии конвейера

- Backpressure обеспечивается стандартными Node.js streams.
- В памяти находится входной чанк, остаток `pending` и текущая запись, а не весь
  файл.
- Итог сначала пишется в уникальный временный файл с флагом `wx`.
- Только успешно завершённый поток публикуется атомарным `rename`.
- При фатальной ошибке временный файл удаляется, существующий итог не
  перезаписывается.
- Ошибка одной структурно выделенной записи может быть локализована; подробнее
  см. [Потоки данных](Data-flow).

## Модель MARC в памяти

[`MarcRecord`](https://github.com/mbob72/marc_parser/blob/main/src/marc-record.ts)
состоит из фактической длины записи, 24-байтового Leader, записей Directory и
контрольных либо data fields. Parser сохраняет значения полей как `Buffer`.
Декодирование выбранной кодировкой выполняется в serializer; Leader, Directory
и служебные числа читаются как ASCII.

## Инфраструктура async-сервиса

| Компонент | Данные | Гарантия в текущем коде |
| --- | --- | --- |
| PostgreSQL | Статус, метаданные, статистика, ошибка, `expires_at` | Job по UUID; таблица создаётся идемпотентно; TTL 24 часа |
| RabbitMQ | `{ jobId, attempt }` | Durable queue, persistent messages, publisher confirms, manual ack |
| MinIO | `inputs/<jobId>`, результаты `.iso.json`, `.aleph.json`, `.mrc` или `.dat` | Bucket создаётся при старте, объекты передаются потоками и удаляются сборщиком |
| Локальная ФС | Временные вход и результат worker | Уникальный каталог в temp, удаление в `finally` |

Основная и dead-letter queue имеют имена `<RABBITMQ_QUEUE>` и
`<RABBITMQ_QUEUE>.dead`. Последняя попытка отклоняется без requeue и попадает в
dead-letter exchange.

## Осознанные компромиссы

- API сохраняет multipart-загрузку во временный файл перед MinIO, поэтому
  требует дискового пространства размером с загрузку.
- Worker материализует вход и результат на диске, поскольку ядро принимает
  пути файлов.
- Схема БД встроена в `initialize`; для production-эволюции нужны миграции.
- Статусы обновляются без compare-and-set и распределённой блокировки job.
- TTL фиксирован на 24 часа и пока не настраивается через environment.
- Защита от параллельных проходов действует внутри одного API-процесса;
  распределённой блокировки между несколькими экземплярами API нет.
