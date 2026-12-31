# wurab

I wrote wurab after the third time century verdict in dates and durations broke a release; it is one TypeScript file.

wurab - century verdict for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:gomyx/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wurab sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |

## What it catches

- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
wurab [note] timestamp #1: time zone abbreviations like CST are ambiguous across region
wurab [pass] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
wurab [pass] timestamp #3: adding a month to January 31 has no single right answer
wurab [repair] timestamp #4: leap seconds exist in UTC but most systems ignore them
wurab [pass] timestamp #5: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

wurab only handles century verdict for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
