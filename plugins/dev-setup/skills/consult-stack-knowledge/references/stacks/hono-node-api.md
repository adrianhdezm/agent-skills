---
type: Stack Blueprint
title: Hono API on Node
description: A single-package Hono + Drizzle + Postgres REST API, compiled by `tsc` and run on Node through `@hono/node-server`, next to Postgres in Docker Compose, with an `entity` CRUDL resource wired from the table to the routes.
technologies: [pnpm, typescript, node, hono, pino, postgres, drizzle, docker-compose, eslint, prettier, vitest]
---
# Hono API on Node

A single-package Hono + Drizzle + Postgres REST API, compiled by `tsc` and run on Node through `@hono/node-server`,
next to Postgres in Docker Compose, with an `entity` CRUDL resource wired from the table to the routes. It is REST API
on Node with Hono in place of Express: the same contract, layers, tests and image, for teams that write Hono.

## Composition

- [Code style](../architecture/code-style.md)
- [pnpm](../technologies/pnpm.md)
- [TypeScript](../technologies/typescript.md)
- [Database](../architecture/database.md)
- [Data access](../architecture/data-access.md)
- [REST API](../architecture/rest-api.md)
- [Resource operations](../architecture/resource-operations.md)
- [Node](../technologies/node.md)
- [Node + TypeScript](../integrations/node-typescript.md)
- [Hono](../technologies/hono.md)
- [Hono + Node](../integrations/hono-node.md)
- [Pino](../technologies/pino.md)
- [Postgres](../technologies/postgres.md)
- [Drizzle](../technologies/drizzle.md)
- [Drizzle + Postgres](../integrations/drizzle-postgres.md)
- [Hono + Drizzle](../integrations/hono-drizzle.md)
- [Hono + Pino](../integrations/hono-pino.md)
- [Docker Compose](../technologies/docker-compose.md)
- [Postgres + Docker Compose](../integrations/postgres-docker-compose.md)
- [Node + Docker Compose](../integrations/node-docker-compose.md)
- [ESLint](../technologies/eslint.md)
- [TypeScript + ESLint](../integrations/typescript-eslint.md)
- [Prettier](../technologies/prettier.md)
- [ESLint + Prettier](../integrations/eslint-prettier.md)
- [Testing](../architecture/testing.md)
- [Vitest](../technologies/vitest.md)

## Shape

```
my-api/
├── .dockerignore / .env / .env.example / .gitignore / .prettierignore / .prettierrc
├── coding-conventions.md     # assembled from the stack blueprint
├── docker-compose.yml        # db + api
├── Dockerfile / drizzle.config.ts / eslint.config.js
├── package.json / pnpm-lock.yaml / pnpm-workspace.yaml
├── tsconfig{,.app,.node}.json / vitest.config.ts
├── db/scripts/init.sql, db/migrations/   # the init migration the scaffold generated and committed
├── src/
│   ├── server.ts / app.ts / migrate.ts / logger.ts
│   ├── db/client.ts / db/schema.ts / db/schemas/entity.schema.ts
│   ├── models/               # dao.model, list-input.model, error.model, app-context.model
│   ├── helpers/              # dao.helper, list-input.helper, query-parser.helper
│   ├── daos/entity.dao.ts
│   ├── controllers/          # home, health, entity
│   └── middlewares/          # error (onError and notFound), request-log
└── tests/
    ├── unit/                 # mirrors src/: helpers, db/schemas, controllers, middlewares
    ├── db/entity.dao.test.ts
    ├── api/entity.api.test.ts
    └── utils/                # http-mocks, test-server, pg-container, entity-seed
```

## Required values

`<App name>` is the repo name in Title Case; the database name defaults to `app`.

| What                   | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ports                  | 5432 (Postgres, moved with `DB_PORT`), the API's `PORT` (default 3000)                                                                                                                                                                                                                                                                                                                                                                                              |
| `pnpm-workspace.yaml`  | `allowBuilds` with `esbuild: true` and `cpu-features`, `protobufjs`, `ssh2` all `false`                                                                                                                                                                                                                                                                                                                                                                             |
| scripts                | `dev` `node --env-file=.env --import=tsx --watch src/server.ts` piped as Pino says; `build` `tsc -p tsconfig.app.json`; `start` `node dist/server.js`; `typecheck` `tsc -p tsconfig.app.json --noEmit && tsc -p tsconfig.node.json`; `lint` `eslint .`; `test` `vitest run --project unit`; `test:integration` `vitest run --project db --project api`; `format`, `format:check`; `db:generate`, `db:migrate` as the Drizzle doc says; `compose:up`, `compose:down` |
| dependencies           | `hono`, `@hono/node-server`, `zod`, and the Pino, Drizzle and Postgres docs' runtime packages                                                                                                                                                                                                                                                                                                                                                                       |
| devDependencies        | the Pino, Drizzle and Drizzle + Postgres dev packages; `tsx`, `eslint`, `@eslint/js`, `typescript-eslint`, `eslint-config-prettier`, `globals`, `prettier`, `@types/node@24`, `vitest@5`, and the pinned `typescript`                                                                                                                                                                                                                                               |
| configs                | the tsconfigs, `eslint.config.js` and `vitest.config.ts` under Reference code; `drizzle.config.ts` from Drizzle + Postgres. ESLint turns `@typescript-eslint/require-await` off for `*.controller.ts`, because every handler is `async` for one shape, and refuses a private function or class beside a file's exports in `src/`, outside `server.ts` and the helpers                                                                                               |
| `.env.example`         | `DB_PASSWORD`, `DB_PORT=5432`, `DATABASE_URL` (`…@localhost:5432/app`), `PORT=3000`, a commented `LOG_LEVEL`                                                                                                                                                                                                                                                                                                                                                        |
| `docker-compose.yml`   | one top-level `services:` holding Postgres + Docker Compose's `db` service (data at `./db/data`) and Node + Docker Compose's `migrate` and `api` services, in that order                                                                                                                                                                                                                                                                                            |
| `.gitignore`           | `node_modules/`, `dist/`, `.env`, `*.log`, `*.tsbuildinfo`, `.DS_Store`, and `db/data/` under a comment                                                                                                                                                                                                                                                                                                                                                             |
| `.prettierignore`      | `node_modules`, `dist`, `db/migrations`, `db/data`, `pnpm-lock.yaml`                                                                                                                                                                                                                                                                                                                                                                                                |
| `Dockerfile`, services | Node + Docker Compose's compiled API image and its `migrate` and `api` services, as given                                                                                                                                                                                                                                                                                                                                                                           |
| `.dockerignore`        | `**/node_modules`, `dist`, `.git`, `.env`, `db/data`, `coverage`                                                                                                                                                                                                                                                                                                                                                                                                    |

## Reference code

The config files as a fresh scaffold writes them; the tables above say why each value is there.

`tsconfig.json`:

```jsonc
{
  "files": [],
  "references": [{ "path": "./tsconfig.app.json" }, { "path": "./tsconfig.node.json" }]
}
```

`tsconfig.app.json`:

```jsonc
{
  "compilerOptions": {
    // Environment, modules, output
    "target": "ES2024",
    "lib": ["ES2024"],
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "types": ["node"],
    "moduleDetection": "force",
    "verbatimModuleSyntax": true,
    "erasableSyntaxOnly": true,
    "isolatedModules": true,
    "skipLibCheck": true,
    "outDir": "dist",
    "rootDir": "src",
    "sourceMap": true,
    "composite": true,
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.app.tsbuildinfo",

    // Checks
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noFallthroughCasesInSwitch": true
  },
  "include": ["src/**/*.ts"]
}
```

`tsconfig.node.json`:

```jsonc
{
  "extends": "./tsconfig.app.json",
  "compilerOptions": {
    // Environment, modules, output
    "composite": false,
    "noEmit": true,
    "rootDir": ".",
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.node.tsbuildinfo"
  },
  "include": ["drizzle.config.ts", "vitest.config.ts", "tests/**/*.ts"]
}
```

`eslint.config.js`:

```js
import js from '@eslint/js';
import { defineConfig, globalIgnores } from 'eslint/config';
import prettier from 'eslint-config-prettier/flat';
import globals from 'globals';
import tseslint from 'typescript-eslint';

export default defineConfig([
  globalIgnores([
    '**/node_modules/**',
    '**/coverage/**',
    '**/.cache/**',
    '**/*.tsbuildinfo',
    'dist/**',
    'db/**',
    // No TypeScript project includes the ESLint config itself
    'eslint.config.js'
  ]),
  js.configs.recommended,
  tseslint.configs.strictTypeChecked,
  tseslint.configs.stylisticTypeChecked,
  {
    languageOptions: {
      globals: globals.node,
      parserOptions: {
        // src/ belongs to tsconfig.app.json; tests and config files to tsconfig.node.json
        projectService: true,
        tsconfigRootDir: import.meta.dirname
      }
    }
  },
  prettier,
  {
    rules: {
      // Correctness
      curly: 'error',
      '@typescript-eslint/consistent-type-imports': ['error', { prefer: 'type-imports', fixStyle: 'inline-type-imports' }],
      'no-unused-vars': 'off',
      '@typescript-eslint/no-unused-vars': [
        'error',
        { argsIgnorePattern: '^_', varsIgnorePattern: '^_', destructuredArrayIgnorePattern: '^_', ignoreRestSiblings: true }
      ],
      '@typescript-eslint/no-non-null-assertion': 'error',

      // Complexity and size guardrails
      complexity: ['warn', 10],
      'max-depth': ['warn', 4],
      'max-lines-per-function': ['warn', 75],
      'max-statements': ['warn', 20],
      'max-params': ['warn', 4],
      'max-nested-callbacks': ['warn', 3],
      'max-lines': ['warn', { max: 400, skipBlankLines: true, skipComments: true }],

      // Clarity and simplicity
      'no-else-return': 'warn',
      'no-nested-ternary': 'warn',
      'no-unneeded-ternary': 'warn'
    }
  },
  {
    // Every handler is async for one shape, even when nothing is awaited
    files: ['**/*.controller.ts'],
    rules: { '@typescript-eslint/require-await': 'off' }
  },
  {
    // A file is one unit: a step of it is written where it is used, and a concern of its own gets a file of its own.
    // The helpers hold several functions by design, and server.ts is the script that starts everything.
    files: ['src/**/*.ts'],
    ignores: ['src/server.ts', '**/*.helper.ts'],
    rules: {
      'no-restricted-syntax': [
        'error',
        {
          selector:
            'Program > FunctionDeclaration, Program > ClassDeclaration, Program > VariableDeclaration > VariableDeclarator > :matches(ArrowFunctionExpression, FunctionExpression)',
          message: 'No private function or class beside the exports: write it where it is used, or give it a file of its own.'
        }
      ]
    }
  },
  {
    // A describe holds every case for one module
    files: ['tests/**/*.ts'],
    rules: { 'max-lines-per-function': 'off', 'max-nested-callbacks': 'off', 'max-statements': 'off' }
  }
]);
```

`vitest.config.ts`:

```ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    env: { LOG_LEVEL: 'silent' },
    projects: [
      { extends: true, test: { name: 'unit', include: ['tests/unit/**/*.test.ts'] } },
      { extends: true, test: { name: 'db', include: ['tests/db/**/*.test.ts'], hookTimeout: 120_000, testTimeout: 30_000 } },
      { extends: true, test: { name: 'api', include: ['tests/api/**/*.test.ts'], hookTimeout: 120_000, testTimeout: 30_000 } }
    ]
  }
});
```

## Scaffold

- **`cp .env.example .env`** once `.env.example` is written.
- **Generate the `init` migration before the first `compose:up`**: the image carries `db/migrations/`, and the
  `migrate` service applies it before the API starts. It produces exactly one migration, committed with the scaffold.

## Starter

What a fresh scaffold ships: one resource, `entity`, listed with filter, sort and pagination, shown, created, edited and
deleted, the template every later resource copies. Build it by applying the docs above, and take from here what they
leave open: names, values, behaviours and tests. When the user names the first resource, it takes this one's name and
keeps its fields, routes and tests.

### The resource

| Field         | Type                     | Rules                    | Filter           | Sort |
| ------------- | ------------------------ | ------------------------ | ---------------- | ---- |
| `id`          | UUID, generated          |                          | id operators     |      |
| `name`        | text                     | required, 1 to 200 chars | string operators | yes  |
| `description` | text or `null`           | up to 2000 chars         | string operators |      |
| `createdAt`   | timestamp, set on insert |                          | date operators   | yes  |
| `updatedAt`   | timestamp                |                          | date operators   | yes  |

The default sort is `createdAt DESC`. These are Drizzle + Postgres's reference code.

### API

| Piece       | What it is                                                                                                                                                                  |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| context     | `AppContext { db: DbClient; entityDao: EntityDao }`                                                                                                                         |
| controllers | `home` (`getHome`: `{ service: 'api', status: 'running' }`), `health` (`getHealth`), `entity` (`listEntities`, `getEntity`, `createEntity`, `updateEntity`, `deleteEntity`) |
| mounts      | `GET /`, `GET /health`, `GET` and `POST /entities`, `GET`, `PATCH` and `DELETE /entities/:id`                                                                               |
| database    | the `entity` table arrives in the scaffold's `init` migration                                                                                                               |

The routes, their answers and their errors:

| Route                  | Success                                                | Errors                                                                      |
| ---------------------- | ------------------------------------------------------ | --------------------------------------------------------------------------- |
| `GET /`                | 200 `{ service, status }`                              | —                                                                           |
| `GET /health`          | 200 `{ status: 'ok', db: 'up', latencyMs, timestamp }` | 503 `Database connection failed`                                            |
| `GET /entities`        | 200 `PaginatedResult<Entity>`                          | 400 `Unknown query params: …`, `filter must be valid JSON`, `Invalid query` |
| `POST /entities`       | 201 the created row                                    | 400 `Invalid body`; 400 malformed JSON, 413 over 100 kB                     |
| `GET /entities/:id`    | 200 the row                                            | 400 `Invalid id`; 404 `Entity not found: <id>`                              |
| `PATCH /entities/:id`  | 200 the updated row                                    | 400 `Invalid id` / `Invalid body` (including no updatable field); 404       |
| `DELETE /entities/:id` | 204, no body                                           | 400 `Invalid id`; 404                                                       |
| anything else          | —                                                      | 404 `Not Found: <METHOD> <path>`                                            |

Handlers, errors and the context follow Hono + Drizzle; there is no `express.d.ts` and no `http-errors`.

### API tests

The tests are written from these tables; the utilities and the code under test are reference code.

**Test utilities** (`tests/utils/`): `http-mocks.ts` (only `createStubContext()`), `test-server.ts` and
`pg-container.ts` are the integrations' and Drizzle + Postgres's reference code; `entity-seed.ts` (`day(n)`, a fixed UTC
day in 2026; `seedEntities(db, rows)` inserting directly so tests control timestamps; `seedCanonical(db)`: `alpha` to
`echo` on consecutive days, `charlie` with a `null` description).

| Tier | Files                                                                   | Covers                                                                                                                                                                 |
| ---- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| unit | `unit/helpers/dao.helper.test.ts`                                       | every operator and kind through the SQL `PgDialect` renders, escaped LIKE patterns, empty `in`, nested `and`/`or`/`not`, the sort tie-breaker, `toPaginatedResult`     |
| unit | `unit/helpers/list-input.helper.test.ts`, `query-parser.helper.test.ts` | the builders' accepts and rejects against an ad-hoc config and their limits; first-value-wins, empty values dropped; a query value as a number, a missing one left out |
| unit | `unit/db/schemas/entity.schema.test.ts`                                 | the entity's own wiring: its columns, date coercion, its sort allowlist                                                                                                |
| unit | `unit/controllers/*.test.ts`                                            | list decoding and every 400, 404 mapping, 201/204, an unexpected error forwarded; health `ok` and 503 with `cause`                                                     |
| unit | `unit/middlewares/error.middleware.test.ts`                             | an `HTTPException` shown at `warn`, anything else a 500 at `error`                                                                                                     |
| DAO  | `db/entity.dao.test.ts`                                                 | every method's happy path and edges; `list` pagination, sort, each filter kind, combinations, hostile input as data                                                    |
| API  | `api/entity.api.test.ts`                                                | a real query string from seeded rows with the right totals, the CRUD round trip, malformed JSON 400, over 100 kB 413, unmatched path 404                               |

## Conventions

### Layout

| Path               | Holds                                                                              |
| ------------------ | ---------------------------------------------------------------------------------- |
| `src/server.ts`    | the composition root: the pool, the DAOs, the `AppContext`, the listener, shutdown |
| `src/app.ts`       | `createApp(context)`: middleware, every route, the not-found and error handlers    |
| `src/controllers/` | one file per resource, one handler per route                                       |
| `src/daos/`        | one DAO per table                                                                  |
| `src/db/`          | the client, the schema registry, one schema file per resource                      |
| `tests/`           | `unit/` mirrors `src/`; `db/` per DAO; `api/` per resource; `utils/`               |
| `db/`              | `scripts/init.sql`, the bind-mounted data, and the generated `migrations/`         |

### Lint

- **No private function or class beside a file's exports in `src/`** (`no-restricted-syntax`): a step is written where it is
  used, and a concern of its own gets a file of its own, a helper, a middleware or a model. The helpers hold several
  functions by design, and `server.ts` is the script that starts everything, so both are exempt.

### Commands

| Command                                      | Does                                                    | Needs                          |
| -------------------------------------------- | ------------------------------------------------------- | ------------------------------ |
| `pnpm dev`                                   | the API with `node --watch`, logs through `pino-pretty` | Postgres, `.env`               |
| `pnpm build` / `pnpm start`                  | compile to `dist/` / run it                             | — / Postgres, `.env`           |
| `pnpm test:integration`                      | the `db` and `api` projects (Testcontainers)            | Docker, `db/migrations/`       |
| `pnpm compose:up` / `pnpm compose:down`      | the API image next to Postgres                          | Docker                         |
| `pnpm db:generate --name <n>` / `db:migrate` | write a migration / apply pending ones                  | `.env`, Postgres for `migrate` |

`build`, `typecheck`, `test`, `lint` and `format:check` are the five required checks.

### HTTP contract

Routes follow the REST API concept; the `entity` resource's routes, answers and errors are the Starter's, the template
every later resource copies.

### Testing tiers

| Tier       | Lives in                       | Real                                                                           | Run                     |
| ---------- | ------------------------------ | ------------------------------------------------------------------------------ | ----------------------- |
| unit       | `tests/unit/` (mirrors `src/`) | the handler through `createApp(stub).request()`, so the route too; DAO stubbed | `pnpm test`             |
| DAO        | `tests/db/`                    | DAO, Drizzle, Postgres                                                         | `pnpm test:integration` |
| end to end | `tests/api/`                   | HTTP, Hono, controllers, DAO, Postgres                                         | `pnpm test:integration` |

| Change                             | Tests                                                                         |
| ---------------------------------- | ----------------------------------------------------------------------------- |
| a filter operator or scalar kind   | the translator and builder unit tests; a DAO case only if Postgres decides it |
| a filterable or sortable column    | the resource's schema test                                                    |
| a validation rule or error mapping | the controller unit test                                                      |
| a route                            | the controller unit test and the resource's API test                          |
| a DAO method or query path         | the DAO test and the API test for its route                                   |
| a change to `app.ts`               | the API test                                                                  |

### Adding a resource

As the Resource operations concept says, a new resource copies `entity` layer by layer, with its tests. The files, in
order:

Copy `entity.schema.ts` (the same order, no comments) and register the table in `db/schema.ts`; copy `entity.dao.ts`;
add the DAO to `AppContext` and build it in `server.ts`; copy `entity.controller.ts` and mount its handlers in `app.ts`;
add the schema, controller (with a stub in `createStubContext`), DAO (with a seed file) and API tests; then
`pnpm db:generate --name add-<resource>` and `pnpm db:migrate`.

### Before you merge

- [ ] The five checks pass; `pnpm test:integration` if you touched the DAOs, schemas, controllers or `app.ts`.

## Smoke test

```sh
pnpm db:generate --name init                  # exactly one migration
pnpm compose:up                               # db healthy, migrate exits 0, then api
pnpm test:integration
curl -s "http://localhost:${PORT:-3000}/health"   # {"status":"ok","db":"up",…}, on the PORT in .env
```

`docker compose ps -a --format '{{.Service}} {{.ExitCode}}'` shows `migrate` exited 0. Through the API, `POST /entities` creates, a filtered, sorted, paged
`GET /entities` answers `{ items, total, page, pageSize, totalPages }`, an unknown filter field is a 400, `PATCH`
updates, `DELETE` answers 204 and then 404.
