# fuzuq

Use fuzuq when you want software tag on image metadata to fail loudly in CI instead of quietly in production.

Software tag checks for image metadata (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about software tag
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/fuzuq/releases) and [wiki](https://github.com/tahuq/fuzuq/wiki)

## The problem

What goes wrong in practice: EXIF date-times have no time zone unless the offset tags are present; and separately, resizing tools often drop metadata silently.

## Quick start

```sh
python -m fuzuq sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF orientation means stored pixels may be rotated relative to display.
- Metadata can leak location and device details when images are shared.

## Setup

```sh
pip install git+https://github.com/tahuq/fuzuq
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tags |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

EXIF date-times have no time zone unless the offset tags are present. Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display. Metadata can leak location and device details when images are shared. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[OK] fuzuq tag=1 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] fuzuq tag=2 resizing tools often drop metadata silently
[OK] fuzuq tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] fuzuq tag=4 EXIF orientation means stored pixels may be rotated relative
[WARN] fuzuq tag=5 metadata can leak location and device details when images ar
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
