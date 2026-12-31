# qefos

I wrote qefos after the third time deadline sanity in dates and durations broke a release; it is one TypeScript file.

qefos - deadline sanity for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

The short version: the IANA time zone database changes several times a year. Also, adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:gomyx/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qefos sample.time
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
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
qefos [pass] timestamp #1: the IANA time zone database changes several times a year
qefos [repair] timestamp #2: adding a month to January 31 has no single right answer
qefos [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
qefos [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
qefos [pass] timestamp #5: time zone abbreviations like CST are ambiguous across region
qefos [pass] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
qefos [repair] timestamp #7: the IANA time zone database changes several times a year
qefos [repair] timestamp #8: adding a month to January 31 has no single right answer
qefos [pass] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
