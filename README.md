# Next Boilerplate

A small Next.js App Router starter for building a new application. It ships reusable UI and API utilities, while the homepage remains a placeholder.

## Included

- Next.js, React, TypeScript, CSS Modules, and React Compiler.
- [ui-sdk](https://github.com/vercel-labs/ui) accessible UI components with its default `web.css` look.
- A root layout with TanStack Query, URL state, toast notifications, and a shell.
- Composable API middleware, structured HTTP exceptions, and response types.
- Pagination, text truncation, shared hooks, and unit and browser test setup.

The starter does not include a database, authentication, or an MCP server.

## Run

Bun is the only runtime: it installs packages and runs the scripts, the tools and the production server. Update with `bun upgrade`.

```bash
bun ci
bun run dev
```

Open <http://localhost:3000>. Replace the placeholder in [`src/app/page.tsx`](src/app/page.tsx) and the metadata in [`src/app/layout.tsx`](src/app/layout.tsx) when starting an application.

## Check

Linting (`bun run lint:check`), type checking (`bun check`), formatting (`bun fmt`) and unit tests (`bun test`) use Bun's built-in tools. Install Chromium with `bunx --bun playwright install chromium` before running the tests, and again after each Playwright update.

```bash
bun run type:check
bun run lint:check
bun run test
bun run build
```

Lint rules live in [bunfig.toml](bunfig.toml). Run `bun run lint` to apply fixes and `bun lint --no-script --doctor` to inspect native and plugin rules. When upgrading Next.js, compare the enabled rules with its Core Web Vitals preset.

See [the reuse guide](docs/reuse.md) for existing modules and directory roles, [testing](docs/testing.md) for test conventions, [upgrade hints](docs/upgrade-hints.md) for updating a project created from this template, and [AGENTS.md](AGENTS.md) for agent instructions.
