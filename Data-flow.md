# Потоки данных и ошибок

## Локальная конвертация

```mermaid
sequenceDiagram
    actor User
    participant CLI
    participant Converter as convertMarcFile
    participant Splitter as ISO/Aleph splitter
    participant Transform as MarcJsonTransform
    participant FS as Файловая система
    User->>CLI: input, output, encoding, --to-json
    CLI->>Converter: ConvertMarcFileOptions
    Converter->>FS: открыть input и уникальный temp output
    loop Для каждой полной MARC-записи
        Converter->>Splitter: входной чанк
        Splitter->>Transform: Buffer одной записи
        Transform->>Transform: parse → validate → serialize
        Transform->>FS: одна строка NDJSON
    end
    Converter->>FS: rename temp → result.iso.json / result.aleph.json
    Converter-->>CLI: статистика и итоговый путь
```

CLI разбирает аргументы в [`cli.ts`](https://github.com/mbob72/marc_parser/blob/main/src/cli.ts)
и вызывает [`convertMarcFile`](https://github.com/mbob72/marc_parser/blob/main/src/marc-file-converter.ts).
К имени добавляется `.iso.json` или `.aleph.json`. Префикс `pErrors_`
появляется только при ошибках парсинга отдельных записей.

## Разделение входного файла

[`MarcRecordSplitter`](https://github.com/mbob72/marc_parser/blob/main/src/marc-record-splitter.ts)
накапливает байты в `pending` и читает первые пять ASCII-цифр как длину записи.
Получив полную запись, он формирует `{ recordIndex, byteOffset }`, проверяет
объявленную длину и терминатор `0x1D` через
[`MarcParserValidator`](https://github.com/mbob72/marc_parser/blob/main/src/marc-parser-validator.ts),
а затем передаёт `Buffer` дальше.

Некорректные пять байтов длины, длина меньше 25 байт, неверный терминатор или
незавершённый хвост считаются framing-ошибками и останавливают pipeline.

Для Aleph используется `AlephSequentialRecordSplitter`: он проверяет
`9 цифр + TAB`, затем перемещается по четырёхзначным байтовым длинам полей.
Перевод строки считается границей только между полями, поэтому перенос внутри
значения не разрывает запись.

## Обработка одной записи

[`MarcJsonTransform`](https://github.com/mbob72/marc_parser/blob/main/src/marc-json-transform.ts)
выполняет четыре шага:

1. `Iso2709MarcParser` разбирает Leader, Directory и поля;
2. `MarcRecordValidator` собирает все известные нарушения;
3. `MarcJsonSerializer` декодирует значения и заменяет повреждённые части на
   `"<unrecognized>"`;
4. transform обновляет статистику и дописывает строку NDJSON без накопления массива в
   памяти.

Одна запись всегда занимает одну компактную строку. Внешний JSON-массив и
запятые между записями не создаются; пустой вход даёт пустой файл.

## Обратная локальная конвертация

```mermaid
sequenceDiagram
    actor User
    participant CLI
    participant Converter as convertMarcJsonFile
    participant Transform as MarcJsonToIsoTransform
    participant Serializer as ISO/Aleph serializer
    participant FS as Файловая система
    User->>CLI: input.iso.json / input.aleph.json, output, --to-iso
    CLI->>Converter: ConvertMarcJsonFileOptions
    loop Для каждой непустой строки
        Converter->>Transform: UTF-8 NDJSON chunk
        Transform->>Transform: JSON.parse + проверка модели
        Transform->>Serializer: MARC-JSON record
        Serializer->>Serializer: выбрать контейнер по имени
        Serializer->>FS: ISO 2709 или Aleph record
    end
    Converter->>FS: rename temp → result.mrc / result.dat
```

Ошибка JSON или модели содержит номер строки и отменяет публикацию всего
результата. Немаркированный JSON отклоняется. Для ISO Leader/00–04,
Leader/12–16 и Leader/20–23 рассчитываются заново; для Aleph пересчитываются
длины полей и используется `recordId`.
Подробнее: [Алгоритм MARC РГБ](RSL-conversion).

## Классы ошибок

| Класс | Пример | Продолжение | Итог |
| --- | --- | --- | --- |
| Framing / I/O | неверная длина, оборванный файл, ошибка записи | Нет | Temp удаляется, итог не публикуется |
| Parsing одной записи | Directory неверной формы, поле вне границ | Да | Заглушка записи, parsing counter, `pErrors_` |
| Validation | неверный тег, индикатор или код подполя | Да | Точечные `"<unrecognized>"`, validation counters |
| Ошибка async job | MinIO, конвертация, сохранение результата | До лимита | Retry или `failed` + dead-letter queue |

[Полный перечень validation rules](https://github.com/mbob72/marc_parser/blob/main/docs/%D0%9F%D1%80%D0%B0%D0%B2%D0%B8%D0%BB%D0%B0%20%D0%B2%D0%B0%D0%BB%D0%B8%D0%B4%D0%B0%D1%86%D0%B8%D0%B8%20MARC%20%D0%B7%D0%B0%D0%BF%D0%B8%D1%81%D0%B8.md).

## Асинхронное задание

```mermaid
sequenceDiagram
    actor Client
    participant API
    participant MinIO
    participant DB as PostgreSQL
    participant MQ as RabbitMQ
    participant Worker
    Client->>API: POST /jobs (multipart)
    API->>API: temp file + подсчёт байтов
    API->>MinIO: put inputs/<jobId>
    API->>DB: INSERT status=queued
    API->>MQ: publish {jobId, attempt: 1}
    API-->>Client: 202 + jobId
    MQ->>Worker: delivery
    Worker->>DB: status=processing
    Worker->>MinIO: get input
    Worker->>Worker: выбрать converter по direction и input_format
    Worker->>MinIO: put .iso.json/.aleph.json/.mrc/.dat
    Worker->>DB: status=completed + summary
    Worker->>MQ: ack
    Client->>API: GET /jobs/<jobId>
    API->>DB: SELECT
    API-->>Client: status + summary/resultUrl
    Client->>API: GET /jobs/<jobId>/result
    API->>MinIO: get output
    API-->>Client: NDJSON, ISO или Aleph stream
```

При ошибке worker переводит job обратно в `queued`, публикует сообщение с
`attempt + 1` и только затем подтверждает старое. На последней попытке job
становится `failed`, а delivery отклоняется в dead-letter queue. Некорректное
сообщение отклоняется сразу; отсутствующий или уже завершённый job
подтверждается без повторной обработки.
