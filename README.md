# sibak

Use sibak when you want altitude guard on image metadata to fail loudly in CI instead of quietly in production.

Altitude guard checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/malik/releases) and [wiki](https://github.com/tahuq/malik/wiki)

## The problem

What goes wrong in practice: EXIF date-times have no time zone unless the offset tags are present; and separately, XMP and IPTC can hold conflicting values for the same field.

## Setup

```sh
pip install git+https://github.com/tahuq/malik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m sibak sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tags |

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- Resizing tools often drop metadata silently.
- Metadata can leak location and device details when images are shared.
- EXIF orientation means stored pixels may be rotated relative to display.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads tags incrementally, so memory use stays low.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Resizing tools often drop metadata silently. Metadata can leak location and device details when images are shared. EXIF orientation means stored pixels may be rotated relative to display.

## Example run

```
[OK] sibak tag=1 EXIF date-times have no time zone unless the offset tags are
[WARN] sibak tag=2 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] sibak tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] sibak tag=4 resizing tools often drop metadata silently
[WARN] sibak tag=5 metadata can leak location and device details when images ar
[WARN] sibak tag=6 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] sibak tag=7 EXIF date-times have no time zone unless the offset tags are
[OK] sibak tag=8 XMP and IPTC can hold conflicting values for the same field
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
