# sevah

sevah exists because clipping survey on color values kept going wrong in our scripts.

sevah - clipping survey for color values, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sevah sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: hex colors come in 3, 4, 6 and 8 digit forms. Also, sRGB values are gamma-encoded, so averaging them darkens the result.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.
- Alpha may be written as 0-1 or as a percentage.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
sevah [pass] color #1: hex colors come in 3, 4, 6 and 8 digit forms
sevah [note] color #2: sRGB values are gamma-encoded, so averaging them darkens the
sevah [note] color #3: named CSS colors differ slightly from X11 names with the sam
sevah [repair] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
sevah [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
sevah [repair] color #6: alpha may be written as 0-1 or as a percentage
sevah [repair] color #7: hex colors come in 3, 4, 6 and 8 digit forms
sevah [pass] color #8: sRGB values are gamma-encoded, so averaging them darkens the
sevah [pass] color #9: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

sevah only handles clipping survey for color values. Anything else is left to other tools.
