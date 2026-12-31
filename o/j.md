# dinuk

dinuk checks URLs for urn coverage problems and prints a short, stable report you can diff in CI.

dinuk - urn coverage for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

It is easy to assume this is solved. It is not: a path of /a/../b normalizes to /b, which some proxies skip, while the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m dinuk sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
dinuk [note] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
dinuk [repair] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
dinuk [pass] URL #3: percent-encoding is case-insensitive in hex digits but many 
dinuk [pass] URL #4: internationalized domain names are compared in punycode form
dinuk [note] URL #5: default ports (80, 443) are usually dropped in canonical for
dinuk [note] URL #6: query parameter order is not significant to most servers but
dinuk [repair] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
dinuk [note] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

dinuk only handles urn coverage for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
