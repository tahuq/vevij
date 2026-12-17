# vevij

A tiny Python checker: nfd lint for file paths, readable in one sitting.

Nfd lint checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about nfd lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/vevij/releases) and [wiki](https://github.com/tahuq/vevij/wiki)

## The problem

What goes wrong in practice: symlinks can make two different paths point to one file; and separately, reserved names like CON and NUL cannot be files on Windows.

## Setup

```sh
pip install git+https://github.com/tahuq/vevij
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m vevij sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N paths |
| `--no-output` | only the exit status matters |

## Checks

- Windows accepts both slashes but some APIs only one.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Path length limits differ between systems and APIs.
- Case-insensitive file systems make Readme.md and README.md collide.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Symlinks can make two different paths point to one file. Reserved names like CON and NUL cannot be files on Windows. Windows accepts both slashes but some APIs only one. Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs. Case-insensitive file systems make Readme.md and README.md collide.

## Example run

```
[WARN] vevij path=1 symlinks can make two different paths point to one file
[FIXABLE] vevij path=2 reserved names like CON and NUL cannot be files on Windows
[WARN] vevij path=3 Windows accepts both slashes but some APIs only one
[FIXABLE] vevij path=4 Unicode file names may be stored in NFC or NFD depending on 
[OK] vevij path=5 path length limits differ between systems and APIs
[WARN] vevij path=6 case-insensitive file systems make Readme.md and README.md c
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
