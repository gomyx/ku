# tisil

I wrote tisil after the third time hectare rollup in measured quantities broke a release; it is one TypeScript file.

tisil - hectare rollup for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

It is easy to assume this is solved. It is not: kB means 1000 bytes and KiB means 1024, and tools mix them freely, while dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx tisil sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:gomyx/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
tisil [note] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
tisil [repair] quantity #2: dimensionless ratios still need a stated base to compare
tisil [repair] quantity #3: the abbreviation m can mean metre or minute depending on con
tisil [repair] quantity #4: US customary and imperial gallons differ by about 20 percent
tisil [note] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
tisil [note] quantity #6: floating-point rounding makes repeated unit conversion drift
tisil [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
tisil [pass] quantity #8: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

tisil only handles hectare rollup for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
