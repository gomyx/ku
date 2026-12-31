# pufiz

pufiz exists because saturation ranking on color values kept going wrong in our scripts.

pufiz - saturation ranking for color values, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pufiz sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Alpha may be written as 0-1 or as a percentage. On top of that, hex colors come in 3, 4, 6 and 8 digit forms.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
pufiz [repair] color #1: alpha may be written as 0-1 or as a percentage
pufiz [repair] color #2: hex colors come in 3, 4, 6 and 8 digit forms
pufiz [note] color #3: named CSS colors differ slightly from X11 names with the sam
pufiz [note] color #4: sRGB values are gamma-encoded, so averaging them darkens the
pufiz [note] color #5: WCAG contrast uses relative luminance, not perceived lightne
pufiz [note] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
pufiz [pass] color #7: alpha may be written as 0-1 or as a percentage
pufiz [pass] color #8: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

pufiz only handles saturation ranking for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
