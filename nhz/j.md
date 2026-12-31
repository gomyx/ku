# romod

romod exists because lighten sweep on color values kept going wrong in our scripts.

romod - lighten sweep for color values, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

Background. SRGB values are gamma-encoded, so averaging them darkens the result. On top of that, named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m romod sample.color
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
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N colors |
| `-` | read from stdin |

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- Alpha may be written as 0-1 or as a percentage.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Questions

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
romod [note] color #1: sRGB values are gamma-encoded, so averaging them darkens the
romod [note] color #2: named CSS colors differ slightly from X11 names with the sam
romod [pass] color #3: WCAG contrast uses relative luminance, not perceived lightne
romod [pass] color #4: alpha may be written as 0-1 or as a percentage
romod [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
romod [pass] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
romod [repair] color #7: sRGB values are gamma-encoded, so averaging them darkens the
romod [pass] color #8: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
