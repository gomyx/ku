# jiwim

I wrote jiwim after the third time manifest scorecard in version strings broke a release; it is one TypeScript file.

jiwim - manifest scorecard for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

It is easy to assume this is solved. It is not: numeric pre-release identifiers compare numerically, others lexically, while build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:gomyx/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jiwim sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version.

## Sample output

```
jiwim [pass] version #1: numeric pre-release identifiers compare numerically, others 
jiwim [repair] version #2: build metadata after + is ignored for precedence
jiwim [note] version #3: leading zeros in numeric fields are invalid
jiwim [note] version #4: caret ranges treat 0.x versions differently from 1.x and abo
jiwim [repair] version #5: a leading v is common in tags but not part of the semver gra
jiwim [repair] version #6: pre-release versions sort before the release with the same c
jiwim [repair] version #7: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

jiwim only handles manifest scorecard for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
