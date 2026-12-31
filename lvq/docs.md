# mibop

mibop exists because mebi rating on measured quantities kept going wrong in our scripts.

mibop - mebi rating for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

The short version: the abbreviation m can mean metre or minute depending on context. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx mibop sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:gomyx/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare.

## Sample output

```
mibop [note] quantity #1: the abbreviation m can mean metre or minute depending on con
mibop [note] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
mibop [pass] quantity #3: US customary and imperial gallons differ by about 20 percent
mibop [pass] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
mibop [pass] quantity #5: floating-point rounding makes repeated unit conversion drift
mibop [repair] quantity #6: dimensionless ratios still need a stated base to compare
mibop [note] quantity #7: the abbreviation m can mean metre or minute depending on con
mibop [repair] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
mibop [repair] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

mibop only handles mebi rating for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
