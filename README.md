# cuhor

cuhor grew out of a script I kept copying between projects to handle vary diff in HTTP exchanges.

cuhor: compact http utility for vary diff (python)


## Links

- [Releases](https://github.com/fehoz/cuhor/releases) and [wiki](https://github.com/fehoz/cuhor/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/cuhor
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m cuhor input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Vary: Origin is needed when the allowed origin depends on the request, and redirects drop or keep the method depending on the status code.

## Edge cases it handles

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Header names are case-insensitive but some proxies still mangle them.
- A CORS preflight is only sent for non-simple methods or headers.
- A 304 response carries no body, so validators matter.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Vary: Origin is needed when the allowed origin depends on the request. Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them. A CORS preflight is only sent for non-simple methods or headers. A 304 response carries no body, so validators matter.

## Example report

```
cuhor: request 1: ok - Vary: Origin is needed when the allowed origin depends on th
cuhor: request 2: fix - redirects drop or keep the method depending on the status co
cuhor: request 3: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
cuhor: request 4: ok - header names are case-insensitive but some proxies still man
cuhor: request 5: warn - a CORS preflight is only sent for non-simple methods or head
cuhor: request 6: warn - a 304 response carries no body, so validators matter
cuhor: request 7: warn - Vary: Origin is needed when the allowed origin depends on th
cuhor: request 8: warn - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
