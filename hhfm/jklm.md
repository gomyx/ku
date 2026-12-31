# sibul

I wrote sibul after the third time swap hygiene in geographic coordinates broke a release; it is one Python file.

sibul - swap hygiene for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/ku/releases) and [wiki](https://github.com/gomyx/ku/wiki)

## Motivation

The short version: polygons that cross the antimeridian need special handling. Also, distance on a sphere is not Euclidean; haversine is the usual approximation.

## Running it

```sh
python -m sibul sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Ring winding order matters in GeoJSON RFC 7946.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/gomyx/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
sibul [pass] point #1: polygons that cross the antimeridian need special handling
sibul [pass] point #2: distance on a sphere is not Euclidean; haversine is the usua
sibul [note] point #3: degrees-minutes-seconds strings use several symbol conventio
sibul [pass] point #4: GeoJSON puts longitude before latitude, the reverse of most 
sibul [note] point #5: ring winding order matters in GeoJSON RFC 7946
sibul [note] point #6: WGS84 and web mercator coordinates look alike but are not in
sibul [repair] point #7: polygons that cross the antimeridian need special handling
sibul [pass] point #8: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

sibul only handles swap hygiene for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
