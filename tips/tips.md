# hikuc

hikuc handles antimeridian trace for geographic coordinates with no configuration and no third-party packages.

hikuc - antimeridian trace for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/j/releases) and [wiki](https://github.com/gomyx/j/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/j
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hikuc sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N points |

## Motivation

The short version: polygons that cross the antimeridian need special handling. Also, ring winding order matters in GeoJSON RFC 7946.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Questions

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
hikuc [pass] point #1: polygons that cross the antimeridian need special handling
hikuc [note] point #2: ring winding order matters in GeoJSON RFC 7946
hikuc [repair] point #3: WGS84 and web mercator coordinates look alike but are not in
hikuc [note] point #4: distance on a sphere is not Euclidean; haversine is the usua
hikuc [note] point #5: degrees-minutes-seconds strings use several symbol conventio
hikuc [repair] point #6: GeoJSON puts longitude before latitude, the reverse of most 
hikuc [note] point #7: polygons that cross the antimeridian need special handling
hikuc [note] point #8: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
