# nosob

nosob checks dates and durations for agenda roster problems and prints a short, stable report you can diff in CI.

nosob - agenda roster for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Getting it

```sh
npm install github:gomyx/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx nosob sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: leap seconds exist in UTC but most systems ignore them. Also, epoch timestamps can be seconds, milliseconds or microseconds.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer.

## Sample output

```
nosob [repair] timestamp #1: leap seconds exist in UTC but most systems ignore them
nosob [repair] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
nosob [pass] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
nosob [repair] timestamp #4: the IANA time zone database changes several times a year
nosob [pass] timestamp #5: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

nosob only handles agenda roster for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
