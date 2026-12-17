# texaq

texaq grew out of a script I kept copying between projects to handle chunk summary in checksums and digests.

texaq: compact hash utility for chunk summary (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about chunk summary
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/texaq/releases) and [wiki](https://github.com/fehoz/texaq/wiki)

## Why

Two details cause most bugs here. First, SRI strings prefix the algorithm name, which plain digests lack. Second, line-ending conversion changes the hash of a text file.

## Install

```sh
npm install github:fehoz/texaq
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx texaq input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- Truncated digests are common in UIs but weaker.
- The same file hashed in text mode on Windows can differ.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value.

## Example report

```
texaq: digest 1: ok - SRI strings prefix the algorithm name, which plain digests l
texaq: digest 2: ok - line-ending conversion changes the hash of a text file
texaq: digest 3: ok - base64 and base64url encodings differ in two characters and 
texaq: digest 4: warn - truncated digests are common in UIs but weaker
texaq: digest 5: warn - the same file hashed in text mode on Windows can differ
texaq: digest 6: fix - hex digests may be upper or lower case for the same value
texaq: digest 7: fix - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
