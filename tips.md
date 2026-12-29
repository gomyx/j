# qokuh

I wrote qokuh after the third time path score in URLs broke a release; it is one Python file.

qokuh - path score for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/j/releases) and [wiki](https://github.com/gomyx/j/wiki)

## Motivation

Background. Internationalized domain names are compared in punycode form. On top of that, query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/gomyx/j
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qokuh sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
qokuh [note] URL #1: internationalized domain names are compared in punycode form
qokuh [pass] URL #2: query parameter order is not significant to most servers but
qokuh [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
qokuh [pass] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
qokuh [note] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
qokuh [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
qokuh [pass] URL #7: internationalized domain names are compared in punycode form
qokuh [pass] URL #8: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
