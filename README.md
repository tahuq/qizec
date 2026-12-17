# qizec

Use qizec when you want schema guard on XML documents to fail loudly in CI instead of quietly in production.

Schema guard checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about schema guard
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/qizec/releases) and [wiki](https://github.com/tahuq/qizec/wiki)

## The problem

What goes wrong in practice: CDATA sections and escaped text are equivalent after parsing; and separately, an XML declaration's encoding must match the actual bytes.

## Setup

```sh
npm install github:tahuq/qizec
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx qizec sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N elements |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## Checks

- Whitespace between elements may or may not be significant.
- External entities can read local files if the parser resolves them (XXE).
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- Attribute order is not significant, so canonical form needs sorting.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.


## Not supported

No automatic repair of broken elements; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

CDATA sections and escaped text are equivalent after parsing. An XML declaration's encoding must match the actual bytes. Whitespace between elements may or may not be significant. External entities can read local files if the parser resolves them (XXE). Namespace prefixes are arbitrary; only the URI identifies the namespace. Attribute order is not significant, so canonical form needs sorting.

## Example run

```
[WARN] qizec element=1 CDATA sections and escaped text are equivalent after parsing
[OK] qizec element=2 an XML declaration's encoding must match the actual bytes
[WARN] qizec element=3 whitespace between elements may or may not be significant
[WARN] qizec element=4 external entities can read local files if the parser resolve
[OK] qizec element=5 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] qizec element=6 attribute order is not significant, so canonical form needs 
[OK] qizec element=7 CDATA sections and escaped text are equivalent after parsing
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
