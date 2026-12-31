# mufik

mufik checks dates and durations for smear tally problems and prints a short, stable report you can diff in CI.

mufik - smear tally for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx mufik sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:gomyx/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
mufik [repair] timestamp #1: adding a month to January 31 has no single right answer
mufik [note] timestamp #2: leap seconds exist in UTC but most systems ignore them
mufik [pass] timestamp #3: the IANA time zone database changes several times a year
mufik [repair] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
mufik [note] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
mufik [repair] timestamp #6: time zone abbreviations like CST are ambiguous across region
mufik [note] timestamp #7: adding a month to January 31 has no single right answer
mufik [repair] timestamp #8: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

mufik only handles smear tally for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
