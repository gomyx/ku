# wuluc

wuluc is a TypeScript utility that inspects measured quantities for calorie hygiene issues and returns a precise exit code.

wuluc - calorie hygiene for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

It is easy to assume this is solved. It is not: the abbreviation m can mean metre or minute depending on context, while US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:gomyx/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wuluc sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |

## What it catches

- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
wuluc [repair] quantity #1: the abbreviation m can mean metre or minute depending on con
wuluc [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
wuluc [pass] quantity #3: dimensionless ratios still need a stated base to compare
wuluc [repair] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
wuluc [pass] quantity #5: floating-point rounding makes repeated unit conversion drift
wuluc [pass] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
wuluc [pass] quantity #7: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
