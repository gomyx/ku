# kifev

kifev exists because stopwatch rating on dates and durations kept going wrong in our scripts.

kifev - stopwatch rating for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Getting it

```sh
npm install github:gomyx/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kifev sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: the IANA time zone database changes several times a year. Also, leap seconds exist in UTC but most systems ignore them.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
kifev [repair] timestamp #1: the IANA time zone database changes several times a year
kifev [pass] timestamp #2: leap seconds exist in UTC but most systems ignore them
kifev [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
kifev [pass] timestamp #4: time zone abbreviations like CST are ambiguous across region
kifev [note] timestamp #5: adding a month to January 31 has no single right answer
kifev [pass] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
kifev [note] timestamp #7: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
