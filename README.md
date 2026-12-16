# gadic

gadic validates INI and config files for comment style and reports problems in a stable, sortable format.

Comment style checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about comment style
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/gadic/releases) and [wiki](https://github.com/tahuq/gadic/wiki)

## The problem

Inline comments after a value are part of the value for some parsers. That alone justifies a check. Add the fact that section names may or may not be case-sensitive.

## Quick start

```sh
python -m gadic sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- There is no INI standard; every parser picks its own comment and escape rules.
- Keys outside any section are accepted by some parsers and rejected by others.
- Repeated keys either override, append or raise, depending on the library.
- Line continuation with leading whitespace is a Python configparser feature.

## Setup

```sh
pip install git+https://github.com/tahuq/gadic
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N settings |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Inline comments after a value are part of the value for some parsers. Section names may or may not be case-sensitive. There is no INI standard; every parser picks its own comment and escape rules. Keys outside any section are accepted by some parsers and rejected by others. Repeated keys either override, append or raise, depending on the library. Line continuation with leading whitespace is a Python configparser feature.

## Example run

```
[OK] gadic setting=1 inline comments after a value are part of the value for some
[FIXABLE] gadic setting=2 section names may or may not be case-sensitive
[WARN] gadic setting=3 there is no INI standard; every parser picks its own comment
[WARN] gadic setting=4 keys outside any section are accepted by some parsers and re
[OK] gadic setting=5 repeated keys either override, append or raise, depending on
[FIXABLE] gadic setting=6 line continuation with leading whitespace is a Python config
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
