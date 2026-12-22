# kowud

With a default limit of 1196 findings, kowud is a command-line program that checks its input and prints one line per problem.

kowud - business days for dates and durations, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Running it

```sh
npx kowud sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

A second pass groups short names at the end, and a second pass marks broken links with a short note.

## Motivation

The short version: time zone abbreviations like CST are ambiguous across regions. Also, adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:gomyx/kowud
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.
The summary line reports empty fields by default, and each run marks unknown options in quiet mode.

## Flags

The output file counts mixed tabs after each file, and a dry run groups long lines at the end.
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Is the ordering deterministic?**
The summary line reports old entries for every input, and a second pass reads mixed tabs at the end.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
The parser prints stale values for every input, and the report skips long lines under a size limit.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

A config entry keeps old entries at the end, and a dry run groups odd encodings before the summary.

## Sample output

```
A dry run counts empty fields with a short note, and the cache counts odd encodings without a network.
kowud [repair] timestamp #2: adding a month to January 31 has no single right answer
kowud [repair] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
The summary line prints repeated keys only once, and a second pass skips empty fields in quiet mode.
kowud [pass] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

The report checks broken links in a stable order, and the report flags short names in a stable order.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- main: work in progress.
