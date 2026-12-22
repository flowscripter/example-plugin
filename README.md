# example-plugin

[![version](https://raw.githubusercontent.com/flowscripter/example-plugin/badges/version.svg)](https://github.com/flowscripter/example-plugin/releases)
[![build](https://github.com/flowscripter/example-plugin/actions/workflows/release-bun-library.yml/badge.svg?branch=main)](https://github.com/flowscripter/example-plugin/actions/workflows/release-bun-library.yml?query=branch%3Amain+is%3Asuccess)
[![coverage](https://raw.githubusercontent.com/flowscripter/example-plugin/badges/coverage.svg)](https://github.com/flowscripter/example-plugin/blob/badges/coverage.md)
[![docs](https://raw.githubusercontent.com/flowscripter/example-plugin/badges/docs.svg)](https://flowscripter.github.io/example-plugin/index.html)
[![license](https://raw.githubusercontent.com/flowscripter/example-plugin/badges/license.svg)](https://github.com/flowscripter/example-plugin/blob/main/LICENSE)

> Example plugin for
> [dynamic-plugin-framework](https://github.com/flowscripter/dynamic-plugin-framework)

## Bundled Bun Module Usage

Use the module:

```typescript
import { ExampleExtension } from "https://unpkg.com/@flowscripter/example-plugin/dist/bundle.js";

const extension = new ExampleExtension();

extension.sayHello();
```

## Development

Install dependencies:

`bun install`

Test:

`bun test`

Bundle for usage as a
[dynamic-plugin-framework](https://github.com/flowscripter/dynamic-plugin-framework)
plugin:

`bun run build`

Format:

`bun fmt`

Format check:

`bun fmt --check`

Lint (warnings fail the check):

`bun lint --max-warnings=0 index.ts src/ tests/`

Formatting and linting use Bun's built-in `bun fmt` and `bun lint` with their default style and rules. Lint warnings fail the check, as they do in CI.

Generate HTML API Documentation:

`bunx typedoc index.ts`

## Documentation

### Overview

Refer to the
[dynamic-plugin-framework](https://github.com/flowscripter/dynamic-plugin-framework)
for an overview of what this example is demonstrating.

### API

Link to auto-generated API docs for the library:

[API Documentation](https://flowscripter.github.io/example-plugin/index.html)

## Design Records

- [Architecture decision records](design/adr/) for decisions specific to this repo
- [Change specs and plans](design/changes/) from the agentic development workflow

## License

MIT © Flowscripter
