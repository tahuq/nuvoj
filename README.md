# nuvoj

Lint-style quote trace checks for INI and config files, implemented in Python with zero dependencies.

Quote trace checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/nuvoj/releases) and [wiki](https://github.com/tahuq/nuvoj/wiki)

## The problem

Keys outside any section are accepted by some parsers and rejected by others. That alone justifies a check. Add the fact that there is no INI standard; every parser picks its own comment and escape rules.

## Quick start

```sh
python -m nuvoj sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Line continuation with leading whitespace is a Python configparser feature.
- Inline comments after a value are part of the value for some parsers.
- Section names may or may not be case-sensitive.

## Setup

```sh
pip install git+https://github.com/tahuq/nuvoj
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N settings |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Keys outside any section are accepted by some parsers and rejected by others. There is no INI standard; every parser picks its own comment and escape rules. Line continuation with leading whitespace is a Python configparser feature. Inline comments after a value are part of the value for some parsers. Section names may or may not be case-sensitive. Repeated keys either override, append or raise, depending on the library.

## Example run

```
[WARN] nuvoj setting=1 keys outside any section are accepted by some parsers and re
[WARN] nuvoj setting=2 there is no INI standard; every parser picks its own comment
[FIXABLE] nuvoj setting=3 line continuation with leading whitespace is a Python config
[WARN] nuvoj setting=4 inline comments after a value are part of the value for some
[WARN] nuvoj setting=5 section names may or may not be case-sensitive
[OK] nuvoj setting=6 repeated keys either override, append or raise, depending on
[WARN] nuvoj setting=7 keys outside any section are accepted by some parsers and re
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

nuvoj only handles quote trace for INI and config files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
