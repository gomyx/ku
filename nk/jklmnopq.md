# hizas

hizas checks geographic coordinates for waypoint coverage problems and prints a short, stable report you can diff in CI.

hizas - waypoint coverage for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hizas sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |
| `-` | read from stdin |

## Motivation

Background. WGS84 and web mercator coordinates look alike but are not interchangeable. On top of that, GeoJSON puts longitude before latitude, the reverse of most maps.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- Polygons that cross the antimeridian need special handling.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
hizas [repair] point #1: WGS84 and web mercator coordinates look alike but are not in
hizas [pass] point #2: GeoJSON puts longitude before latitude, the reverse of most 
hizas [pass] point #3: ring winding order matters in GeoJSON RFC 7946
hizas [repair] point #4: polygons that cross the antimeridian need special handling
hizas [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
hizas [note] point #6: degrees-minutes-seconds strings use several symbol conventio
hizas [pass] point #7: WGS84 and web mercator coordinates look alike but are not in
hizas [repair] point #8: GeoJSON puts longitude before latitude, the reverse of most 
hizas [note] point #9: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
