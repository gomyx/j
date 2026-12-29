# zetef

Small Python command for palette watch across color values, written so the output can be committed and diffed.

zetef - palette watch for color values, in Python


## Links

- [Releases](https://github.com/gomyx/j/releases) and [wiki](https://github.com/gomyx/j/wiki)

## Motivation

Background. Alpha may be written as 0-1 or as a percentage. On top of that, named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/gomyx/j
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zetef sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
zetef [repair] color #1: alpha may be written as 0-1 or as a percentage
zetef [pass] color #2: named CSS colors differ slightly from X11 names with the sam
zetef [pass] color #3: hex colors come in 3, 4, 6 and 8 digit forms
zetef [note] color #4: sRGB values are gamma-encoded, so averaging them darkens the
zetef [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
zetef [note] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
zetef [pass] color #7: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
