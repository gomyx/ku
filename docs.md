# toher

toher exists because http inventory on URLs kept going wrong in our scripts.

toher - http inventory for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m toher sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Default ports (80, 443) are usually dropped in canonical form. On top of that, internationalized domain names are compared in punycode form.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
toher [note] URL #1: default ports (80, 443) are usually dropped in canonical for
toher [note] URL #2: internationalized domain names are compared in punycode form
toher [pass] URL #3: query parameter order is not significant to most servers but
toher [pass] URL #4: percent-encoding is case-insensitive in hex digits but many 
toher [pass] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
toher [repair] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
toher [note] URL #7: default ports (80, 443) are usually dropped in canonical for
toher [pass] URL #8: internationalized domain names are compared in punycode form
toher [pass] URL #9: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
