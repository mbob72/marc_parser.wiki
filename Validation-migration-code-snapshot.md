# Снимок кода для миграции валидации

> Архивный снимок до слияния. Миграция уже опубликована в `main`; актуальные ссылки на строки репозитория находятся в [основной статье](Validation-migration). Страница сохранена для старых ссылок.

Снимок рабочего дерева на 17 сентября 2026 года. Это материал для проверки ссылок документа, не опубликованный релиз. Номера перед строками соответствуют исходным файлам.

## src/marc-file-converter.ts

SHA-256: `c0eb4483a52c7205fa43e9963f6f5f4d38cd7c184af2e19b21bf4c472db9d2a6`

```text
   1 | import { randomUUID } from "node:crypto";
   2 | import { once } from "node:events";
   3 | import { createReadStream, createWriteStream } from "node:fs";
   4 | import { open, rename, unlink } from "node:fs/promises";
   5 | import { basename, dirname, join } from "node:path";
   6 | import { pipeline } from "node:stream/promises";
   7 | import { AlephSequentialMarcParser } from "./aleph-sequential-parser.js";
   8 | import { AlephSequentialRecordSplitter } from "./aleph-sequential-record-splitter.js";
   9 | import { MarcJsonSerializer } from "./marc-json-serializer.js";
  10 | import { MarcJsonTransform } from "./marc-json-transform.js";
  11 | import { Iso2709MarcParser } from "./marc-parser.js";
  12 | import { MarcParserValidator } from "./marc-parser-validator.js";
  13 | import type {
  14 |   MarcProcessingLogger,
  15 |   MarcProcessingSummary,
  16 | } from "./marc-processing-logger.js";
  17 | import { MarcRecordSplitter } from "./marc-record-splitter.js";
  18 | import { MarcRecordValidator } from "./marc-validator.js";
  19 | 
  20 | export const JSON_EXTENSION = ".json";
  21 | 
  22 | const DEFAULT_CHUNK_SIZE = 64 * 1024;
  23 | 
  24 | export interface ConvertMarcFileOptions {
  25 |   readonly encoding: string;
  26 |   readonly inputPath: string;
  27 |   readonly outputPath: string;
  28 |   readonly logger?: MarcProcessingLogger;
  29 |   readonly chunkSize?: number;
  30 |   readonly inputFormat?: MarcInputFormat;
  31 | }
  32 | 
  33 | export type MarcInputFormat = "auto" | "iso2709" | "aleph-sequential";
  34 | 
  35 | export async function convertMarcFile(
  36 |   options: ConvertMarcFileOptions,
  37 | ): Promise<MarcProcessingSummary> {
  38 |   const {
  39 |     encoding,
  40 |     inputPath,
  41 |     outputPath,
  42 |     logger,
  43 |     chunkSize = DEFAULT_CHUNK_SIZE,
  44 |     inputFormat = "auto",
  45 |   } = options;
  46 |   const resolvedInputFormat = await resolveInputFormat(inputPath, inputFormat);
  47 |   const jsonOutputPath = addSourceFormatJsonExtension(
  48 |     outputPath,
  49 |     resolvedInputFormat,
  50 |   );
  51 |   const validationErrorsPath = `${jsonOutputPath}.validation-errors.ndjson`;
  52 | 
  53 |   if (
  54 |     inputPath === jsonOutputPath ||
  55 |     inputPath === validationErrorsPath
  56 |   ) {
  57 |     throw new Error("Входной и выходной файлы должны отличаться.");
  58 |   }
  59 | 
  60 |   const serializer = new MarcJsonSerializer(encoding);
  61 |   const temporaryOutputPath = createTemporaryOutputPath(jsonOutputPath);
  62 |   const temporaryErrorsPath = createTemporaryOutputPath(validationErrorsPath);
  63 |   const errorsFile = await open(temporaryErrorsPath, "wx");
  64 |   let errorCount = 0;
  65 |   const reportLogger: MarcProcessingLogger = {
  66 |     async logValidationResult(result, context) {
  67 |       if (!result.valid) {
  68 |         await errorsFile.writeFile(JSON.stringify({ ...context, errors: result.errors }) + "\n");
  69 |         errorCount += result.errors.length;
  70 |       }
  71 |       await logger?.logValidationResult(result, context);
  72 |     },
  73 |     logParsingError: (error, context) => logger?.logParsingError(error, context),
  74 |     logSummary: (summary) => logger?.logSummary(summary),
  75 |     logFatalError: (error) => logger?.logFatalError(error),
  76 |   };
  77 |   const jsonTransform = new MarcJsonTransform(
  78 |     resolvedInputFormat === "aleph-sequential"
  79 |       ? new AlephSequentialMarcParser()
  80 |       : new Iso2709MarcParser(),
  81 |     new MarcRecordValidator(encoding),
  82 |     serializer,
  83 |     reportLogger,
  84 |   );
  85 |   const inputStream = createReadStream(inputPath, {
  86 |     highWaterMark: chunkSize,
  87 |   });
  88 |   const startedAt = process.hrtime.bigint();
  89 |   let outputWasRenamed = false;
  90 | 
  91 |   try {
  92 |     await once(inputStream, "open");
  93 | 
  94 |     await pipeline(
  95 |       inputStream,
  96 |       resolvedInputFormat === "aleph-sequential"
  97 |         ? new AlephSequentialRecordSplitter()
  98 |         : new MarcRecordSplitter(new MarcParserValidator()),
  99 |       jsonTransform,
 100 |       createWriteStream(temporaryOutputPath, { flags: "wx" }),
 101 |     );
 102 | 
 103 |     const statistics = jsonTransform.statistics;
 104 |     const finalOutputPath = jsonOutputPath;
 105 |     await errorsFile.close();
 106 |     if (errorCount > 0) {
 107 |       await rename(temporaryErrorsPath, validationErrorsPath);
 108 |     } else {
 109 |       await removeTemporaryFile(temporaryErrorsPath);
 110 |       await removeTemporaryFile(validationErrorsPath);
 111 |     }
 112 | 
 113 |     await rename(temporaryOutputPath, finalOutputPath);
 114 |     outputWasRenamed = true;
 115 | 
 116 |     const summary: MarcProcessingSummary = {
 117 |       ...statistics,
 118 |       durationMilliseconds: elapsedMilliseconds(startedAt),
 119 |       outputPath: finalOutputPath,
 120 |       ...(errorCount > 0 ? { validationErrorsPath } : {}),
 121 |     };
 122 | 
 123 |     await logger?.logSummary(summary);
 124 | 
 125 |     return summary;
 126 |   } catch (error) {
 127 |     await errorsFile.close();
 128 |     await removeTemporaryFile(temporaryErrorsPath);
 129 |     if (!outputWasRenamed) {
 130 |       await removeTemporaryFile(temporaryOutputPath);
 131 |     }
 132 | 
 133 |     throw error;
 134 |   }
 135 | }
 136 | 
 137 | async function resolveInputFormat(
 138 |   inputPath: string,
 139 |   requestedFormat: MarcInputFormat,
 140 | ): Promise<Exclude<MarcInputFormat, "auto">> {
 141 |   if (requestedFormat !== "auto") {
 142 |     return requestedFormat;
 143 |   }
 144 | 
 145 |   const handle = await open(inputPath, "r");
 146 |   try {
 147 |     const prefix = Buffer.alloc(10);
 148 |     const { bytesRead } = await handle.read(prefix, 0, prefix.length, 0);
 149 |     const value = prefix.subarray(0, bytesRead).toString("ascii");
 150 | 
 151 |     return /^[0-9]{9}\t/.test(value) ? "aleph-sequential" : "iso2709";
 152 |   } finally {
 153 |     await handle.close();
 154 |   }
 155 | }
 156 | 
 157 | export function addJsonExtension(outputPath: string): string {
 158 |   return outputPath.toLowerCase().endsWith(JSON_EXTENSION)
 159 |     ? outputPath
 160 |     : `${outputPath}${JSON_EXTENSION}`;
 161 | }
 162 | 
 163 | export function addSourceFormatJsonExtension(
 164 |   outputPath: string,
 165 |   inputFormat: Exclude<MarcInputFormat, "auto">,
 166 | ): string {
 167 |   const withJsonExtension = addJsonExtension(outputPath);
 168 |   const withoutJsonExtension = withJsonExtension.slice(
 169 |     0,
 170 |     -JSON_EXTENSION.length,
 171 |   );
 172 |   const withoutOldMarker = withoutJsonExtension.replace(/\.(?:iso|aleph)$/i, "");
 173 |   const marker = inputFormat === "aleph-sequential" ? "aleph" : "iso";
 174 | 
 175 |   return `${withoutOldMarker}.${marker}${JSON_EXTENSION}`;
 176 | }
 177 | 
 178 | function createTemporaryOutputPath(outputPath: string): string {
 179 |   const outputDirectory = dirname(outputPath);
 180 |   const outputFilename = basename(outputPath);
 181 | 
 182 |   return join(
 183 |     outputDirectory,
 184 |     `.${outputFilename}.${process.pid}-${randomUUID()}.tmp`,
 185 |   );
 186 | }
 187 | 
 188 | async function removeTemporaryFile(path: string): Promise<void> {
 189 |   try {
 190 |     await unlink(path);
 191 |   } catch (error) {
 192 |     if (!isFileNotFoundError(error)) {
 193 |       throw error;
 194 |     }
 195 |   }
 196 | }
 197 | 
 198 | function isFileNotFoundError(error: unknown): boolean {
 199 |   return (
 200 |     error instanceof Error &&
 201 |     "code" in error &&
 202 |     (error as NodeJS.ErrnoException).code === "ENOENT"
 203 |   );
 204 | }
 205 | 
 206 | function elapsedMilliseconds(startedAt: bigint): number {
 207 |   return Number(process.hrtime.bigint() - startedAt) / 1_000_000;
 208 | }
```

## src/marc-iso-serializer.ts

SHA-256: `da4eee42ad70a6a8e83e00063cd0544e20e3f57d47caa68ba1a343d1a85bca8a`

```text
   1 | import iconv from "iconv-lite";
   2 | import { parseMarcJsonField } from "./marc-json-field-schema.js";
   3 | import {
   4 |   type MarcJsonDataField,
   5 |   type MarcJsonField,
   6 |   type MarcJsonRecord,
   7 | } from "./marc-json-serializer.js";
   8 | 
   9 | const LEADER_LENGTH = 24;
  10 | const DIRECTORY_ENTRY_LENGTH = 12;
  11 | const FIELD_TERMINATOR = 0x1e;
  12 | const RECORD_TERMINATOR = 0x1d;
  13 | const SUBFIELD_DELIMITER = 0x1f;
  14 | const MAX_RECORD_LENGTH = 99_999;
  15 | const MAX_FIELD_LENGTH = 9_999;
  16 | 
  17 | /** Serializes the RSL MARC-JSON record model to an ISO 2709 record. */
  18 | export class MarcIsoSerializer {
  19 |   constructor(private readonly encoding: string) {
  20 |     if (!iconv.encodingExists(encoding)) {
  21 |       throw new Error(
  22 |         `Кодировка ${JSON.stringify(encoding)} не поддерживается для записи ISO 2709.`,
  23 |       );
  24 |     }
  25 |   }
  26 | 
  27 |   serialize(value: unknown): Buffer {
  28 |     const record = parseJsonRecord(value);
  29 |     const fields = [
  30 |       serializeFormatField(record.format, this.encoding),
  31 |       ...record.fields.map((field, index) =>
  32 |         serializeField(field, index, this.encoding),
  33 |       ),
  34 |     ];
  35 |     const baseAddress =
  36 |       LEADER_LENGTH + fields.length * DIRECTORY_ENTRY_LENGTH + 1;
  37 |     let position = 0;
  38 |     const directory = Buffer.concat(
  39 |       fields.map(({ tag, data }) => {
  40 |         assertFits(data.length, MAX_FIELD_LENGTH, `Поле ${tag}`);
  41 |         const entry = Buffer.from(
  42 |           `${tag}${decimal(data.length, 4, `длина поля ${tag}`)}` +
  43 |             `${decimal(position, 5, `позиция поля ${tag}`)}`,
  44 |           "ascii",
  45 |         );
  46 |         position += data.length;
  47 |         return entry;
  48 |       }),
  49 |     );
  50 |     const recordLength = baseAddress + position + 1;
  51 | 
  52 |     assertFits(recordLength, MAX_RECORD_LENGTH, "MARC-запись");
  53 | 
  54 |     const leader = buildLeader(record.leader, recordLength, baseAddress);
  55 | 
  56 |     return Buffer.concat([
  57 |       leader,
  58 |       directory,
  59 |       Buffer.from([FIELD_TERMINATOR]),
  60 |       ...fields.map(({ data }) => data),
  61 |       Buffer.from([RECORD_TERMINATOR]),
  62 |     ]);
  63 |   }
  64 | }
  65 | 
  66 | interface SerializedField {
  67 |   readonly tag: string;
  68 |   readonly data: Buffer;
  69 | }
  70 | 
  71 | function parseJsonRecord(
  72 |   value: unknown,
  73 | ): Pick<MarcJsonRecord, "leader" | "format" | "fields"> {
  74 |   if (!isObject(value)) {
  75 |     throw new Error("MARC-JSON запись должна быть JSON-объектом.");
  76 |   }
  77 | 
  78 |   if (
  79 |     typeof value.leader !== "string" ||
  80 |     value.leader.length !== LEADER_LENGTH ||
  81 |     !isAscii(value.leader)
  82 |   ) {
  83 |     throw new Error("Поле leader должно содержать ровно 24 ASCII-символа.");
  84 |   }
  85 | 
  86 |   if (typeof value.format !== "string") {
  87 |     throw new Error("Поле format должно быть строкой.");
  88 |   }
  89 | 
  90 |   if (!Array.isArray(value.fields)) {
  91 |     throw new Error("Поле fields должно быть массивом.");
  92 |   }
  93 | 
  94 |   return {
  95 |     leader: value.leader,
  96 |     format: value.format,
  97 |     fields: value.fields.map(parseMarcJsonField),
  98 |   };
  99 | }
 100 | 
 101 | function serializeFormatField(format: string, encoding: string): SerializedField {
 102 |   return {
 103 |     tag: "FMT",
 104 |     data: Buffer.concat([
 105 |       encodeValue(format, encoding, "format"),
 106 |       Buffer.from([FIELD_TERMINATOR]),
 107 |     ]),
 108 |   };
 109 | }
 110 | 
 111 | function serializeField(
 112 |   field: MarcJsonField,
 113 |   index: number,
 114 |   encoding: string,
 115 | ): SerializedField {
 116 |   if ("value" in field) {
 117 |     return {
 118 |       tag: field.code,
 119 |       data: terminate(
 120 |         encodeValue(field.value, encoding, `fields[${index}].value`),
 121 |       ),
 122 |     };
 123 |   }
 124 | 
 125 |   return serializeDataField(field, index, encoding);
 126 | }
 127 | 
 128 | function serializeDataField(
 129 |   field: MarcJsonDataField,
 130 |   index: number,
 131 |   encoding: string,
 132 | ): SerializedField {
 133 |   const ind1 = normalizeIndicator(field.ind1);
 134 |   const ind2 = normalizeIndicator(field.ind2);
 135 | 
 136 |   const subfields = field.subfields.map((subfield, subfieldIndex) => {
 137 |     return Buffer.concat([
 138 |       Buffer.from([SUBFIELD_DELIMITER]),
 139 |       Buffer.from(subfield.code, "ascii"),
 140 |       encodeValue(
 141 |         subfield.value,
 142 |         encoding,
 143 |         `fields[${index}].subfields[${subfieldIndex}].value`,
 144 |       ),
 145 |     ]);
 146 |   });
 147 | 
 148 |   return {
 149 |     tag: field.code,
 150 |     data: terminate(
 151 |       Buffer.concat([Buffer.from(`${ind1}${ind2}`, "ascii"), ...subfields]),
 152 |     ),
 153 |   };
 154 | }
 155 | 
 156 | function normalizeIndicator(value: string): string {
 157 |   // In the RSL documentation # is the display notation for an undefined
 158 |   // indicator; ISO 2709 stores it as ASCII SPACE (PDF pp. 30 and 39).
 159 |   return value === "#" ? " " : value;
 160 | }
 161 | 
 162 | function buildLeader(
 163 |   source: string,
 164 |   recordLength: number,
 165 |   baseAddress: number,
 166 | ): Buffer {
 167 |   const leader = Buffer.from(source, "ascii");
 168 |   leader.write(decimal(recordLength, 5, "длина записи"), 0, "ascii");
 169 |   leader.write(decimal(baseAddress, 5, "базовый адрес данных"), 12, "ascii");
 170 |   leader.write("4500", 20, "ascii");
 171 |   return leader;
 172 | }
 173 | 
 174 | function terminate(value: Buffer): Buffer {
 175 |   return Buffer.concat([value, Buffer.from([FIELD_TERMINATOR])]);
 176 | }
 177 | 
 178 | function encodeValue(
 179 |   value: string,
 180 |   encoding: string,
 181 |   path: string,
 182 | ): Buffer {
 183 |   const encoded = iconv.encode(value, encoding);
 184 |   if (iconv.decode(encoded, encoding) !== value) {
 185 |     throw new Error(
 186 |       `${path} содержит символы, которые нельзя представить в кодировке ` +
 187 |         `${JSON.stringify(encoding)}.`,
 188 |     );
 189 |   }
 190 |   return encoded;
 191 | }
 192 | 
 193 | function decimal(value: number, width: number, name: string): string {
 194 |   const result = String(value);
 195 |   if (result.length > width) {
 196 |     throw new Error(`${name} ${value} не помещается в ${width} цифр.`);
 197 |   }
 198 |   return result.padStart(width, "0");
 199 | }
 200 | 
 201 | function assertFits(value: number, maximum: number, name: string): void {
 202 |   if (value > maximum) {
 203 |     throw new Error(`${name} имеет длину ${value}; максимум ${maximum}.`);
 204 |   }
 205 | }
 206 | 
 207 | function isObject(value: unknown): value is Record<string, unknown> {
 208 |   return typeof value === "object" && value !== null && !Array.isArray(value);
 209 | }
 210 | 
 211 | function isAscii(value: string): boolean {
 212 |   return Buffer.byteLength(value, "ascii") === value.length &&
 213 |     [...value].every((character) => character.charCodeAt(0) <= 0x7f);
 214 | }
```

## src/marc-json-field-schema.ts

SHA-256: `e5a767b80fd2ea1182d7fbe51d4cbf1054be486a893269300f26fdbe53a4b74b`

```text
   1 | import { z } from "zod";
   2 | import type { MarcJsonField } from "./marc-json-serializer.js";
   3 | 
   4 | const tagSchema = z.string().regex(/^[\x00-\x7f]{3}$/)
   5 |   .refine((code) => code.toUpperCase() !== "FMT", "FMT не передаётся в fields.");
   6 | const fieldHeaderSchema = z.object({ code: tagSchema });
   7 | const indicatorSchema = z.string().regex(/^[\x00-\x7f]$/);
   8 | 
   9 | /** Check the original object before parsing can discard unknown properties. */
  10 | function withoutProperties(keys: readonly string[]) {
  11 |   return z.unknown().superRefine((value, context) => {
  12 |     if (typeof value !== "object" || value === null || Array.isArray(value)) {
  13 |       return;
  14 |     }
  15 |     for (const key of keys) {
  16 |       if (key in value) {
  17 |         context.addIssue({
  18 |           code: "custom",
  19 |           path: [key],
  20 |           message: `Свойство ${key} запрещено для этого вида поля.`,
  21 |         });
  22 |       }
  23 |     }
  24 |   });
  25 | }
  26 | 
  27 | export const marcJsonControlFieldSchema = withoutProperties([
  28 |   "ind1", "ind2", "subfields",
  29 | ]).pipe(z.looseObject({
  30 |   code: tagSchema.refine((code) => code.startsWith("00")),
  31 |   value: z.string(),
  32 | }));
  33 | 
  34 | export const marcJsonDataFieldSchema = withoutProperties(["value"]).pipe(
  35 |   z.looseObject({
  36 |     code: tagSchema.refine((code) => !code.startsWith("00")),
  37 |     ind1: indicatorSchema,
  38 |     ind2: indicatorSchema,
  39 |     subfields: z.array(z.looseObject({
  40 |       code: z.string().regex(/^[\x00-\x7f]$/),
  41 |       value: z.string(),
  42 |     })),
  43 |   }),
  44 | );
  45 | 
  46 | /** Reverse-conversion field validation with an indexed error path. */
  47 | export function parseMarcJsonField(value: unknown, index: number): MarcJsonField {
  48 |   const header = fieldHeaderSchema.safeParse(value);
  49 |   if (!header.success) {
  50 |     throw new Error(`Некорректный объект или code у fields[${index}].`);
  51 |   }
  52 | 
  53 |   // The tag determines the kind, even when the object contains mixed properties.
  54 |   const schema = header.data.code.startsWith("00")
  55 |     ? marcJsonControlFieldSchema
  56 |     : marcJsonDataFieldSchema;
  57 |   const result = schema.safeParse(value);
  58 |   if (!result.success) {
  59 |     const details = result.error.issues.map((issue) => {
  60 |       const path = issue.path.reduce<string>(
  61 |         (path, part) => typeof part === "number"
  62 |           ? `${path}[${part}]`
  63 |           : `${path}.${String(part)}`,
  64 |         `fields[${index}]`,
  65 |       );
  66 |       return `${path}: ${issue.message}`;
  67 |     });
  68 |     throw new Error(details.join("; "));
  69 |   }
  70 |   return result.data;
  71 | }
```

## src/marc-json-file-converter.ts

SHA-256: `c133918133bd7e571345c0f13a790b5150daaf2fcdef7895fb0ffa51c3ce4131`

```text
   1 | import { AlephSequentialMarcParser } from "./aleph-sequential-parser.js";
   2 | import { Iso2709MarcParser } from "./marc-parser.js";
   3 | import { MarcRecordValidator } from "./marc-validator.js";
   4 | import { randomUUID } from "node:crypto";
   5 | import { once } from "node:events";
   6 | import { createReadStream, createWriteStream } from "node:fs";
   7 | import { open, rename, unlink } from "node:fs/promises";
   8 | import { basename, dirname, extname, join } from "node:path";
   9 | import { pipeline } from "node:stream/promises";
  10 | import { MarcAlephSequentialSerializer } from "./marc-aleph-sequential-serializer.js";
  11 | import { MarcIsoSerializer } from "./marc-iso-serializer.js";
  12 | import { MarcJsonToIsoTransform } from "./marc-json-to-iso-transform.js";
  13 | import type {
  14 |   MarcProcessingLogger,
  15 |   MarcProcessingSummary,
  16 | } from "./marc-processing-logger.js";
  17 | 
  18 | export const ISO_EXTENSION = ".mrc";
  19 | export const ALEPH_EXTENSION = ".dat";
  20 | const DEFAULT_CHUNK_SIZE = 64 * 1024;
  21 | 
  22 | export interface ConvertMarcJsonFileOptions {
  23 |   readonly encoding: string;
  24 |   readonly inputPath: string;
  25 |   readonly outputPath: string;
  26 |   readonly logger?: MarcProcessingLogger;
  27 |   readonly chunkSize?: number;
  28 | }
  29 | 
  30 | export async function convertMarcJsonFile(
  31 |   options: ConvertMarcJsonFileOptions,
  32 | ): Promise<MarcProcessingSummary> {
  33 |   const {
  34 |     encoding,
  35 |     inputPath,
  36 |     outputPath,
  37 |     logger,
  38 |     chunkSize = DEFAULT_CHUNK_SIZE,
  39 |   } = options;
  40 |   const resolvedOutputFormat = resolveOutputFormat(inputPath);
  41 |   const binaryOutputPath =
  42 |     resolvedOutputFormat === "aleph-sequential"
  43 |       ? addAlephExtension(outputPath)
  44 |       : addIsoExtension(outputPath);
  45 | 
  46 |   const validationErrorsPath = `${binaryOutputPath}.validation-errors.ndjson`;
  47 |   if (inputPath === binaryOutputPath || inputPath === validationErrorsPath) {
  48 |     throw new Error("Входной и выходной файлы должны отличаться.");
  49 |   }
  50 | 
  51 |   const temporaryOutputPath = createTemporaryOutputPath(binaryOutputPath);
  52 |   const serializer = resolvedOutputFormat === "aleph-sequential"
  53 |     ? new MarcAlephSequentialSerializer(encoding) : new MarcIsoSerializer(encoding);
  54 |   const temporaryErrorsPath = createTemporaryOutputPath(validationErrorsPath);
  55 |   const errorsFile = await open(temporaryErrorsPath, "wx");
  56 |   const reportLogger: MarcProcessingLogger = {
  57 |     async logValidationResult(result, context) {
  58 |       if (!result.valid) {
  59 |         await errorsFile.writeFile(JSON.stringify({ ...context, errors: result.errors }) + "\n");
  60 |       }
  61 |       await logger?.logValidationResult(result, context);
  62 |     },
  63 |     logParsingError: (error, context) => logger?.logParsingError(error, context),
  64 |     logSummary: (summary) => logger?.logSummary(summary),
  65 |     logFatalError: (error) => logger?.logFatalError(error),
  66 |   };
  67 |   const transform = new MarcJsonToIsoTransform(
  68 |     serializer, reportLogger,
  69 |     resolvedOutputFormat === "aleph-sequential"
  70 |       ? new AlephSequentialMarcParser() : new Iso2709MarcParser(),
  71 |     new MarcRecordValidator(encoding),
  72 |   );
  73 |   const inputStream = createReadStream(inputPath, {
  74 |     highWaterMark: chunkSize,
  75 |   });
  76 |   const startedAt = process.hrtime.bigint();
  77 |   let outputWasRenamed = false;
  78 | 
  79 |   try {
  80 |     await once(inputStream, "open");
  81 |     await pipeline(
  82 |       inputStream,
  83 |       transform,
  84 |       createWriteStream(temporaryOutputPath, { flags: "wx" }),
  85 |     );
  86 |     await errorsFile.close();
  87 |     if (transform.statistics.validationErrors > 0) {
  88 |       await rename(temporaryErrorsPath, validationErrorsPath);
  89 |     } else {
  90 |       await removeTemporaryFile(temporaryErrorsPath);
  91 |       await removeTemporaryFile(validationErrorsPath);
  92 |     }
  93 |     await rename(temporaryOutputPath, binaryOutputPath);
  94 |     outputWasRenamed = true;
  95 | 
  96 |     const summary: MarcProcessingSummary = {
  97 |       ...transform.statistics,
  98 |       durationMilliseconds: elapsedMilliseconds(startedAt),
  99 |       outputPath: binaryOutputPath,
 100 |       ...(transform.statistics.validationErrors > 0 ? { validationErrorsPath } : {}),
 101 |     };
 102 |     await logger?.logSummary(summary);
 103 |     return summary;
 104 |   } catch (error) {
 105 |     await errorsFile.close();
 106 |     await removeTemporaryFile(temporaryErrorsPath);
 107 |     if (!outputWasRenamed) {
 108 |       await removeTemporaryFile(temporaryOutputPath);
 109 |     }
 110 |     throw error;
 111 |   }
 112 | }
 113 | 
 114 | export function addIsoExtension(outputPath: string): string {
 115 |   const extension = extname(outputPath).toLowerCase();
 116 |   if (extension === ".mrc" || extension === ".iso") {
 117 |     return outputPath;
 118 |   }
 119 |   return extension === ALEPH_EXTENSION
 120 |     ? `${outputPath.slice(0, -extension.length)}${ISO_EXTENSION}`
 121 |     : `${outputPath}${ISO_EXTENSION}`;
 122 | }
 123 | 
 124 | export function addAlephExtension(outputPath: string): string {
 125 |   const extension = extname(outputPath).toLowerCase();
 126 |   if (extension === ALEPH_EXTENSION) {
 127 |     return outputPath;
 128 |   }
 129 |   return extension === ".mrc" || extension === ".iso"
 130 |     ? `${outputPath.slice(0, -extension.length)}${ALEPH_EXTENSION}`
 131 |     : `${outputPath}${ALEPH_EXTENSION}`;
 132 | }
 133 | 
 134 | function resolveOutputFormat(inputPath: string): "iso2709" | "aleph-sequential" {
 135 |   const filename = basename(inputPath).toLowerCase();
 136 |   if (/\.aleph\.(?:json|ndjson)$/.test(filename)) {
 137 |     return "aleph-sequential";
 138 |   }
 139 |   if (/\.iso\.(?:json|ndjson)$/.test(filename)) {
 140 |     return "iso2709";
 141 |   }
 142 | 
 143 |   throw new Error(
 144 |     "Имя входного JSON должно заканчиваться на .iso.json, .iso.ndjson, " +
 145 |       ".aleph.json или .aleph.ndjson.",
 146 |   );
 147 | }
 148 | 
 149 | function createTemporaryOutputPath(outputPath: string): string {
 150 |   return join(
 151 |     dirname(outputPath),
 152 |     `.${basename(outputPath)}.${process.pid}-${randomUUID()}.tmp`,
 153 |   );
 154 | }
 155 | 
 156 | async function removeTemporaryFile(path: string): Promise<void> {
 157 |   try {
 158 |     await unlink(path);
 159 |   } catch (error) {
 160 |     if (
 161 |       !(
 162 |         error instanceof Error &&
 163 |         "code" in error &&
 164 |         (error as NodeJS.ErrnoException).code === "ENOENT"
 165 |       )
 166 |     ) {
 167 |       throw error;
 168 |     }
 169 |   }
 170 | }
 171 | 
 172 | function elapsedMilliseconds(startedAt: bigint): number {
 173 |   return Number(process.hrtime.bigint() - startedAt) / 1_000_000;
 174 | }
```

## src/marc-json-to-iso-transform.ts

SHA-256: `faf9d6c618f7f1dab49c33c906aca52d87a31713fafc26db6bec5135d7424c17`

```text
   1 | import { Iso2709MarcParser, type MarcParser } from "./marc-parser.js";
   2 | import { MarcRecordValidator, type MarcValidator } from "./marc-validator.js";
   3 | import { StringDecoder } from "node:string_decoder";
   4 | import { Transform, type TransformCallback } from "node:stream";
   5 | import type { MarcProcessingLogger, MarcProcessingStatistics } from "./marc-processing-logger.js";
   6 | 
   7 | export interface MarcBinarySerializer {
   8 |   serialize(value: unknown): Buffer;
   9 | }
  10 | 
  11 | /** Converts one compact MARC-JSON object per line to a binary MARC container. */
  12 | export class MarcJsonToIsoTransform extends Transform {
  13 |   private readonly decoder = new StringDecoder("utf8");
  14 |   private pending = "";
  15 |   private lineNumber = 0;
  16 |   private recordsProcessed = 0;
  17 |   private inputBytes = 0;
  18 | 
  19 |   private recordsWithValidationErrors = 0;
  20 |   private validationErrors = 0;
  21 |   private byteOffset = 0;
  22 | 
  23 |   constructor(
  24 |     private readonly serializer: MarcBinarySerializer,
  25 |     private readonly logger?: MarcProcessingLogger,
  26 |     private readonly parser: MarcParser = new Iso2709MarcParser(),
  27 |     private readonly validator: MarcValidator = new MarcRecordValidator(),
  28 |   ) {
  29 |     super();
  30 |   }
  31 | 
  32 |   get statistics(): MarcProcessingStatistics {
  33 |     return {
  34 |       recordsProcessed: this.recordsProcessed,
  35 |       validRecords: this.recordsProcessed - this.recordsWithValidationErrors,
  36 |       recordsWithValidationErrors: this.recordsWithValidationErrors,
  37 |       recordsWithParsingErrors: 0,
  38 |       validationErrors: this.validationErrors,
  39 |       inputBytes: this.inputBytes,
  40 |     };
  41 |   }
  42 | 
  43 |   override _transform(
  44 |     chunk: Buffer,
  45 |     _encoding: BufferEncoding,
  46 |     callback: TransformCallback,
  47 |   ): void {
  48 |     this.inputBytes += chunk.length;
  49 |     this.pending += this.decoder.write(chunk);
  50 |     void this.processCompleteLines().then(() => callback(), error => callback(toError(error)));
  51 |   }
  52 | 
  53 |   override _flush(callback: TransformCallback): void {
  54 |     this.pending += this.decoder.end();
  55 |     void this.processLine(this.pending).then(() => callback(), error => callback(toError(error)));
  56 |   }
  57 | 
  58 |   private async processCompleteLines(): Promise<void> {
  59 |     let newline = this.pending.indexOf("\n");
  60 |     while (newline !== -1) {
  61 |       const line = this.pending.slice(0, newline + 1);
  62 |       this.pending = this.pending.slice(newline + 1);
  63 |       await this.processLine(line);
  64 |       newline = this.pending.indexOf("\n");
  65 |     }
  66 |   }
  67 | 
  68 |   private async processLine(line: string): Promise<void> {
  69 |     const byteOffset = this.byteOffset;
  70 |     this.byteOffset += Buffer.byteLength(line, "utf8");
  71 |     this.lineNumber += 1;
  72 |     if (line.trim().length === 0) {
  73 |       return;
  74 |     }
  75 | 
  76 |     let value: unknown;
  77 |     try {
  78 |       value = JSON.parse(line);
  79 |     } catch (error) {
  80 |       throw new Error(
  81 |         `Строка ${this.lineNumber}: некорректный JSON: ${toError(error).message}`,
  82 |       );
  83 |     }
  84 | 
  85 |     try {
  86 |       const output = this.serializer.serialize(value);
  87 |       const result = this.validator.validate(this.parser.parse(output));
  88 |       await this.logger?.logValidationResult(result, {
  89 |         recordIndex: this.recordsProcessed, byteOffset,
  90 |       });
  91 |       if (!result.valid) {
  92 |         this.recordsWithValidationErrors += 1;
  93 |         this.validationErrors += result.errors.length;
  94 |       }
  95 |       this.push(output);
  96 |     } catch (error) {
  97 |       throw new Error(`Строка ${this.lineNumber}: ${toError(error).message}`);
  98 |     }
  99 |     this.recordsProcessed += 1;
 100 |   }
 101 | }
 102 | 
 103 | function toError(error: unknown): Error {
 104 |   return error instanceof Error ? error : new Error(String(error));
 105 | }
```

## src/marc-json-transform.ts

SHA-256: `8e626039bcbd4937d4ab266dcb4cef6986071eed2778e99f7762d49f7dc9396b`

```text
   1 | import { Transform, type TransformCallback } from "node:stream";
   2 | import type { MarcParser } from "./marc-parser.js";
   3 | import type {
   4 |   MarcProcessingLogger,
   5 |   MarcProcessingStatistics,
   6 | } from "./marc-processing-logger.js";
   7 | import type { MarcRecordContext } from "./marc-record-processor.js";
   8 | import type {
   9 |   MarcJsonRecord,
  10 |   MarcRecordSerializer,
  11 | } from "./marc-json-serializer.js";
  12 | import type { MarcValidator } from "./marc-validator.js";
  13 | 
  14 | export class MarcJsonTransform extends Transform {
  15 |   private recordIndex = 0;
  16 |   private byteOffset = 0;
  17 |   private validRecords = 0;
  18 |   private recordsWithValidationErrors = 0;
  19 |   private recordsWithParsingErrors = 0;
  20 |   private validationErrors = 0;
  21 | 
  22 |   constructor(
  23 |     private readonly parser: MarcParser,
  24 |     private readonly validator: MarcValidator,
  25 |     private readonly serializer: MarcRecordSerializer<MarcJsonRecord>,
  26 |     private readonly logger?: MarcProcessingLogger,
  27 |   ) {
  28 |     super();
  29 |   }
  30 | 
  31 |   get statistics(): MarcProcessingStatistics {
  32 |     return {
  33 |       recordsProcessed: this.recordIndex,
  34 |       validRecords: this.validRecords,
  35 |       recordsWithValidationErrors: this.recordsWithValidationErrors,
  36 |       recordsWithParsingErrors: this.recordsWithParsingErrors,
  37 |       validationErrors: this.validationErrors,
  38 |       inputBytes: this.byteOffset,
  39 |     };
  40 |   }
  41 | 
  42 |   override _transform(
  43 |     chunk: Buffer,
  44 |     _encoding: BufferEncoding,
  45 |     callback: TransformCallback,
  46 |   ): void {
  47 |     void this.convertRecord(chunk).then(
  48 |       (output) => callback(null, output),
  49 |       (error: unknown) => callback(toError(error)),
  50 |     );
  51 |   }
  52 | 
  53 |   private async convertRecord(recordBuffer: Buffer): Promise<string | undefined> {
  54 |     const context: MarcRecordContext = {
  55 |       recordIndex: this.recordIndex,
  56 |       byteOffset: this.byteOffset,
  57 |     };
  58 |     let record;
  59 | 
  60 |     try {
  61 |       record = this.parser.parse(recordBuffer);
  62 |     } catch (error) {
  63 |       await this.logger?.logParsingError(toError(error), context);
  64 | 
  65 |       this.recordsWithParsingErrors += 1;
  66 |       throw error;
  67 |     }
  68 | 
  69 |     const validationResult = this.validator.validate(record);
  70 | 
  71 |     await this.logger?.logValidationResult(validationResult, context);
  72 | 
  73 |     const serializedRecord = JSON.stringify(
  74 |       this.serializer.serialize(record),
  75 |     );
  76 |     if (validationResult.valid) {
  77 |       this.validRecords += 1;
  78 |     } else {
  79 |       this.recordsWithValidationErrors += 1;
  80 |       this.validationErrors += validationResult.errors.length;
  81 |     }
  82 | 
  83 |     return this.finishRecord(serializedRecord, recordBuffer.length);
  84 |   }
  85 | 
  86 |   private finishRecord(
  87 |     serializedRecord: string,
  88 |     recordByteLength: number,
  89 |   ): string | undefined {
  90 |     this.recordIndex += 1;
  91 |     this.byteOffset += recordByteLength;
  92 | 
  93 |     return `${serializedRecord}\n`;
  94 |   }
  95 | }
  96 | 
  97 | function toError(error: unknown): Error {
  98 |   return error instanceof Error ? error : new Error(String(error));
  99 | }
```

## src/marc-parser.ts

SHA-256: `85c4fbda7573017b7131cea16cacba126af63da1059c99f91975e722063c1e84`

```text
   1 | import type {
   2 |   MarcControlField,
   3 |   MarcDataField,
   4 |   MarcDirectoryEntry,
   5 |   MarcField,
   6 |   MarcLeader,
   7 |   MarcRawField,
   8 |   MarcRecord,
   9 |   MarcSubfield,
  10 | } from "./marc-record.js";
  11 | 
  12 | const LEADER_LENGTH = 24;
  13 | const TAG_LENGTH = 3;
  14 | const FIELD_TERMINATOR = 0x1e;
  15 | const SUBFIELD_DELIMITER = 0x1f;
  16 | const INDICATOR_COUNT = 2;
  17 | 
  18 | export interface MarcParser {
  19 |   parse(record: Buffer): MarcRecord;
  20 | }
  21 | 
  22 | export class Iso2709MarcParser implements MarcParser {
  23 |   parse(record: Buffer): MarcRecord {
  24 |     if (record.length < LEADER_LENGTH) {
  25 |       throw new Error(
  26 |         `Недостаточно данных для Leader: получено ${record.length} байт, требуется ${LEADER_LENGTH}.`,
  27 |       );
  28 |     }
  29 | 
  30 |     const rawLeader = record.subarray(0, LEADER_LENGTH).toString("ascii");
  31 |     const leader = parseLeader(rawLeader);
  32 |     if (parseDecimal(leader.recordLength, "recordLength") !== record.length) {
  33 |       throw new Error("Длина MARC-записи не соответствует Leader/00-04.");
  34 |     }
  35 |     if (record.at(-1) !== 0x1d) {
  36 |       throw new Error("MARC-запись не заканчивается разделителем 0x1D.");
  37 |     }
  38 |     const baseAddressOfData = parseDecimal(
  39 |       leader.baseAddressOfData,
  40 |       "baseAddressOfData",
  41 |     );
  42 |     const directory = parseDirectory(record, leader, baseAddressOfData);
  43 |     const rawFields = parseRawFields(record, directory, baseAddressOfData);
  44 | 
  45 |     return {
  46 |       byteLength: record.length,
  47 |       leader,
  48 |       directory,
  49 |       fields: rawFields.map(parseField),
  50 |     };
  51 |   }
  52 | }
  53 | 
  54 | function parseLeader(raw: string): MarcLeader {
  55 |   return {
  56 |     raw,
  57 |     recordLength: raw.slice(0, 5),
  58 |     recordStatus: raw.slice(5, 6),
  59 |     typeOfRecord: raw.slice(6, 7),
  60 |     bibliographicLevel: raw.slice(7, 8),
  61 |     typeOfControl: raw.slice(8, 9),
  62 |     characterCodingScheme: raw.slice(9, 10),
  63 |     indicatorCount: raw.slice(10, 11),
  64 |     subfieldCodeCount: raw.slice(11, 12),
  65 |     baseAddressOfData: raw.slice(12, 17),
  66 |     encodingLevel: raw.slice(17, 18),
  67 |     descriptiveCatalogingForm: raw.slice(18, 19),
  68 |     multipartResourceRecordLevel: raw.slice(19, 20),
  69 |     lengthOfFieldPortion: raw.slice(20, 21),
  70 |     lengthOfStartingCharacterPositionPortion: raw.slice(21, 22),
  71 |     lengthOfImplementationDefinedPortion: raw.slice(22, 23),
  72 |     undefinedEntryMapCharacter: raw.slice(23, 24),
  73 |   };
  74 | }
  75 | 
  76 | function parseDirectory(
  77 |   record: Buffer,
  78 |   leader: MarcLeader,
  79 |   baseAddressOfData: number,
  80 | ): MarcDirectoryEntry[] {
  81 |   if (baseAddressOfData <= LEADER_LENGTH || baseAddressOfData > record.length) {
  82 |     throw new Error(
  83 |       `Некорректный baseAddressOfData: ${baseAddressOfData}.`,
  84 |     );
  85 |   }
  86 | 
  87 |   const directoryEnd = baseAddressOfData - 1;
  88 | 
  89 |   if (record[directoryEnd] !== FIELD_TERMINATOR) {
  90 |     throw new Error(
  91 |       `Directory не заканчивается разделителем 0x1E по позиции ${directoryEnd}.`,
  92 |     );
  93 |   }
  94 | 
  95 |   const fieldLengthSize = parseDecimal(
  96 |     leader.lengthOfFieldPortion,
  97 |     "lengthOfFieldPortion",
  98 |   );
  99 |   const startingPositionSize = parseDecimal(
 100 |     leader.lengthOfStartingCharacterPositionPortion,
 101 |     "lengthOfStartingCharacterPositionPortion",
 102 |   );
 103 |   const implementationDefinedSize = parseDecimal(
 104 |     leader.lengthOfImplementationDefinedPortion,
 105 |     "lengthOfImplementationDefinedPortion",
 106 |   );
 107 |   const entryLength =
 108 |     TAG_LENGTH +
 109 |     fieldLengthSize +
 110 |     startingPositionSize +
 111 |     implementationDefinedSize;
 112 |   const rawDirectory = record.subarray(LEADER_LENGTH, directoryEnd);
 113 | 
 114 |   if (rawDirectory.length % entryLength !== 0) {
 115 |     throw new Error(
 116 |       `Длина Directory ${rawDirectory.length} не кратна длине записи ${entryLength}.`,
 117 |     );
 118 |   }
 119 | 
 120 |   const entries: MarcDirectoryEntry[] = [];
 121 | 
 122 |   for (let offset = 0; offset < rawDirectory.length; offset += entryLength) {
 123 |     const raw = rawDirectory
 124 |       .subarray(offset, offset + entryLength)
 125 |       .toString("ascii");
 126 |     const fieldLengthEnd = TAG_LENGTH + fieldLengthSize;
 127 |     const startingPositionEnd = fieldLengthEnd + startingPositionSize;
 128 | 
 129 |     entries.push({
 130 |       raw,
 131 |       tag: raw.slice(0, TAG_LENGTH),
 132 |       fieldLength: raw.slice(TAG_LENGTH, fieldLengthEnd),
 133 |       startingCharacterPosition: raw.slice(
 134 |         fieldLengthEnd,
 135 |         startingPositionEnd,
 136 |       ),
 137 |       implementationDefined: raw.slice(startingPositionEnd),
 138 |     });
 139 |   }
 140 | 
 141 |   return entries;
 142 | }
 143 | 
 144 | function parseRawFields(
 145 |   record: Buffer,
 146 |   directory: readonly MarcDirectoryEntry[],
 147 |   baseAddressOfData: number,
 148 | ): MarcRawField[] {
 149 |   const ranges: { start: number; end: number }[] = [];
 150 |   const fields = directory.map((entry) => {
 151 |     const fieldLength = parseDecimal(
 152 |       entry.fieldLength,
 153 |       `Длина поля ${entry.tag}`,
 154 |     );
 155 |     const startingCharacterPosition = parseDecimal(
 156 |       entry.startingCharacterPosition,
 157 |       `Начальная позиция поля ${entry.tag}`,
 158 |     );
 159 | 
 160 |     if (fieldLength === 0) {
 161 |       throw new Error(`Длина поля ${entry.tag} не может быть равна нулю.`);
 162 |     }
 163 | 
 164 |     const fieldStart = baseAddressOfData + startingCharacterPosition;
 165 |     const fieldEnd = fieldStart + fieldLength;
 166 | 
 167 |     if (fieldStart >= record.length || fieldEnd > record.length - 1) {
 168 |       throw new Error(
 169 |         `Поле ${entry.tag} выходит за границы MARC-записи: ` +
 170 |           `позиция ${fieldStart}, длина ${fieldLength}.`,
 171 |       );
 172 |     }
 173 | 
 174 |     if (record[fieldEnd - 1] !== FIELD_TERMINATOR) {
 175 |       throw new Error(
 176 |         `Поле ${entry.tag} не заканчивается разделителем 0x1E по позиции ${fieldEnd - 1}.`,
 177 |       );
 178 |     }
 179 | 
 180 |     ranges.push({ start: fieldStart, end: fieldEnd });
 181 |     return {
 182 |       tag: entry.tag,
 183 |       raw: record.subarray(fieldStart, fieldEnd),
 184 |     };
 185 |   });
 186 |   let position = baseAddressOfData;
 187 |   for (const range of ranges.sort((a, b) => a.start - b.start)) {
 188 |     if (range.start !== position) {
 189 |       throw new Error("Границы полей Directory содержат пропуск или пересечение.");
 190 |     }
 191 |     position = range.end;
 192 |   }
 193 |   if (position !== record.length - 1) {
 194 |     throw new Error("Размер области полей не соответствует длине записи.");
 195 |   }
 196 |   return fields;
 197 | }
 198 | 
 199 | function parseField(field: MarcRawField): MarcField {
 200 |   const content = field.raw.subarray(0, -1);
 201 | 
 202 |   if (isControlField(field.tag)) {
 203 |     const controlField: MarcControlField = {
 204 |       ...field,
 205 |       kind: "control",
 206 |       value: content,
 207 |     };
 208 | 
 209 |     return controlField;
 210 |   }
 211 | 
 212 |   return parseDataField(field, content);
 213 | }
 214 | 
 215 | function isControlField(tag: string): boolean {
 216 |   // FMT is an Aleph/RSL service field. It has no indicators or subfields and
 217 |   // carries the record format (BK, CR, ...), so structurally it is handled in
 218 |   // the same way as a MARC control field.
 219 |   return tag.startsWith("00") || tag.toUpperCase() === "FMT";
 220 | }
 221 | 
 222 | function parseDataField(field: MarcRawField, content: Buffer): MarcDataField {
 223 |   const firstSubfieldPosition = content.indexOf(SUBFIELD_DELIMITER);
 224 |   const indicatorEnd = Math.min(
 225 |     firstSubfieldPosition === -1 ? content.length : firstSubfieldPosition,
 226 |     INDICATOR_COUNT,
 227 |   );
 228 |   const indicators = Array.from(
 229 |     content.subarray(0, indicatorEnd),
 230 |     (byte) => String.fromCharCode(byte),
 231 |   );
 232 | 
 233 |   return {
 234 |     ...field,
 235 |     kind: "data",
 236 |     indicators,
 237 |     subfields: parseSubfields(content),
 238 |   };
 239 | }
 240 | 
 241 | function parseSubfields(content: Buffer): MarcSubfield[] {
 242 |   const subfields: MarcSubfield[] = [];
 243 |   let delimiterPosition = content.indexOf(SUBFIELD_DELIMITER);
 244 | 
 245 |   while (delimiterPosition !== -1) {
 246 |     const nextDelimiterPosition = content.indexOf(
 247 |       SUBFIELD_DELIMITER,
 248 |       delimiterPosition + 1,
 249 |     );
 250 |     const subfieldEnd =
 251 |       nextDelimiterPosition === -1 ? content.length : nextDelimiterPosition;
 252 |     const rawSubfield = content.subarray(
 253 |       delimiterPosition + 1,
 254 |       subfieldEnd,
 255 |     );
 256 | 
 257 |     subfields.push({
 258 |       code: rawSubfield.subarray(0, 1).toString("latin1"),
 259 |       value: rawSubfield.subarray(1),
 260 |     });
 261 | 
 262 |     delimiterPosition = nextDelimiterPosition;
 263 |   }
 264 | 
 265 |   return subfields;
 266 | }
 267 | 
 268 | function parseDecimal(value: string, name: string): number {
 269 |   if (!/^\d+$/.test(value)) {
 270 |     throw new Error(
 271 |       `${name} должно содержать только цифры: ${JSON.stringify(value)}.`,
 272 |     );
 273 |   }
 274 | 
 275 |   return Number(value);
 276 | }
```

## src/marc-validator.ts

SHA-256: `5be30b6cc738b9f1a7a7434511d8247fe1e68e671b21cbcb47966f7d81b06bcc`

```text
   1 | import { isMarcJsonFormat } from "./marc-json-serializer.js";
   2 | import type {
   3 |   MarcDataField,
   4 |   MarcRecord,
   5 |   MarcSubfield,
   6 | } from "./marc-record.js";
   7 | 
   8 | export type MarcValidationRule =
   9 |   | "FMT"
  10 |   | "RS-G3"
  11 |   | "DR-E2"
  12 |   | "VF-G3"
  13 |   | "LD-02"
  14 |   | "VF-G5"
  15 |   | "DF-G3"
  16 |   | "DF-G2"
  17 |   | "IN-G3"
  18 |   | "SF-G4";
  19 | 
  20 | export interface MarcValidationError {
  21 |   readonly rule: MarcValidationRule;
  22 |   readonly message: string;
  23 |   readonly fieldIndex?: number;
  24 |   readonly tag?: string;
  25 |   readonly indicatorIndex?: number;
  26 |   readonly subfieldIndex?: number;
  27 | }
  28 | 
  29 | export interface MarcValidationResult {
  30 |   readonly valid: boolean;
  31 |   readonly errors: readonly MarcValidationError[];
  32 | }
  33 | 
  34 | export interface MarcValidator {
  35 |   validate(record: MarcRecord): MarcValidationResult;
  36 | }
  37 | 
  38 | const MAX_RECORD_LENGTH = 99_999;
  39 | const MAX_FIELD_LENGTH = 9_999;
  40 | const REQUIRED_INDICATOR_COUNT = 2;
  41 | const VALID_TAG = /^(?:[0-9]{3}|[A-Z]{3}|[a-z]{3})$/;
  42 | const VALID_INDICATOR = /^[a-z0-9 #]$/;
  43 | const VALID_SUBFIELD_CODE = /^[a-z0-9]$/;
  44 | 
  45 | export class MarcRecordValidator implements MarcValidator {
  46 |   constructor(private readonly encoding = "utf-8") {}
  47 | 
  48 |   validate(record: MarcRecord): MarcValidationResult {
  49 |     const errors: MarcValidationError[] = [];
  50 | 
  51 |     validateRecordLength(record, errors);
  52 |     validateLeader(record, errors);
  53 |     validateDirectory(record, errors);
  54 |     validateFields(record, errors);
  55 |     record.fields.forEach((field, fieldIndex) => {
  56 |       if (field.tag.toUpperCase() === "FMT") {
  57 |         const value = new TextDecoder(this.encoding).decode(field.raw.subarray(0, -1));
  58 |         if (!isMarcJsonFormat(value)) {
  59 |           errors.push({ rule: "FMT", fieldIndex, tag: field.tag,
  60 |             message: `Неизвестное значение FMT: ${JSON.stringify(value)}.` });
  61 |         }
  62 |       }
  63 |     });
  64 | 
  65 |     return {
  66 |       valid: errors.length === 0,
  67 |       errors,
  68 |     };
  69 |   }
  70 | }
  71 | 
  72 | function validateRecordLength(
  73 |   record: MarcRecord,
  74 |   errors: MarcValidationError[],
  75 | ): void {
  76 |   if (record.byteLength > MAX_RECORD_LENGTH) {
  77 |     errors.push({
  78 |       rule: "RS-G3",
  79 |       message: `Длина записи ${record.byteLength} превышает ${MAX_RECORD_LENGTH}.`,
  80 |     });
  81 |   }
  82 | }
  83 | 
  84 | function validateLeader(
  85 |   record: MarcRecord,
  86 |   errors: MarcValidationError[],
  87 | ): void {
  88 |   const expectedLength = String(record.byteLength).padStart(5, "0");
  89 | 
  90 |   if (
  91 |     !/^\d{5}$/.test(record.leader.recordLength) ||
  92 |     record.leader.recordLength !== expectedLength
  93 |   ) {
  94 |     errors.push({
  95 |       rule: "LD-02",
  96 |       message:
  97 |         `Leader/00-04 содержит ${JSON.stringify(record.leader.recordLength)}, ` +
  98 |         `ожидалось ${JSON.stringify(expectedLength)}.`,
  99 |     });
 100 |   }
 101 | 
 102 |   if (["c", "n"].includes(record.leader.descriptiveCatalogingForm)) {
 103 |     errors.push({
 104 |       rule: "LD-02",
 105 |       message:
 106 |         `Leader/18 содержит недопустимый для схемы РГБ код ` +
 107 |         `${JSON.stringify(record.leader.descriptiveCatalogingForm)}.`,
 108 |     });
 109 |   }
 110 | 
 111 |   if (["a", "b", "c"].includes(record.leader.multipartResourceRecordLevel)) {
 112 |     errors.push({
 113 |       rule: "LD-02",
 114 |       message:
 115 |         `Leader/19 содержит недопустимый для схемы РГБ код ` +
 116 |         `${JSON.stringify(record.leader.multipartResourceRecordLevel)}.`,
 117 |     });
 118 |   }
 119 | }
 120 | 
 121 | function validateDirectory(
 122 |   record: MarcRecord,
 123 |   errors: MarcValidationError[],
 124 | ): void {
 125 |   record.directory.forEach((entry, fieldIndex) => {
 126 |     if (!VALID_TAG.test(entry.tag)) {
 127 |       errors.push({
 128 |         rule: "DR-E2",
 129 |         fieldIndex,
 130 |         tag: entry.tag,
 131 |         message: `Некорректный тег ${JSON.stringify(entry.tag)}.`,
 132 |       });
 133 |     }
 134 |   });
 135 | }
 136 | 
 137 | function validateFields(
 138 |   record: MarcRecord,
 139 |   errors: MarcValidationError[],
 140 | ): void {
 141 |   record.fields.forEach((field, fieldIndex) => {
 142 |     if (field.raw.length > MAX_FIELD_LENGTH) {
 143 |       errors.push({
 144 |         rule: "VF-G3",
 145 |         fieldIndex,
 146 |         tag: field.tag,
 147 |         message:
 148 |           `Длина поля ${field.tag} равна ${field.raw.length} ` +
 149 |           `и превышает ${MAX_FIELD_LENGTH}.`,
 150 |       });
 151 |     }
 152 | 
 153 |     if (field.kind === "data") {
 154 |       validateDataField(field, fieldIndex, errors);
 155 |     }
 156 |   });
 157 | }
 158 | 
 159 | function validateDataField(
 160 |   field: MarcDataField,
 161 |   fieldIndex: number,
 162 |   errors: MarcValidationError[],
 163 | ): void {
 164 |   if (field.indicators.length !== REQUIRED_INDICATOR_COUNT) {
 165 |     errors.push({
 166 |       rule: "DF-G2",
 167 |       fieldIndex,
 168 |       tag: field.tag,
 169 |       message:
 170 |         `Поле ${field.tag} содержит ${field.indicators.length} индикатор(а), ` +
 171 |         `ожидалось ${REQUIRED_INDICATOR_COUNT}.`,
 172 |     });
 173 |   }
 174 | 
 175 |   field.indicators.forEach((indicator, indicatorIndex) => {
 176 |     if (!VALID_INDICATOR.test(indicator)) {
 177 |       errors.push({
 178 |         rule: "IN-G3",
 179 |         fieldIndex,
 180 |         tag: field.tag,
 181 |         indicatorIndex,
 182 |         message:
 183 |           `Индикатор ${indicatorIndex + 1} поля ${field.tag} ` +
 184 |           `имеет недопустимое значение ${JSON.stringify(indicator)}.`,
 185 |       });
 186 |     }
 187 |   });
 188 | 
 189 |   if (!field.subfields.some(({ code }) => code.length === 1)) {
 190 |     errors.push({
 191 |       rule: "DF-G3",
 192 |       fieldIndex,
 193 |       tag: field.tag,
 194 |       message: `Поле ${field.tag} не содержит кода подполя.`,
 195 |     });
 196 |   }
 197 | 
 198 |   field.subfields.forEach((subfield, subfieldIndex) => {
 199 |     validateSubfieldCode(
 200 |       field,
 201 |       subfield,
 202 |       fieldIndex,
 203 |       subfieldIndex,
 204 |       errors,
 205 |     );
 206 |   });
 207 | }
 208 | 
 209 | function validateSubfieldCode(
 210 |   field: MarcDataField,
 211 |   subfield: MarcSubfield,
 212 |   fieldIndex: number,
 213 |   subfieldIndex: number,
 214 |   errors: MarcValidationError[],
 215 | ): void {
 216 |   if (VALID_SUBFIELD_CODE.test(subfield.code)) {
 217 |     return;
 218 |   }
 219 | 
 220 |   const message =
 221 |     `Подполе ${subfieldIndex + 1} поля ${field.tag} имеет ` +
 222 |     `недопустимый код ${JSON.stringify(subfield.code)}.`;
 223 | 
 224 |   errors.push({
 225 |     rule: "VF-G5",
 226 |     fieldIndex,
 227 |     tag: field.tag,
 228 |     subfieldIndex,
 229 |     message,
 230 |   });
 231 |   errors.push({
 232 |     rule: "SF-G4",
 233 |     fieldIndex,
 234 |     tag: field.tag,
 235 |     subfieldIndex,
 236 |     message,
 237 |   });
 238 | }
```

## test/marc-json-field-schema.test.ts

SHA-256: `c7af1caac8d16b801c8c7e0f62e2aea93b54d27aecd8794064f2a928c9de0e5c`

```text
   1 | import assert from "node:assert/strict";
   2 | import test from "node:test";
   3 | import { MarcIsoSerializer } from "../src/marc-iso-serializer.ts";
   4 | import { MarcAlephSequentialSerializer } from "../src/marc-aleph-sequential-serializer.ts";
   5 | import { parseMarcJsonField } from "../src/marc-json-field-schema.ts";
   6 | 
   7 | const control = { code: "001", value: "123" };
   8 | const data = {
   9 |   code: "245", ind1: "0", ind2: "0",
  10 |   subfields: [{ code: "a", value: "Книга" }],
  11 | };
  12 | 
  13 | for (const Serializer of [MarcIsoSerializer, MarcAlephSequentialSerializer]) {
  14 |   test(`${Serializer.name}: отклоняет запрещённые свойства, включая undefined`, () => {
  15 |     const serializer = new Serializer("utf-8");
  16 |     for (const [field, key, example] of [
  17 |       [control, "ind1", " "],
  18 |       [control, "ind2", " "],
  19 |       [control, "subfields", []],
  20 |       [data, "value", "лишнее значение"],
  21 |     ] as const) {
  22 |       for (const value of [example, null, undefined]) {
  23 |         assert.throws(() => serializer.serialize({
  24 |           leader: "00000nam a2200000 i 4500",
  25 |           format: "BK",
  26 |           recordId: "000000123",
  27 |           fields: [control, { ...field, [key]: value }],
  28 |         }), (error: unknown) => {
  29 |           assert.ok(error instanceof Error);
  30 |           assert.ok(error.message.includes(`fields[1].${key}`));
  31 |           assert.match(error.message, /запрещено/);
  32 |           return true;
  33 |         });
  34 |       }
  35 |     }
  36 |   });
  37 | }
  38 | 
  39 | test("принимает обе формы и сохраняет сторонние метаданные", () => {
  40 |   for (const field of [control, data, { ...data, code: "ABC" }]) {
  41 |     const input = { ...field, label: "метаданные редактора" };
  42 |     assert.deepEqual(parseMarcJsonField(input, 0), input);
  43 |   }
  44 | });
  45 | 
  46 | test("отклоняет неполные поля и неверные значения с путём ошибки", () => {
  47 |   for (const [field, path] of [
  48 |     [null, "fields[2]"],
  49 |     [{ code: "FMT", value: "BK" }, "fields[2]"],
  50 |     [{ code: "001" }, "fields[2].value"],
  51 |     [{ ...data, ind1: undefined }, "fields[2].ind1"],
  52 |     [{ ...data, ind2: "AA" }, "fields[2].ind2"],
  53 |     [{ ...data, ind1: "<unrecognized>" }, "fields[2].ind1"],
  54 |     [{ ...data, subfields: [{ code: "a", value: 12 }] }, "fields[2].subfields[0].value"],
  55 |   ] as const) {
  56 |     assert.throws(() => parseMarcJsonField(field, 2), (error: unknown) => {
  57 |       assert.ok(error instanceof Error);
  58 |       assert.ok(error.message.includes(path), error.message);
  59 |       return true;
  60 |     });
  61 |   }
  62 | });
  63 | 
  64 | 
  65 | test("принимает структурно представимые поля с ошибками валидации", () => {
  66 |   for (const field of [
  67 |     { code: "00A", value: "123" },
  68 |     { ...data, code: "A1b", ind1: "A", subfields: [] },
  69 |     { ...data, subfields: [{ code: "A", value: "x" }] },
  70 |   ]) {
  71 |     assert.deepEqual(parseMarcJsonField(field, 0), field);
  72 |   }
  73 | });
```

## test/marc-json-file-converter.test.ts

SHA-256: `e7e3f48561a54b5007dfd6e88b09eeff83c153af3f411be9a738fc08e45a835a`

```text
   1 | import assert from "node:assert/strict";
   2 | import { mkdtemp, readFile, readdir, rm, writeFile } from "node:fs/promises";
   3 | import { tmpdir } from "node:os";
   4 | import { join } from "node:path";
   5 | import test, { type TestContext } from "node:test";
   6 | import { convertMarcFile } from "../src/marc-file-converter.ts";
   7 | import { convertMarcJsonFile } from "../src/marc-json-file-converter.ts";
   8 | import { NullMarcProcessingLogger } from "../src/marc-processing-logger.ts";
   9 | 
  10 | const jsonRecordUrl = new URL(
  11 |   "../docs/015316815/015316815.json",
  12 |   import.meta.url,
  13 | );
  14 | 
  15 | test("конвертирует несколько строк NDJSON в несколько ISO-записей", async (context) => {
  16 |   const directory = await createTemporaryDirectory(context);
  17 |   const record = JSON.stringify(JSON.parse(await readFile(jsonRecordUrl, "utf8")));
  18 |   const inputPath = join(directory, "records.iso.ndjson");
  19 |   const isoPath = join(directory, "records.mrc");
  20 |   const jsonPath = join(directory, "round-trip.json");
  21 |   await writeFile(inputPath, `${record}\n${record}\n`);
  22 | 
  23 |   const toIso = await convertMarcJsonFile({
  24 |     encoding: "utf-8",
  25 |     inputPath,
  26 |     outputPath: isoPath,
  27 |     logger: new NullMarcProcessingLogger(),
  28 |     chunkSize: 7,
  29 |   });
  30 |   const toJson = await convertMarcFile({
  31 |     encoding: "utf-8",
  32 |     inputPath: isoPath,
  33 |     outputPath: jsonPath,
  34 |     logger: new NullMarcProcessingLogger(),
  35 |     chunkSize: 11,
  36 |   });
  37 |   const lines = (await readFile(toJson.outputPath, "utf8"))
  38 |     .trimEnd()
  39 |     .split("\n");
  40 | 
  41 |   assert.equal(toIso.recordsProcessed, 2);
  42 |   assert.equal(toJson.recordsProcessed, 2);
  43 |   const original = JSON.parse(record);
  44 |   const results = lines.map((line) => JSON.parse(line));
  45 |   assert.deepEqual(
  46 |     results.map(({ leader: _leader, ...value }) => value),
  47 |     [original, original].map(({ leader: _leader, ...value }) => value),
  48 |   );
  49 | });
  50 | 
  51 | test("ошибка во второй строке не заменяет существующий ISO-файл", async (context) => {
  52 |   const directory = await createTemporaryDirectory(context);
  53 |   const record = JSON.stringify(JSON.parse(await readFile(jsonRecordUrl, "utf8")));
  54 |   const inputPath = join(directory, "records.iso.ndjson");
  55 |   const outputPath = join(directory, "records.mrc");
  56 |   await writeFile(inputPath, `${record}\n{bad json}\n`);
  57 |   await writeFile(outputPath, "previous result");
  58 | 
  59 |   await assert.rejects(
  60 |     convertMarcJsonFile({
  61 |       encoding: "utf-8",
  62 |       inputPath,
  63 |       outputPath,
  64 |     }),
  65 |     /Строка 2/,
  66 |   );
  67 |   assert.equal(await readFile(outputPath, "utf8"), "previous result");
  68 | });
  69 | 
  70 | test("отклоняет JSON без маркера исходного контейнера в имени", async (context) => {
  71 |   const directory = await createTemporaryDirectory(context);
  72 |   const inputPath = join(directory, "records.json");
  73 |   await writeFile(inputPath, "{}\n");
  74 | 
  75 |   await assert.rejects(
  76 |     convertMarcJsonFile({
  77 |       encoding: "utf-8",
  78 |       inputPath,
  79 |       outputPath: join(directory, "records"),
  80 |     }),
  81 |     /\.iso\.json.*\.aleph\.json/,
  82 |   );
  83 | });
  84 | 
  85 | test("смешанное поле во второй строке отклоняется без замены результата", async (context) => {
  86 |   const directory = await createTemporaryDirectory(context);
  87 |   const record = JSON.parse(await readFile(jsonRecordUrl, "utf8"));
  88 |   const invalidRecord = {
  89 |     ...record,
  90 |     fields: [{ code: "001", value: "123", ind1: " " }],
  91 |   };
  92 |   const inputPath = join(directory, "mixed.iso.ndjson");
  93 |   const outputPath = join(directory, "mixed.mrc");
  94 |   await writeFile(inputPath, `${JSON.stringify(record)}\n${JSON.stringify(invalidRecord)}\n`);
  95 |   await writeFile(outputPath, "previous result");
  96 | 
  97 |   await assert.rejects(convertMarcJsonFile({
  98 |     encoding: "utf-8", inputPath, outputPath,
  99 |   }), /Строка 2: fields\[0\]\.ind1:.*запрещено/);
 100 |   assert.equal(await readFile(outputPath, "utf8"), "previous result");
 101 | });
 102 | 
 103 | async function createTemporaryDirectory(context: TestContext): Promise<string> {
 104 |   const directory = await mkdtemp(join(tmpdir(), "marc-json-test-"));
 105 |   context.after(() => rm(directory, { recursive: true, force: true }));
 106 |   return directory;
 107 | }
 108 | 
 109 | for (const container of ["iso", "aleph"]) {
 110 |   test(`${container}: в обе стороны сохраняет неизвестные значения и создаёт отчёт`, async (context) => {
 111 |     const directory = await createTemporaryDirectory(context);
 112 |     const record = {
 113 |       leader: "00000nam a2200000 ca4500", format: "НЕИЗВЕСТНО", recordId: "000000123",
 114 |       fields: [
 115 |         { code: "A1b", ind1: "A", ind2: "!", subfields: [{ code: "A", value: "Книга" }] },
 116 |         { code: "245", ind1: " ", ind2: " ", subfields: [] },
 117 |       ],
 118 |     };
 119 |     const valid = { ...record, leader: "00000nam a2200000 i 4500", format: "BK", fields: [] };
 120 |     const inputPath = join(directory, `records.${container}.ndjson`);
 121 |     const line = JSON.stringify(record);
 122 |     await writeFile(inputPath, line + "\r\n" + JSON.stringify(valid) + "\n" + line);
 123 |     const reverse = await convertMarcJsonFile({
 124 |       encoding: "utf-8", inputPath, outputPath: join(directory, "result"), chunkSize: 7,
 125 |     });
 126 |     assert.equal(reverse.recordsProcessed, 3);
 127 |     assert.equal(reverse.validRecords, 1);
 128 |     assert.equal(reverse.recordsWithValidationErrors, 2);
 129 |     assert.ok(reverse.validationErrorsPath);
 130 |     const report = (await readFile(reverse.validationErrorsPath, "utf8")).trimEnd().split("\n").map(line => JSON.parse(line));
 131 |     assert.deepEqual(report.map(r => r.recordIndex), [0, 2]);
 132 |     assert.equal(report[1].byteOffset, Buffer.byteLength(line + "\r\n" + JSON.stringify(valid) + "\n"));
 133 |     const rules = report[0].errors.map(e => e.rule);
 134 |     for (const rule of ["FMT", "LD-02", "DR-E2", "IN-G3", "SF-G4", "DF-G3"]) {
 135 |       assert.ok(rules.includes(rule), rule);
 136 |     }
 137 |     const forward = await convertMarcFile({
 138 |       encoding: "utf-8", inputPath: reverse.outputPath, outputPath: join(directory, "round-trip"),
 139 |     });
 140 |     const output = (await readFile(forward.outputPath, "utf8")).trimEnd().split("\n").map(line => JSON.parse(line));
 141 |     assert.equal(output[0].format, record.format);
 142 |     assert.deepEqual(output[0].fields, record.fields);
 143 |     assert.equal(forward.recordsWithValidationErrors, 2);
 144 |     assert.ok(forward.validationErrorsPath);
 145 | 
 146 |     await writeFile(inputPath, JSON.stringify(valid));
 147 |     const clean = await convertMarcJsonFile({ encoding: "utf-8", inputPath, outputPath: join(directory, "result") });
 148 |     assert.equal(clean.validationErrorsPath, undefined);
 149 |     await assert.rejects(readFile(reverse.validationErrorsPath), { code: "ENOENT" });
 150 |   });
 151 | }
 152 | 
 153 | test("структурная ошибка после ошибки валидации удаляет временный отчёт", async (context) => {
 154 |   const directory = await createTemporaryDirectory(context);
 155 |   const inputPath = join(directory, "records.iso.json");
 156 |   const outputPath = join(directory, "result.mrc");
 157 |   const record = { leader: "00000nam a2200000 ca4500", format: "UNKNOWN", fields: [] };
 158 |   await writeFile(inputPath, JSON.stringify(record) + "\n" + JSON.stringify({ ...record, fields: [
 159 |     { code: "245", ind1: "AA", ind2: " ", subfields: [] },
 160 |   ] }));
 161 |   await writeFile(outputPath, "previous");
 162 |   await assert.rejects(convertMarcJsonFile({ encoding: "utf-8", inputPath, outputPath }), /Строка 2/);
 163 |   assert.equal(await readFile(outputPath, "utf8"), "previous");
 164 |   assert.deepEqual((await readdir(directory)).sort(), ["records.iso.json", "result.mrc"]);
 165 | });
 166 | 
 167 | for (const container of ["iso", "aleph"]) {
 168 |   test(`${container}: управляющие символы в кодах дают ошибки валидации`, async (context) => {
 169 |     const directory = await createTemporaryDirectory(context);
 170 |     const inputPath = join(directory, `records.${container}.json`);
 171 |     const record = {
 172 |       leader: "00000nam a2200000 i 4500", format: "BK", recordId: "000000123",
 173 |       fields: [
 174 |         { code: "A\u0001b", ind1: "\u0002", ind2: " ", subfields: [
 175 |           { code: "\u001e", value: "сохранено" },
 176 |         ] },
 177 |       ],
 178 |     };
 179 |     const clean = { ...record, fields: [] };
 180 |     await writeFile(inputPath, JSON.stringify(record) + "\n" + JSON.stringify(clean));
 181 |     const reverse = await convertMarcJsonFile({
 182 |       encoding: "utf-8", inputPath, outputPath: join(directory, "result"),
 183 |     });
 184 |     assert.equal(reverse.recordsProcessed, 2);
 185 |     assert.equal(reverse.recordsWithValidationErrors, 1);
 186 |     assert.ok(reverse.validationErrorsPath);
 187 |     const report = JSON.parse(await readFile(reverse.validationErrorsPath, "utf8"));
 188 |     assert.deepEqual(report.errors.map(e => e.rule), ["DR-E2", "IN-G3", "VF-G5", "SF-G4"]);
 189 | 
 190 |     const forward = await convertMarcFile({
 191 |       encoding: "utf-8", inputPath: reverse.outputPath, outputPath: join(directory, "restored"),
 192 |     });
 193 |     assert.equal(forward.recordsProcessed, 2);
 194 |     assert.equal(forward.recordsWithValidationErrors, 1);
 195 |     const restored = JSON.parse((await readFile(forward.outputPath, "utf8")).split("\n")[0]);
 196 |     assert.deepEqual(restored.fields, record.fields);
 197 |     assert.ok(forward.validationErrorsPath);
 198 |     const forwardReport = JSON.parse(await readFile(forward.validationErrorsPath, "utf8"));
 199 |     assert.deepEqual(forwardReport.errors.map(e => e.rule), ["DR-E2", "IN-G3", "VF-G5", "SF-G4"]);
 200 |   });
 201 | }
```

## test/marc-parser.test.ts

SHA-256: `dd969ae318011359b0a7a1a1ced8a7e5c928dca807d22188fae8a0cfa4a586e7`

```text
   1 | import assert from "node:assert/strict";
   2 | import { readFile } from "node:fs/promises";
   3 | import test from "node:test";
   4 | import { Iso2709MarcParser } from "../src/marc-parser.ts";
   5 | 
   6 | const recordUrl = new URL(
   7 |   "../docs/015316815/015316815.mrc",
   8 |   import.meta.url,
   9 | );
  10 | 
  11 | test("извлекает Leader из первых 24 байт MARC-записи", async () => {
  12 |   const source = await readFile(recordUrl);
  13 |   const parser = new Iso2709MarcParser();
  14 | 
  15 |   const record = parser.parse(source);
  16 | 
  17 |   assert.equal(record.byteLength, source.length);
  18 |   assert.deepEqual(record.leader, {
  19 |     raw: "01590cam a2200217 u 4500",
  20 |     recordLength: "01590",
  21 |     recordStatus: "c",
  22 |     typeOfRecord: "a",
  23 |     bibliographicLevel: "m",
  24 |     typeOfControl: " ",
  25 |     characterCodingScheme: "a",
  26 |     indicatorCount: "2",
  27 |     subfieldCodeCount: "2",
  28 |     baseAddressOfData: "00217",
  29 |     encodingLevel: " ",
  30 |     descriptiveCatalogingForm: "u",
  31 |     multipartResourceRecordLevel: " ",
  32 |     lengthOfFieldPortion: "4",
  33 |     lengthOfStartingCharacterPositionPortion: "5",
  34 |     lengthOfImplementationDefinedPortion: "0",
  35 |     undefinedEntryMapCharacter: "0",
  36 |   });
  37 | });
  38 | 
  39 | test("разбирает записи Directory", async () => {
  40 |   const source = await readFile(recordUrl);
  41 |   const parser = new Iso2709MarcParser();
  42 | 
  43 |   const record = parser.parse(source);
  44 | 
  45 |   assert.equal(record.directory.length, 16);
  46 |   assert.deepEqual(record.directory[0], {
  47 |     raw: "001001000000",
  48 |     tag: "001",
  49 |     fieldLength: "0010",
  50 |     startingCharacterPosition: "00000",
  51 |     implementationDefined: "",
  52 |   });
  53 |   assert.deepEqual(record.directory.at(-1), {
  54 |     raw: "710014301229",
  55 |     tag: "710",
  56 |     fieldLength: "0143",
  57 |     startingCharacterPosition: "01229",
  58 |     implementationDefined: "",
  59 |   });
  60 | });
  61 | 
  62 | test("извлекает сырые поля по данным Directory", async () => {
  63 |   const source = await readFile(recordUrl);
  64 |   const parser = new Iso2709MarcParser();
  65 | 
  66 |   const record = parser.parse(source);
  67 | 
  68 |   assert.equal(record.fields.length, record.directory.length);
  69 |   assert.equal(record.fields[0]?.tag, "001");
  70 |   assert.deepEqual(
  71 |     record.fields[0]?.raw,
  72 |     Buffer.from("015316815\x1e", "ascii"),
  73 |   );
  74 |   assert.equal(record.fields[8]?.tag, "245");
  75 |   assert.equal(record.fields[8]?.raw.length, 726);
  76 |   assert.equal(record.fields[8]?.raw.at(-1), 0x1e);
  77 | });
  78 | 
  79 | test("разбирает контрольное поле", async () => {
  80 |   const source = await readFile(recordUrl);
  81 |   const parser = new Iso2709MarcParser();
  82 | 
  83 |   const field = parser.parse(source).fields[0];
  84 | 
  85 |   assert.ok(field?.kind === "control");
  86 |   assert.equal(field.tag, "001");
  87 |   assert.deepEqual(field.value, Buffer.from("015316815", "ascii"));
  88 | });
  89 | 
  90 | test("разбирает индикаторы и подполя поля данных", async () => {
  91 |   const source = await readFile(recordUrl);
  92 |   const parser = new Iso2709MarcParser();
  93 | 
  94 |   const field = parser.parse(source).fields.find(({ tag }) => tag === "020");
  95 | 
  96 |   assert.ok(field?.kind === "data");
  97 |   assert.deepEqual(field.indicators, [" ", " "]);
  98 |   assert.deepEqual(
  99 |     field.subfields.map(({ code, value }) => ({
 100 |       code,
 101 |       value: value.toString("utf8"),
 102 |     })),
 103 |     [
 104 |       { code: "a", value: "978-5-8209-2783-6" },
 105 |       { code: "c", value: "500 экз." },
 106 |     ],
 107 |   );
 108 | });
 109 | 
 110 | test("проверяет границы сырого поля", async () => {
 111 |   const source = Buffer.from(await readFile(recordUrl));
 112 |   source.write("9999", 27, "ascii");
 113 | 
 114 |   const parser = new Iso2709MarcParser();
 115 | 
 116 |   assert.throws(
 117 |     () => parser.parse(source),
 118 |     /Поле 001 выходит за границы MARC-записи/,
 119 |   );
 120 | });
 121 | 
 122 | test("проверяет завершающий разделитель сырого поля", async () => {
 123 |   const source = Buffer.from(await readFile(recordUrl));
 124 |   const baseAddressOfData = Number(source.subarray(12, 17).toString("ascii"));
 125 |   const firstFieldLength = Number(source.subarray(27, 31).toString("ascii"));
 126 |   source[baseAddressOfData + firstFieldLength - 1] = 0x20;
 127 | 
 128 |   const parser = new Iso2709MarcParser();
 129 | 
 130 |   assert.throws(
 131 |     () => parser.parse(source),
 132 |     /Поле 001 не заканчивается разделителем 0x1E/,
 133 |   );
 134 | });
 135 | 
 136 | test("проверяет завершающий разделитель Directory", async () => {
 137 |   const source = Buffer.from(await readFile(recordUrl));
 138 |   const baseAddressOfData = Number(source.subarray(12, 17).toString("ascii"));
 139 |   source[baseAddressOfData - 1] = 0x20;
 140 | 
 141 |   const parser = new Iso2709MarcParser();
 142 | 
 143 |   assert.throws(
 144 |     () => parser.parse(source),
 145 |     /Directory не заканчивается разделителем 0x1E/,
 146 |   );
 147 | });
 148 | 
 149 | test("отклоняет данные короче Leader", () => {
 150 |   const parser = new Iso2709MarcParser();
 151 | 
 152 |   assert.throws(
 153 |     () => parser.parse(Buffer.alloc(23)),
 154 |     /Недостаточно данных для Leader/,
 155 |   );
 156 | });
 157 | 
 158 | test("отклоняет несовпадение длины записи и Leader", async () => {
 159 |   const source = Buffer.from(await readFile(recordUrl));
 160 |   source.write("01591", 0, "ascii");
 161 |   assert.throws(() => new Iso2709MarcParser().parse(source), /Длина MARC-записи/);
 162 | });
 163 | 
 164 | test("отклоняет пересекающиеся поля Directory", async () => {
 165 |   const source = Buffer.from(await readFile(recordUrl));
 166 |   // Make the second entry reference the exact same bytes as the first.
 167 |   source.copy(source, 39, 27, 36);
 168 |   assert.throws(() => new Iso2709MarcParser().parse(source), /пропуск или пересечение/);
 169 | });
 170 | 
 171 | test("отклоняет длину поля, захватывающую следующее поле", async () => {
 172 |   const source = Buffer.from(await readFile(recordUrl));
 173 |   const first = Number(source.subarray(27, 31).toString());
 174 |   const second = Number(source.subarray(39, 43).toString());
 175 |   source.write(String(first + second).padStart(4, "0"), 27, "ascii");
 176 |   assert.throws(() => new Iso2709MarcParser().parse(source), /пропуск или пересечение/);
 177 | });
```
