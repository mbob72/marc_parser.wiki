# Разработка и тестирование

## Требования и локальный цикл

- Node.js 24 или новее;
- npm;
- Docker и Compose v2 — для async-стека;
- Bun отдельно не нужен: версия закреплена в `devDependencies`.

```bash
npm ci
npm run check
```

`npm run check` компилирует strict TypeScript в `dist`, затем запускает
`test/*.test.ts` через Node test runner и `tsx`.

| Команда | Назначение |
| --- | --- |
| `npm run build` | TypeScript → ESM в `dist` |
| `npm test` | Все тесты |
| `npm run dev -- input.mrc output.json utf-8 --log` | CLI из TypeScript |
| `npm run dev -- input.ndjson output.mrc utf-8 --to-iso` | Обратная конвертация из TypeScript |
| `npm start -- input.mrc output.json utf-8` | Скомпилированный CLI |
| `npm run build:binary` | Standalone binary в `release/` |
| `npm run smoke:binary` | Проверка binary |

## Стратегия тестов

| Область | Файлы | Что проверяется |
| --- | --- | --- |
| CLI | `cli.test.ts`, `version.test.ts` | help/version/exit code и версия |
| Framing | `marc-record-splitter.test.ts` | Чанки и оборванный хвост |
| Parser | `marc-parser.test.ts` | Leader, Directory, fields, границы |
| Validation | `marc-validator.test.ts` | Корректная запись и правила |
| JSON/ISO | `marc-json-serializer.test.ts`, `marc-json-transform.test.ts`, `marc-iso-serializer.test.ts` | `FMT`, кодировки, Leader/Directory, деградация, NDJSON |
| Файлы | `marc-file-converter.test.ts`, `marc-json-file-converter.test.ts` | Оба направления, имена, temp/rename, сохранение старого итога |
| Async | `api.test.ts`, `worker.test.ts` | HTTP upload и worker path на doubles |
| Config/logs | `service-config.test.ts`, `marc-processing-logger.test.ts` | Env parsing и вывод |

API-тесты используют `Fastify.inject` без порта. Worker получает doubles,
реализующие только нужные методы. PostgreSQL/RabbitMQ/MinIO автоматически не
поднимаются; полный путь проверяется через Compose.

## Где добавлять тест

- Parser algorithm — `marc-parser.test.ts`.
- Validation rule — validator test плюс serializer/transform test.
- Atomic output и имя файла — converter test.
- HTTP-контракт — API test через `app.inject`.
- JSON → ISO — serializer test плюс круговой converter test.
- Retry или порядок подтверждений — worker test с журналом вызовов.

Для unit tests предпочтительны маленькие programmatic MARC fixtures. Большие
файлы из `fixture/` предназначены для smoke и performance-проверок.

## CI

[Checks workflow](https://github.com/mbob72/marc_parser/blob/main/.github/workflows/checks.yml)
запускается на push в `main`, pull request и вручную. Использует Node.js 24,
`npm ci` и `npm run check`.

## Release pipeline

Тег `v*` запускает
[release workflow](https://github.com/mbob72/marc_parser/blob/main/.github/workflows/release.yml):

1. тег сверяется с `package.json`;
2. build/tests идут на Linux x64, Windows x64, macOS ARM64 и x64;
3. Bun компилирует standalone executable;
4. executable проходит smoke-test;
5. создаются архивы, provenance и `SHA256SUMS`;
6. GitHub Release создаётся или обновляется.

Версия синхронно меняется в `package.json` и
[`src/version.ts`](https://github.com/mbob72/marc_parser/blob/main/src/version.ts),
после чего создаётся аннотированный tag.

## Definition of done

- публичный контракт и error semantics определены;
- сохранено направление зависимостей к потоковому ядру;
- добавлены happy-path и error-path tests;
- `npm run check` проходит;
- поведенческие изменения отражены в README/wiki/docs;
- несовместимые изменения API/JSON отмечены как breaking.
