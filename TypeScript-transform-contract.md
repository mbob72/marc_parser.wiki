# TypeScript-контракт ядра трансформации

Контракт предназначен для подключения ядра двусторонней MARC-трансформации
к внешним и устаревшим TypeScript-утилитам. Текущая версия — `1.0.0`.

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
