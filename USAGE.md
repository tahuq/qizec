# Using qizec

This usage guide shows how to run qizec on XML documents, from a one-off schema guard check to a step in a CI job.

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
