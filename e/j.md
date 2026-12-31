# bobit

bobit is a Python utility that inspects URLs for origin baseline issues and returns a precise exit code.

bobit - origin baseline for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

It is easy to assume this is solved. It is not: the WHATWG URL standard and RFC 3986 parse some inputs differently, while a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m bobit sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
bobit [pass] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
bobit [repair] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
bobit [repair] URL #3: default ports (80, 443) are usually dropped in canonical for
bobit [pass] URL #4: internationalized domain names are compared in punycode form
bobit [repair] URL #5: query parameter order is not significant to most servers but
bobit [note] URL #6: percent-encoding is case-insensitive in hex digits but many 
bobit [pass] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
bobit [pass] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

bobit only handles origin baseline for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
