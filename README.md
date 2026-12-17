# cizix

A tiny TypeScript checker: ext lint for media types, readable in one sitting.

Ext lint checks for media types (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ext lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/cizix/releases) and [wiki](https://github.com/tahuq/cizix/wiki)

## The problem

Edge cases drive this project. Example one: type and subtype are case-insensitive, parameter values may not be. Example two: multipart boundaries must not appear inside any part body.

## Quick start

```sh
npx cizix sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Browsers sniff content and may ignore a declared type unless nosniff is set.
- File extensions map to types differently across operating systems.
- Parameters like charset are part of the media type and change its meaning.
- Application/octet-stream is the safe default for unknown binary data.

## Setup

```sh
npm install github:tahuq/cizix
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N types |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken types; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Type and subtype are case-insensitive, parameter values may not be. Multipart boundaries must not appear inside any part body. Browsers sniff content and may ignore a declared type unless nosniff is set. File extensions map to types differently across operating systems. Parameters like charset are part of the media type and change its meaning. Application/octet-stream is the safe default for unknown binary data.

## Example run

```
[WARN] cizix type=1 type and subtype are case-insensitive, parameter values may 
[WARN] cizix type=2 multipart boundaries must not appear inside any part body
[OK] cizix type=3 browsers sniff content and may ignore a declared type unless
[OK] cizix type=4 file extensions map to types differently across operating sy
[FIXABLE] cizix type=5 parameters like charset are part of the media type and chang
[OK] cizix type=6 application/octet-stream is the safe default for unknown bin
[WARN] cizix type=7 type and subtype are case-insensitive, parameter values may 
[FIXABLE] cizix type=8 multipart boundaries must not appear inside any part body
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
