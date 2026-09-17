# TypeScript-контракт ядра трансформации

> Рабочие изменения логики ошибок описаны отдельно: [Миграция валидации](Validation-migration). Статья содержит сравнение с прежним поведением и точный снимок кода; публикация этой документации не означает выпуск новой версии приложения.

Контракт предназначен для подключения ядра двусторонней MARC-трансформации
к внешним и устаревшим TypeScript-утилитам. Текущая версия — `1.0.0`.

Обновлено 7 сентября 2026: запреты `?: never` удалены из автономного
контракта. Запрещённые свойства проверяются через Zod при обратной
трансформации. Изменение опубликовано в
[коммите `39250c9`](https://github.com/mbob72/marc_parser/commit/39250c9).

## Документы

- [Спецификация контракта](https://github.com/mbob72/marc_parser/blob/docs/marc-transform-contract-v1/docs/%D0%9A%D0%BE%D0%BD%D1%82%D1%80%D0%B0%D0%BA%D1%82%20%D1%82%D0%B8%D0%BF%D0%BE%D0%B2%20%D1%8F%D0%B4%D1%80%D0%B0%20%D1%82%D1%80%D0%B0%D0%BD%D1%81%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%86%D0%B8%D0%B8%20MARC.md)
  — назначение типов, runtime-ограничения, NDJSON, ошибки и версионирование.
- [Автономный TypeScript-контракт](https://github.com/mbob72/marc_parser/blob/docs/marc-transform-contract-v1/contracts/marc-transform-contract.ts)
  — готовый файл без импортов и Node.js-зависимостей.
- [Скачать `marc-transform-contract.ts`](https://raw.githubusercontent.com/mbob72/marc_parser/docs/marc-transform-contract-v1/contracts/marc-transform-contract.ts)
  — raw-версия для прямого копирования в старую утилиту.

Полная байтовая логика ISO 2709, Aleph sequential и MARC-JSON описана на
странице [Алгоритм MARC РГБ](RSL-conversion).

## Граница ответственности

Внешней утилите передаются только публичные типы MARC-JSON, опций, ошибок
валидации и статистики. Внутренняя байтовая модель, Node.js Streams, файловый
сервис и очередь заданий в контракт не входят.

## Runtime-валидация через Zod

Объединение `MarcJsonControlField | MarcJsonDataField` сохраняется: массив
`fields` содержит оба вида полей в исходном порядке. Автономные интерфейсы
теперь описывают только свойства соответствующей формы:

```ts
interface MarcJsonControlField {
  readonly code: string;
  readonly value: string;
}

interface MarcJsonDataField {
  readonly code: string;
  readonly ind1: string;
  readonly ind2: string;
  readonly subfields: readonly MarcJsonSubfield[];
}
```

TypeScript может пропустить переменную с дополнительными свойствами.
Поэтому `parseMarcJsonField(value, index)` принимает `unknown` и проверяет
объект через Zod до формирования выходных MARC-байтов. Вид поля определяется
по `code`, а не по наличию `value`.

| Вид поля | Обязательные свойства | Запрещённые свойства |
| --- | --- | --- |
| Контрольное (`00X`, три цифры) | `code`, строковое `value` | `ind1`, `ind2`, `subfields` |
| Поле данных | `code`, `ind1`, `ind2`, непустой `subfields` | `value` на уровне поля |

`value` внутри подполя обязательно и допустимо. Запрещённый ключ вызывает
ошибку даже со значением `null` или `undefined` при вызове из JavaScript.
Zod также проверяет коды полей и подполей, типы значений и индикаторы.
Другие метаданные, например `label`, допускаются для совместимости,
но не кодируются в MARC.

Например, поле `{"code":"001","value":"123","ind1":" "}` отклоняется
с ошибкой `fields[0].ind1: Свойство ind1 запрещено для этого вида поля.`
Файловый конвертер добавляет номер строки NDJSON и не заменяет существующий
результат при ошибке.

Эта проверка используется для обратного преобразования и в ISO 2709, и в
Aleph sequential через общий `MarcIsoSerializer`. Проверки записи целиком,
кодировки и размеров остаются в сериализаторах. Прямое преобразование
MARC → JSON по-прежнему допускает диагностические заглушки.

Сам автономный контракт не импортирует Zod. Копирование одного файла типов
не переносит runtime-валидацию во внешнюю утилиту: нужно использовать
сериализатор ядра или реализовать такую же проверку входа.

- [Реализация Zod-схем](https://github.com/mbob72/marc_parser/blob/docs/marc-transform-contract-v1/src/marc-json-field-schema.ts).
- [Тесты запрещённых свойств и структуры полей](https://github.com/mbob72/marc_parser/blob/docs/marc-transform-contract-v1/test/marc-json-field-schema.test.ts).
