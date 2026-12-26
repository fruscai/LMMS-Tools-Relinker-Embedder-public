# Contributing to LMMS Path Relinker + Sample Embedder

Use the fixtures in `tests/fixtures` for path and embedding changes. Reopen a copy of the output after moving the original sample directory. Include the input format and failing test name in a report. Keep personal library paths and licensed audio private.

From the repository root, run the following check in a POSIX shell.

```sh
npm ci --ignore-scripts && npm test
```

## What to include in a change

Cover both plain and compressed projects for changes to path handling. Check the reopened output as well as the report. Keep new fixtures small and use audio you can redistribute.

Include the revision you tested and the first failing step. See [setup and troubleshooting](README.md) and [security guidance](SECURITY.md).
