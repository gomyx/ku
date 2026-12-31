# fuwoc

fuwoc checks geographic coordinates for srid review problems and prints a short, stable report you can diff in CI.

fuwoc - srid review for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Running it

```sh
python -m fuwoc sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: distance on a sphere is not Euclidean; haversine is the usual approximation. Also, polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Degrees-minutes-seconds strings use several symbol conventions.
- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
fuwoc [repair] point #1: distance on a sphere is not Euclidean; haversine is the usua
fuwoc [repair] point #2: polygons that cross the antimeridian need special handling
fuwoc [note] point #3: WGS84 and web mercator coordinates look alike but are not in
fuwoc [repair] point #4: degrees-minutes-seconds strings use several symbol conventio
fuwoc [repair] point #5: ring winding order matters in GeoJSON RFC 7946
fuwoc [pass] point #6: GeoJSON puts longitude before latitude, the reverse of most 
fuwoc [pass] point #7: distance on a sphere is not Euclidean; haversine is the usua
fuwoc [repair] point #8: polygons that cross the antimeridian need special handling
fuwoc [pass] point #9: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
