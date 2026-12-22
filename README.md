# pupur

Written in Python, pupur examines colour codes for readability contrast faults, then signals the outcome through an exact status value.

pupur: Python checker of contrast between colours

## More docs

- [Operating it](./USAGE.md)
- [How it was designed](./DESIGN.md)

## Why it exists

In brief, sRGB numbers carry a gamma curve, so a plain mean of two shades comes out too dim. Additionally, opacity is accepted as a fraction up to one or as a percent.

## Running it

```sh
python -m pupur palette.color
```

Programmatic access:

```python
import main

status = main.run(["--format ndjson", "palette.color"])
raise SystemExit(status)
```

Status values: zero for no issues, one when issues appear, two if reading fails.

## Problems it spots

- HSL lightness is not perceptually uniform; OKLCH is closer.
- A CSS keyword can name another shade than the X11 word spelled alike.
- WCAG contrast uses relative luminance, not perceived lightness.
- Hexadecimal notation exists with three, four, six or eight characters.

## Getting it

```sh
pip install git+https://github.com/gomyx/pupur
```

One module, with no packages beyond the bundled library. Requires Python 3.10 at minimum.

## Command options

| Switch | Behaviour |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | quit on encountering the earliest problem |
| `-` | take data from a pipe |
| `--format ndjson` | print every issue as a separate JSON record |

## Limits

Speed is secondary to correct, repeatable results.

## Helping out

Should a result seem mistaken, include the file that caused it and nothing more.

## Background on colour

Averaging gamma encoded numbers directly yields muddy, darker mixtures. Transparency can be given in percent form or as a number up to 1. OKLCH tracks human vision better than the HSL channel does. Named CSS colors differ slightly from X11 names with the same spelling. Readability ratios are computed from luminance, not apparent lightness. Valid hex lengths are three, four, six and eight.

## Example report

```
pupur <fix> shade 1: a plain mean of gamma encoded numbers is too dim
pupur <info> shade 2: opacity takes a fraction or a percent figure
pupur <info> shade 3: OKLCH follows vision better than HSL does
pupur <ok> shade 4: CSS keywords may differ from like spelled X11 words
pupur <fix> shade 5: the readability ratio is built on luminance
pupur <fix> shade 6: hexadecimal notation takes four lengths
pupur <info> shade 7: gamma curves make naive mixing muddy
pupur <info> shade 8: transparency may be expressed in two ways
pupur <fix> shade 9: equal HSL steps do not look equal
```

## Verification

Fixtures in tests/ sit beside expected output for each check, and any byte of difference fails. Repairing a defect means adding one more fixture.

## Decisions

Flags only, no config file. It starts out stringent, and options relax it. Where something is unclear, it says so instead of assuming.

## Releases

- main: work in progress.
