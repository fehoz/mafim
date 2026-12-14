# mafim

Need keepalive probe for HTTP exchanges without pulling in a framework? mafim does that one job in plain Python.

mafim: compact http utility for keepalive probe (python)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)
- [Releases](https://github.com/fehoz/mafim/releases)
- [Wiki](https://github.com/fehoz/mafim/wiki)

## Why

The tool exists because Access-Control-Allow-Origin cannot be '*' when credentials are included. A related trap is that redirects drop or keep the method depending on the status code.

## Install

```sh
pip install git+https://github.com/fehoz/mafim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m mafim input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N requests |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- A CORS preflight is only sent for non-simple methods or headers.
- Vary: Origin is needed when the allowed origin depends on the request.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code. Header names are case-insensitive but some proxies still mangle them. A CORS preflight is only sent for non-simple methods or headers. Vary: Origin is needed when the allowed origin depends on the request. A 304 response carries no body, so validators matter.

## Example report

```
mafim: request 1: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
mafim: request 2: fix - redirects drop or keep the method depending on the status co
mafim: request 3: ok - header names are case-insensitive but some proxies still man
mafim: request 4: fix - a CORS preflight is only sent for non-simple methods or head
mafim: request 5: warn - Vary: Origin is needed when the allowed origin depends on th
mafim: request 6: fix - a 304 response carries no body, so validators matter
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- unreleased: initial version.
