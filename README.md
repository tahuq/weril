# weril

Lint-style tilde score checks for file paths, implemented in Python with zero dependencies.

Tilde score checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about tilde score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/weril/releases) and [wiki](https://github.com/tahuq/weril/wiki)

## The problem

Edge cases drive this project. Example one: path length limits differ between systems and APIs. Example two: Windows accepts both slashes but some APIs only one.

## Quick start

```sh
python -m weril sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Unicode file names may be stored in NFC or NFD depending on the OS.
- Symlinks can make two different paths point to one file.
- Case-insensitive file systems make Readme.md and README.md collide.

## Setup

```sh
pip install git+https://github.com/tahuq/weril
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Path length limits differ between systems and APIs. Windows accepts both slashes but some APIs only one. Unicode file names may be stored in NFC or NFD depending on the OS. Symlinks can make two different paths point to one file. Case-insensitive file systems make Readme.md and README.md collide. Reserved names like CON and NUL cannot be files on Windows.

## Example run

```
[WARN] weril path=1 path length limits differ between systems and APIs
[OK] weril path=2 Windows accepts both slashes but some APIs only one
[FIXABLE] weril path=3 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] weril path=4 symlinks can make two different paths point to one file
[WARN] weril path=5 case-insensitive file systems make Readme.md and README.md c
[OK] weril path=6 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] weril path=7 path length limits differ between systems and APIs
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
