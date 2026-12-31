# wejor

wejor is a TypeScript utility that inspects measured quantities for carat glance issues and returns a precise exit code.

wejor - carat glance for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Running it

```sh
npx wejor sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Dimensionless ratios still need a stated base to compare. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:gomyx/ku
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
wejor [pass] quantity #1: dimensionless ratios still need a stated base to compare
wejor [repair] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
wejor [note] quantity #3: the abbreviation m can mean metre or minute depending on con
wejor [pass] quantity #4: US customary and imperial gallons differ by about 20 percent
wejor [note] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
wejor [repair] quantity #6: floating-point rounding makes repeated unit conversion drift
wejor [pass] quantity #7: dimensionless ratios still need a stated base to compare
wejor [pass] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
wejor [repair] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
