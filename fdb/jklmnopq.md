# zexel

I wrote zexel after the third time iccprofile checkup in color values broke a release; it is one Python file.

zexel - iccprofile checkup for color values, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

The short version: WCAG contrast uses relative luminance, not perceived lightness. Also, named CSS colors differ slightly from X11 names with the same spelling.

## Running it

```sh
python -m zexel sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
zexel [pass] color #1: WCAG contrast uses relative luminance, not perceived lightne
zexel [repair] color #2: named CSS colors differ slightly from X11 names with the sam
zexel [pass] color #3: hex colors come in 3, 4, 6 and 8 digit forms
zexel [repair] color #4: alpha may be written as 0-1 or as a percentage
zexel [pass] color #5: sRGB values are gamma-encoded, so averaging them darkens the
zexel [pass] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
zexel [note] color #7: WCAG contrast uses relative luminance, not perceived lightne
zexel [repair] color #8: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

zexel only handles iccprofile checkup for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
