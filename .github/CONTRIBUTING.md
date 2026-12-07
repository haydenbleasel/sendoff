# Contributing to Sendoff

Thanks for helping out. Bug reports, fixes and docs improvements are all welcome. For anything bigger, like a new MCP tool or a change to how sending works, please [open an issue](https://github.com/haydenbleasel/sendoff/issues/new/choose) first so we can agree on the approach before you write the code.

## Scope

Sendoff does one thing on purpose: it emails one list, from an agent. These are out of scope, so pull requests that add them won't be merged:

- Transactional email
- Segments, automations and A/B tests
- A visual editor, custom email templates or an admin dashboard. There's one fixed layout, and brand settings (like the accent color) live in the database, edited through MCP.
- Team accounts or multiple lists
- Dedicated IPs

## The codebase

Sendoff is a Bun and Turborepo monorepo:

- `apps/app` is the Sendoff Worker, which runs on Cloudflare Workers with D1, Queues and KV and sends through Amazon SES.
  - `src/db/schema.ts` is the Drizzle schema, with migrations in `migrations/`.
  - `src/email/` turns Markdown into the fixed React Email layout.
  - `scripts/setup.ts` is `bun run setup`, which provisions and deploys an instance.
- `apps/web` is the website and docs at [sendoff.dev](https://sendoff.dev), built with [Blume](https://useblume.dev). Docs pages are MDX in `apps/web/docs/`; each folder's `meta.ts` sets the sidebar order.
- `packages/create-sendoff` is the npm package behind `bun create sendoff`.

Two files are worth reading before you start:

- [`SPEC.md`](../SPEC.md) is the design: decisions, data model, MCP tools, send pipeline and setup flow. If you change how something behaves, update the spec in the same pull request.
- [`AGENTS.md`](../AGENTS.md) is a map of the repo and its conventions. It's written for coding agents, but it's just as useful for people.

## Getting started

1. Fork the repo and clone your fork.
2. Install dependencies with `bun install`. The Bun version is pinned in `package.json`'s `packageManager` field.
3. Run the Worker locally:

   ```sh
   cd apps/app
   cp .dev.vars.example .dev.vars
   bun run db:migrate
   bun run dev
   ```

   That serves it at `http://localhost:8787` with a local database and Turnstile's test keys. Open `/preview/sample` to see the email layout. To send real test emails, put AWS keys for an SES account in `.dev.vars`.

4. Run the docs site with `bun run dev --filter web`. It serves at `http://localhost:4321`.

## Checks

From the repo root:

| Command | What it does |
| --- | --- |
| `bun run fix` | Formats and fixes lint issues with Ultracite |
| `bun run check` | Lints and checks formatting |
| `bun run types` | Typechecks with `bun check`, Bun's built-in checker (TypeScript 7) |
| `bun run test` | Runs the tests: the Worker's inside workerd (the Workers runtime), and `create-sendoff`'s with `bun test`, which fails below 100% coverage |
| `bun run build` | Builds the docs site and `create-sendoff`, and bundles the Worker (a Wrangler dry run) |

The pre-commit hook fixes your staged files with Ultracite, then runs `check`, `types`, the `create-sendoff` build and `test`, and stops the commit if any fail. Turbo caches results, so packages you didn't touch are skipped.

CI runs on every pull request and push to `main`:

- **build:** builds `create-sendoff` and starts the built CLI on Node 20.12 (the lowest its `engines` allows), the latest Node 22, 24 and 26, and Bun
- **test:** the full test suite on Node 22, 24 and 26
- **test-windows:** the tests and the built CLI on Windows
- **check**, **types** and **build-docs**
- **worker:** bundles the Worker and fails if `src/db/schema.ts` changed without a migration

## Making changes

- **Database:** after changing `src/db/schema.ts`, run `bun run db:generate` in `apps/app` and commit the new migration. Apply it locally with `bun run db:migrate`.
- **Worker config:** after changing `apps/app/wrangler.jsonc`, run `bun run typegen` in `apps/app`. `bun run types` fails if `worker-configuration.d.ts` is stale.
- **Email layout:** check the change at `/preview/sample` in light and dark mode, and run `bun run bench` in `apps/app` to make sure rendering stays inside the Workers CPU limit.
- **Anything people see or use:** follow the checks in [ACCESSIBILITY.md](../ACCESSIBILITY.md#contributor-expectations), and say in the pull request how you checked it.
- **MCP tools and the REST API:** update the reference pages in `apps/web/docs/reference/` along with the code.
- **Setup:** never run `bun run setup` against someone else's Cloudflare or AWS accounts. Test the pure parts, and run the real thing against accounts of your own.
- **`create-sendoff`:** its tests (`packages/create-sendoff/__tests__`) run with `bun test` and must cover every line and function; `bunfig.toml` sets the threshold, and only `src/index.ts`, which wires `main()` to the real process, is left out. Pass fakes to `main()` rather than touching real accounts. To try it end to end, use `--repo <path>` pointing at a local repo whose `setup` script is harmless, like `echo`.
- **Docs:** keep the writing short and plain, like the pages around it.

## Changesets

We use [Changesets](https://github.com/changesets/changesets) to version and release two packages:

| Package | What a release does |
| --- | --- |
| `create-sendoff` | Publishes it to npm |
| `app` (the Worker) | Tags a GitHub release with its changelog, and deploys the maintainers' instance |

The website and docs (`web`) aren't versioned, so they don't need a changeset. They deploy to sendoff.dev with every release.

Self-hosters update the Worker with `bun run update`, which shows them the Worker's release notes before it moves to the latest release. So those notes are how they find out what changed, including anything to do after updating, like re-running setup.

When you change one of them in a way people would notice:

1. Run `bun changeset` in the root directory
2. Select the packages you changed
3. Choose the version bump:
   - `patch`: bug fixes and small changes
   - `minor`: new features that don't break anything
   - `major`: breaking changes, such as a new required flag, or a step people must take after updating
4. Describe the change in a sentence or two. It goes in the changelog.
5. Commit the generated file in `.changeset/` with your change

Skip it for refactors, tests and build configuration. Each push to `main` opens or updates a "Version Packages" pull request. Merging it releases everything in it, and any release deploys both the Worker and the website (`.github/workflows/deploy.yml`).

## Pull requests

- Keep each pull request focused on one change.
- Explain what changed and why, and link the issue it closes.
- Add or update tests for behavior changes.
- Update the docs and `SPEC.md` when behavior changes.
- Add screenshots when the email layout or a page changes.
- Add a changeset if people would notice the change (see [Changesets](#changesets)).

## Reporting bugs

Use the [issue forms](https://github.com/haydenbleasel/sendoff/issues/new/choose), and check for an existing issue first. Please don't paste your MCP token, API keys, AWS keys or subscribers' email addresses.

Report security vulnerabilities privately, as described in [SECURITY.md](SECURITY.md).

## Code of conduct

This project follows a [code of conduct](CODE_OF_CONDUCT.md). By taking part, you agree to uphold it.
