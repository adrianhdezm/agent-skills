---
type: Technology
title: ESLint
description: flat config, type-checked rules, the shared rules, framework presets
resource: https://eslint.org
role: tooling
detect:
  files: ['eslint.config.*']
aliases: [ESLint, eslint]
---
# ESLint

How code is linted: flat config, one shared rule set, framework presets on top, and overrides that say why.

## Use it like this

- **`defineConfig` and `globalIgnores` from `eslint/config`**, the flat config, one per package: `eslint.config.js`, or
  `.mjs` in a package whose manifest is not `"type": "module"`.
- **The blocks, in this order:** ignores; `js.configs.recommended`; the language's preset; `languageOptions` with the
  parser options, and a comment naming which project each folder belongs to; the framework presets; the formatter's
  off-switch config; the shared rules; per-folder overrides, each with a comment saying why; the test files' block.
- **Size guardrails are warnings**, so one reads as a nudge in the editor. A stack that passes `--max-warnings 0` turns
  them into a failing check; the others let them warn. One that fires asks what the unit is: it is split by meaning,
  into a unit with a file of its own, and never by cutting a private function out beside it. Where a limit does not fit
  a kind of file, as the line count of a file that is one long declaration, an override for that file pattern turns it
  off and says why.
- **Generated and vendored code goes in `globalIgnores`**, not under a rule override.
- **A deprecated import is a lint error, not only a pitfall**: `no-restricted-imports` names the module and its
  replacement in `message`, scoped to the folders where it would appear, so the old path cannot come back.

## Required values

The shared rules ESLint itself provides, under `// Correctness`, `// Complexity and size guardrails` and
`// Clarity and simplicity`:

| Group       | Rule                                                                                                                       | Setting                                                          |
| ----------- | -------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Correctness | `curly`                                                                                                                    | `error`                                                          |
| Size        | `complexity` 10, `max-depth` 4, `max-lines-per-function` 75, `max-statements` 20, `max-params` 4, `max-nested-callbacks` 3 | `warn`                                                           |
|             | `max-lines`                                                                                                                | `warn`, `{ max: 400, skipBlankLines: true, skipComments: true }` |
| Clarity     | `no-else-return`, `no-nested-ternary`, `no-unneeded-ternary`                                                               | `warn`                                                           |

Every package ignores, besides what its framework or runtime generates: `**/node_modules/**`, `**/coverage/**`,
`**/.cache/**`, `**/*.tsbuildinfo`, its build output, and an ESLint config that no type-checked project
includes.

The test files' block turns off `max-lines-per-function`, `max-nested-callbacks` and `max-statements`: a `describe`
holds every case for one module.

## Pitfalls

- **A framework plugin's peer range can hold ESLint back a major**: check each plugin's `peerDependencies` before
  lifting it, and install the major they all accept.

## Conventions

- **`pnpm lint` reports code problems**; formatting is not its job.
- **Always braces** (`curly`), even around a one-line body.
- **Size guardrails warn** (complexity 10, depth 4, 75 lines per function, 20 statements, 4 parameters, 400 lines per
  file, 3 nested callbacks): a unit past one is split by meaning, into a unit with a file of its own, never by a private
  function beside it; a limit that does not fit a kind of file is overridden for that file pattern, with the reason.
- **An override is per folder or file pattern, with a comment saying why**, never a blanket `eslint-disable` at the top
  of a file. A single-line disable names the rule and carries its reason.
- **Generated and vendored code is ignored**, never patched with overrides.
- **A deprecated import is forbidden with `no-restricted-imports`**, its `message` naming the replacement.
