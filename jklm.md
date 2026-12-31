# vuted

vuted exists because pint overview on measured quantities kept going wrong in our scripts.

vuted - pint overview for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Getting it

```sh
npm install github:gomyx/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vuted sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: the abbreviation m can mean metre or minute depending on context. Also, dimensionless ratios still need a stated base to compare.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
vuted [repair] quantity #1: the abbreviation m can mean metre or minute depending on con
vuted [pass] quantity #2: dimensionless ratios still need a stated base to compare
vuted [pass] quantity #3: US customary and imperial gallons differ by about 20 percent
vuted [pass] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
vuted [pass] quantity #5: floating-point rounding makes repeated unit conversion drift
vuted [pass] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
vuted [note] quantity #7: the abbreviation m can mean metre or minute depending on con
vuted [pass] quantity #8: dimensionless ratios still need a stated base to compare
vuted [pass] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vuted only handles pint overview for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
