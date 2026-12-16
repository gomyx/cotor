# cotor

cotor: point it at your URLs, get a list of data uri findings, nothing more.

cotor - data uri for URLs, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about data uri
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/cotor/releases) and [wiki](https://github.com/gomyx/cotor/wiki)

## Motivation

It is easy to assume this is solved. It is not: query parameter order is not significant to most servers but breaks naive caching, while internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/gomyx/cotor
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cotor sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
cotor [note] URL #1: query parameter order is not significant to most servers but
cotor [repair] URL #2: internationalized domain names are compared in punycode form
cotor [repair] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
cotor [pass] URL #4: percent-encoding is case-insensitive in hex digits but many 
cotor [repair] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
cotor [repair] URL #6: default ports (80, 443) are usually dropped in canonical for
cotor [note] URL #7: query parameter order is not significant to most servers but
cotor [note] URL #8: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
