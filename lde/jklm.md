# vagid

vagid is a Python utility that inspects geographic coordinates for waypoint lineage issues and returns a precise exit code.

vagid - waypoint lineage for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Running it

```sh
python -m vagid sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Distance on a sphere is not Euclidean; haversine is the usual approximation. On top of that, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- Degrees-minutes-seconds strings use several symbol conventions.
- Polygons that cross the antimeridian need special handling.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
vagid [note] point #1: distance on a sphere is not Euclidean; haversine is the usua
vagid [note] point #2: WGS84 and web mercator coordinates look alike but are not in
vagid [repair] point #3: ring winding order matters in GeoJSON RFC 7946
vagid [note] point #4: degrees-minutes-seconds strings use several symbol conventio
vagid [pass] point #5: polygons that cross the antimeridian need special handling
vagid [note] point #6: GeoJSON puts longitude before latitude, the reverse of most 
vagid [pass] point #7: distance on a sphere is not Euclidean; haversine is the usua
vagid [pass] point #8: WGS84 and web mercator coordinates look alike but are not in
vagid [repair] point #9: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
