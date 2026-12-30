# Using xopav

This usage guide shows how to run xopav on HTML pages, from a one-off heading levels check to a step in a CI job.

```sh
npx xopav sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N pages |
| `--json` | emit a JSON array of findings |
