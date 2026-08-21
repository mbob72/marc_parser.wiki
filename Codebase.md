# Карта исходного кода

## Точки входа

| Файл | Запуск | Назначение |
| --- | --- | --- |
| [`src/cli.ts`](https://github.com/mbob72/marc_parser/blob/main/src/cli.ts) | `npm run dev -- ...` или `node dist/cli.js` | CLI-аргументы, logger, локальная конвертация |
| [`src/api.ts`](https://github.com/mbob72/marc_parser/blob/main/src/api.ts) | `npm run start:api` | Fastify, загрузки, создание и чтение jobs |
| [`src/worker.ts`](https://github.com/mbob72/marc_parser/blob/main/src/worker.ts) | `npm run start:worker` | Consumer, конвертация, retry и ack |

Каждый файл защищает `main()` проверкой `import.meta.url`, поэтому импорт в
тестах не запускает процесс автоматически.

[`src/job-garbage-collector.ts`](https://github.com/mbob72/marc_parser/blob/main/src/job-garbage-collector.ts)
содержит единый сценарий удаления задания: явный `DELETE` и плановый cleanup
используют одну реализацию. Она удаляет объекты MinIO до строки PostgreSQL и
не обрабатывает активные задания.

## Потоковое ядро

### `marc-file-converter.ts`

Публичный прикладной API — `convertMarcFile(options)`. Он нормализует путь,
проверяет несовпадение входа и выхода, собирает pipeline, пишет во временный
файл, выбирает имя результата и возвращает `MarcProcessingSummary`.

Новый способ запуска конвертации должен вызывать этот API, а не копировать
сборку pipeline.

### `marc-json-file-converter.ts`

Публичный API обратного направления — `convertMarcJsonFile(options)`. Он читает
UTF-8 NDJSON, выбирает сериализатор по `.iso.json`/`.aleph.json`, атомарно
публикует `.mrc` или `.dat` и сохраняет существующий результат при ошибке.

### Aleph sequential

`aleph-sequential-record-splitter.ts` выделяет Z00-записи по байтовым длинам
полей, `aleph-sequential-parser.ts` переводит их в общую MARC-модель, а
`marc-aleph-sequential-serializer.ts` строит канонический обратный `.dat`.

### `marc-record-splitter.ts` и `marc-parser-validator.ts`

Splitter отвечает за границы записей между произвольными чанками. Проверка
полной записи вынесена за интерфейс
[`MarcRecordProcessor`](https://github.com/mbob72/marc_parser/blob/main/src/marc-record-processor.ts),
который удобно подменять в unit-тестах.

### `marc-json-transform.ts`

Координатор обработки записи и построения NDJSON. Parser, validator, serializer
и logger передаются через небольшие интерфейсы — это основной seam для
тестирования. Один входной record даёт одну компактную JSON-строку.

### `marc-json-to-iso-transform.ts` и бинарные сериализаторы

Transform разделяет NDJSON по строкам и добавляет номер строки к ошибке.
ISO serializer проверяет модель, восстанавливает `FMT`, строит Directory и
пересчитывает Leader. Aleph serializer использует `recordId`, формирует
`LLLLTTTIILvalue`, `$$`-подполя и `^`-пробелы.

## MARC-домен

| Модуль | Ответственность |
| --- | --- |
| [`marc-record.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-record.ts) | Типы Leader, Directory, fields и subfields |
| [`marc-parser.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-parser.ts) | ISO 2709: Leader → Directory → raw fields → typed fields |
| [`marc-validator.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-validator.ts) | Коды правил и сбор нарушений записи |
| [`marc-json-serializer.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-json-serializer.ts) | JSON-модель, декодирование, извлечение `format` из `FMT`, деградация повреждённых частей |
| [`marc-iso-serializer.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-iso-serializer.ts) | MARC-JSON → байтовая запись ISO 2709 |

### Граница parser/validator

Parser проверяет условия, без которых нельзя безопасно построить модель:
числовые смещения, границы, терминаторы и форму Directory. Validator проверяет
семантические правила построенной модели и возвращает массив ошибок.

Новая проверка должна быть исключением parser только тогда, когда продолжение
небезопасно или неоднозначно. В остальных случаях ей место в validator.

### Выходная модель

```ts
interface MarcJsonRecord {
  recordId?: string;
  leader: string;
  format: "AN" | "AU" | "BK" | "CF" | "CR" | "MP" | "MU" | "MX" | "SE" | "VM" | "<unrecognized>";
  fields: Array<
    | { code: string; value: string }
    | {
        code: string;
        ind1: string;
        ind2: string;
        subfields: Array<{ code: string; value: string }>;
      }
  >;
}
```

`format` берётся из служебного поля Aleph `FMT` и не вычисляется из Leader.
Подробности: [Алгоритм MARC РГБ](RSL-conversion).

## Асинхронный сервис

| Модуль | Граница |
| --- | --- |
| [`job.ts`](https://github.com/mbob72/marc_parser/blob/main/src/job.ts) | Общие типы job, статусы и queue message |
| [`job-database.ts`](https://github.com/mbob72/marc_parser/blob/main/src/job-database.ts) | SQL-схема и переходы статусов |
| [`job-queue.ts`](https://github.com/mbob72/marc_parser/blob/main/src/job-queue.ts) | AMQP topology, publish/consume/ack/reject |
| [`object-store.ts`](https://github.com/mbob72/marc_parser/blob/main/src/object-store.ts) | Обёртка MinIO для bucket и объектов |
| [`service-config.ts`](https://github.com/mbob72/marc_parser/blob/main/src/service-config.ts) | Чтение и проверка env |

API и worker зависят от `Pick<...>` методов этих классов. Тесты передают
in-memory doubles без PostgreSQL, RabbitMQ и MinIO.

## Наблюдаемость

[`marc-processing-logger.ts`](https://github.com/mbob72/marc_parser/blob/main/src/marc-processing-logger.ts)
задаёт контракт событий. `ConsoleMarcProcessingLogger` используется CLI,
`NullMarcProcessingLogger` — worker. Fastify использует structured logger;
worker пишет lifecycle и consumer errors в stdout/stderr.

## Как расширять код

### Новое правило валидации

1. Добавить код в `MarcValidationRule`.
2. Реализовать проверку в `marc-validator.ts` с контекстом индексов.
3. Определить в serializer, что заменяется на `"<unrecognized>"`.
4. Добавить тесты validator и serializer/transform.
5. Обновить документ правил.

### Изменение JSON-контракта

Обновить типы, serializer и fixture assertions. Изменение несовместимой формы
JSON следует считать breaking для потребителей.

### Новый API endpoint

Регистрировать route в `buildApi`, зависимости держать в `ApiDependencies`, а
endpoint тестировать через `app.inject`. Реальные соединения остаются в `main`.

### Изменение job processing

Переходы статусов и порядок ack/publish меняются вместе с `worker.test.ts`.
Delivery подтверждается после сохранения результата и статуса либо после
успешной публикации следующей попытки.

## Каталоги репозитория

| Путь | Назначение |
| --- | --- |
| [`test`](https://github.com/mbob72/marc_parser/tree/main/test) | Unit и component tests |
| [`scripts`](https://github.com/mbob72/marc_parser/tree/main/scripts) | Версия, Bun build, smoke-test |
| [`fixture`](https://github.com/mbob72/marc_parser/tree/main/fixture) | Реальные MARC-файлы |
| [`.github/workflows`](https://github.com/mbob72/marc_parser/tree/main/.github/workflows) | CI и release pipeline |
| [`docs`](https://github.com/mbob72/marc_parser/tree/main/docs) | Предметные и эксплуатационные инструкции |
