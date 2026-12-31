# mexih

mexih exists because tablehdr inventory on TOML files kept going wrong in our scripts.

mexih - tablehdr inventory for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

Background. Integers are 64-bit, so larger values must be strings. On top of that, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m mexih sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.
- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
mexih [note] table #1: integers are 64-bit, so larger values must be strings
mexih [repair] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
mexih [pass] table #3: dotted keys and table headers can define the same table in c
mexih [note] table #4: inline tables cannot span multiple lines in TOML 1.0
mexih [pass] table #5: a table cannot be defined twice, even with the same keys
mexih [pass] table #6: local date-times carry no offset and are easy to misread as 
mexih [note] table #7: integers are 64-bit, so larger values must be strings
mexih [repair] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
mexih [note] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

mexih only handles tablehdr inventory for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
