# Oxc toolchain spec

This spec moves the five TypeScript repos from ESLint and Prettier to the Oxc toolchain: Oxlint for linting and Oxfmt for formatting. It also adds type-aware linting and a shared lint config package. It came out of a grilling session and is the current copy: if this spec and a ticket disagree, this spec wins.

The repos are akli-ui, personal-website, pokedex, akli-infrastructure and paper-plane, plus a new repo, oxlint-config.

Terms used throughout:

- **Baseline**: the lint rules every repo shares.
- **Layer**: one named, importable piece of the shared config (`base`, `typeAware`, `react`, `vitest`, `jest`). Each repo combines the layers it needs and adds its own rules on top.
- **Tool swap**: the pull request that replaces ESLint and Prettier in a repo, keeping the rules as they are apart from the changes listed here.
- **Type-aware PR**: the pull request that follows a repo's tool swap and turns on lint rules that use type information.
- **Gates**: the three CI checks every repo runs: `lint`, `check:format` and `typecheck`.

## Problem Statement

Each repo carries its own ESLint setup: ESLint, typescript-eslint's parser and plugin, `eslint-config-prettier`, an import plugin, and React, hooks, refresh, a11y and test plugins. That makes about ten lint packages per repo, plus Prettier. Every one of them needs Dependabot bumps, and plugins regularly lag behind new ESLint majors.

The setups have also drifted:

- **akli-infrastructure has no formatter.** It has no Prettier dependency, config or CI step.
- **pokedex formats with Prettier's defaults** (semicolons, double quotes) because it has no `.prettierrc`. The other repos use semicolon-free, single-quoted code.
- **akli-infrastructure uses function declarations.** About 40 files use them, while the other repos enforce `const` arrow functions with `func-style`.
- **Only akli-infrastructure enforces `consistent-type-imports`.**
- **personal-website and pokedex never type-check.** `vite build` strips types without checking them, and neither CI runs `tsc`. Both type-check cleanly today, but nothing stops errors from creeping in.
- **Type information is loaded but never used.** personal-website, akli-ui and akli-infrastructure point ESLint at a tsconfig, but they enable none of the rules that use type information. They pay the cost and get nothing back.
- **Script names differ.** personal-website runs `format:check`, while akli-ui and paper-plane run `check:format`.
- **pokedex is behind on tooling.** It runs Node 22 in CI with no `.nvmrc` and uses pnpm 10. The other repos pin Node 24.18 and pnpm 11.9.
- **paper-plane and pokedex have no Dependabot config.**

Speed is a side benefit rather than the reason for this work. Lint takes 2–4 seconds per repo today and formatting about a second.

## Solution

Every repo lints with Oxlint and formats with Oxfmt.

The lint config comes from a new package, `@akli-dev/oxlint-config`, published from `vandelay87/oxlint-config`. It exports layers, and each repo's `oxlint.config.ts` combines the layers it needs, adding only its own rules: browser or Node globals, paper-plane's deterministic-maths bans, and so on.

Oxfmt runs with its defaults, plus import sorting, which replaces the `import/order` rule. Oxfmt can't extend a shared config, and with all defaults the config is too small to need sharing, so each repo keeps its own.

Every repo then turns on type-aware linting and ends with the same scripts, the same gates and the same editor setup. Every gate passes at zero errors and zero warnings.

akli-ui goes first. The baseline is worked out there with a local config, then moved into the package before any other repo starts. The order after that is personal-website, pokedex, akli-infrastructure and paper-plane. paper-plane goes last because it needs a JS plugin for one rule.

## User Stories

1. As the maintainer, I want one lint package and one formatter in place of about ten ESLint packages and Prettier, so that there are fewer dependencies to bump and fewer plugin incompatibilities.
2. As the maintainer, I want every repo to share one baseline, so that a rule means the same thing everywhere.
3. As the maintainer, I want the baseline published as a versioned package, so that a rule change is made once and reaches every repo through a dependency bump.
4. As the maintainer, I want the package split into layers, so that a Node-only repo doesn't load React rules and a repo-specific rule never leaks into the others.
5. As the maintainer, I want type-aware rules in their own layer, so that a repo can do its tool swap before it turns them on.
6. As the maintainer, I want every repo formatted with Oxfmt's defaults, so that the code follows the ecosystem norm and the formatter config stays almost empty.
7. As the maintainer, I want akli-infrastructure formatted like every other repo, so that moving between repos doesn't mean switching styles.
8. As the maintainer, I want imports sorted by the formatter, so that import order is fixed on save instead of reported as a lint error.
9. As the maintainer, I want function declarations replaced with `const` arrow functions in every repo, so that all five repos write functions the same way.
10. As the maintainer, I want `consistent-type-imports` in every repo, so that type-only imports are always marked and erased from the output.
11. As the maintainer, I want the `correctness`, `suspicious` and `perf` rule categories on as errors, so that lint catches more real bugs than it does today.
12. As the maintainer, I want CI to fail on lint warnings, so that warnings can't pile up unnoticed.
13. As the maintainer, I want type-aware rules such as `no-floating-promises` in every repo, so that bugs that only type information can reveal get caught.
14. As the maintainer, I want every repo to type-check in CI, so that a type error can't reach `main`.
15. As the maintainer, I want lint and type-check to cover the same files, so that tests and config files are type-checked too.
16. As the maintainer, I want the same script names in every repo, so that the same command works in every repo.
17. As the maintainer, I want each repo's reformat in a commit of its own that `git blame` skips, so that blame still points at real changes.
18. As the maintainer, I want the formatting-only diff kept apart from the lint and config changes, so that each can be reviewed on its own.
19. As the maintainer, I want paper-plane's ban on `**` and engine-dependent `Math` functions kept, so that the browser and Lambda still simulate identical flights.
20. As the maintainer, I want the editor to format and fix lint issues on save with the Oxc extension, so that the gates rarely fail on something the editor could have fixed.
21. As the maintainer, I want Dependabot to bump every Oxc package together, so that Oxlint, Oxfmt, the type-aware backend, the JS plugin and the shared config never drift apart.
22. As the maintainer, I want pokedex on the same Node and pnpm versions as the other repos, so that the shared config's requirements hold everywhere.
23. As the maintainer, I want each repo's CLAUDE.md and README to describe the new tools, so that agents and readers aren't told to run ESLint or Prettier.
24. As the maintainer, I want the oxlint-config repo set up with the agent skills workflow and the same GitHub settings as the other repos, so that it is planned, built and protected the same way.
25. As a visitor to any of the sites, I want nothing to change in what I see, so that this work stays invisible to me.

## Implementation Decisions

### Tools

- **Oxlint** for linting and **Oxfmt** for formatting, with the latest versions at the time of each tool swap. Both have their own release cycle. Oxfmt has no 1.0 yet and matches Prettier's output on about 96% of Prettier's conformance files.
- **`oxlint-tsgolint`** is the type-aware backend.
- **`oxlint-plugin-eslint`** runs ESLint's own `no-restricted-syntax` in paper-plane only, as `eslint-js/no-restricted-syntax`. JS plugins are alpha, so this is the only JS plugin and is used for that single rule.
- Every ESLint package, `eslint-config-prettier`, Prettier and `globals` (where only the ESLint config used it) are removed. So are every ESLint config file and every `.prettierrc` and `.prettierignore`.

### Formatting

- **Oxfmt's defaults throughout:** semicolons, double quotes, `trailingComma: "all"` and a print width of 100. The only setting turned on is **`sortImports`**, with its default groups. It replaces `import/order`.
- **Ignored paths carry over** from each `.prettierignore` into Oxfmt's ignore patterns:
  - personal-website's vendored design bundle and blog post MDX.
  - akli-ui's and paper-plane's changelogs, changesets and delivered public assets.
  - paper-plane's golden-flights fixture.
  - Every lockfile.
- **Oxfmt formats every file type it supports natively**, including JSON, CSS, Markdown and YAML, as Prettier did. Terraform stays with `terraform fmt`.
- **Each tool swap reformats the repo in a single commit** containing nothing else. Its hash goes into `.git-blame-ignore-revs`.

### Shared lint config package

- **`@akli-dev/oxlint-config`**, published to npm from the new public repo **`vandelay87/oxlint-config`**. It is released with changesets and npm provenance, the same way as `@akli-dev/ui`.
- **Every repo uses `oxlint.config.ts`**, which imports layers from the package. Oxlint's JSON config can't extend from a package. TS configs need Node 22.18 or later, which every repo meets once pokedex moves to Node 24.
- **Layers:**
  - **`base`**:
    - The `correctness`, `suspicious` and `perf` categories as errors, with the `typescript` and `import` plugins.
    - `func-style: expression`, `prefer-arrow-callback` and `consistent-type-imports`.
    - `no-unused-vars` with `argsIgnorePattern: "^_"` and `varsIgnorePattern: "^_"`, written out explicitly, because an options object turns off Oxlint's `^_` default.
  - **`typeAware`**: turns on type-aware linting and the type-aware rules from typescript-eslint's recommended type-checked set that Oxlint supports.
  - **`react`**: the react, react-hooks (including the React Compiler rules), react-refresh `only-export-components` (with `allowConstantExport`) and jsx-a11y recommended rules. jsx-a11y rules are listed one by one because Oxlint has no recommended preset. `react/prop-types`, `react/react-in-jsx-scope` and `react/jsx-no-target-blank` stay off, as they are today.
  - **`vitest`**: the vitest recommended rules, with `expect-expect` accepting `expect*` assertion helpers, and `varsIgnorePattern` also allowing `^mock` in test files.
  - **`jest`**: the same for jest, with `expect-expect` off as it is today in akli-infrastructure.
- **Rules every repo has today but Oxlint lacks:**
  - `import/order` moves to Oxfmt's `sortImports`.
  - paper-plane's `**` ban moves to the JS plugin.
  - No other rule is dropped. The tool swap compares the old and new rule lists and gives a reason for every difference.
- **Repo-specific rules stay in each repo's own config:**
  - Globals: browser, Node, `awslambda`.
  - paper-plane's restrictions on core's imports, globals and `Math` functions.
  - paper-plane's test overrides.
- **The package is the shared config for every repo except akli-ui's tool swap and type-aware PR.** akli-ui works out the baseline locally first. Building the package, publishing it and switching akli-ui to it are separate steps, all finished before personal-website starts.

### Type-aware linting

- **Each repo's type-aware PR** adds the `typeAware` layer and fixes everything it reports. It also removes `tsconfig.eslint.json` and the `parserOptions.project` setup wherever they exist.
- **Every TS file that lint covers belongs to a tsconfig that `typecheck` checks.** Tests, config files and scripts that `tsconfig.eslint.json` used to add for ESLint's sake are now type-checked as well.
- **The type-aware backend uses its own TypeScript 7.** The repos' own TypeScript versions, which `typecheck` uses, don't change.

### Scripts and gates

Every repo has the same scripts:

| Script | Runs |
| --- | --- |
| `lint` | Oxlint, failing on warnings |
| `lint:fix` | Oxlint with fixes |
| `format` | Oxfmt, writing changes |
| `check:format` | Oxfmt in check mode |
| `typecheck` | `tsc --noEmit` (`pnpm -r typecheck` in paper-plane) |

- **CI runs the gates on every pull request.** These are `lint`, `check:format` and `typecheck`, alongside each repo's existing checks.
- **personal-website and pokedex gain `typecheck`.** personal-website's `format:check` is renamed to `check:format`.
- **A repo's migration is done when all three gates pass in CI** with zero errors and zero warnings.

### Editor

- **Every repo commits `.vscode/extensions.json`**, recommending the official Oxc extension.
- **Every repo commits `.vscode/settings.json`**, making Oxc the default formatter and turning on format-on-save and lint fixes on save.

### Dependencies

- **One Dependabot group, `oxc`**, covers `oxlint`, `oxfmt`, `oxlint-tsgolint`, `oxlint-plugin-eslint` and `@akli-dev/oxlint-config`, so they are always bumped together.
- **paper-plane and pokedex gain a Dependabot config**, matching akli-ui's.

### Per-repo notes

- **akli-ui:** the pilot. Its tool swap and type-aware PR settle the baseline, and then the package is extracted from it.
- **personal-website:** the first repo to use the package. Blog MDX stays excluded from formatting.
- **pokedex:**
  - Moves to Node 24.18, with `.nvmrc` and `engines` added and CI reading the version from `.nvmrc`.
  - Moves to pnpm 11.
  - Gains `typecheck` and Dependabot.
  - Its `eslint-plugin-vitest` is the old package name; it is replaced like the rest.
- **akli-infrastructure:**
  - Formatted for the first time.
  - Every function declaration becomes a `const` arrow function by hand, because Oxlint's `func-style` has no auto-fix yet.
  - Uses the `jest` layer with Node globals.
- **paper-plane:**
  - Keeps every restriction on core.
  - `Math.*` bans move to Oxlint's native `no-restricted-properties`, and the import and global restrictions to its native equivalents.
  - The `**` and `**=` bans move to `eslint-js/no-restricted-syntax`.
  - Gains Dependabot.

### Repo settings

- **`vandelay87/oxlint-config` matches the other repos' GitHub settings.** All of these are in place except the required CI check, which comes with the package:
  - Public.
  - Branches deleted on merge.
  - `main` protected: pull requests required with no approvals needed, admins included, no force pushes and no deletion.
  - Its CI check is required and branches must be up to date before merging, as in akli-ui and paper-plane.
  - Secret scanning and push protection on.

### Documentation

- **Every repo's CLAUDE.md and README** replace every mention of ESLint and Prettier with the new tools and script names.
- **The oxlint-config repo** gets a README covering the layers and how to combine them, a CHANGELOG managed by changesets, and the agent skills workflow setup: the `Agent skills` section in CLAUDE.md, `docs/agents/` and empty `docs/adr/` and `docs/specs/` folders.

## Testing Decisions

- **Each repo's gates are its tests.** A tool swap or type-aware PR is correct when `lint`, `check:format`, `typecheck` and the repo's existing tests and builds pass in CI. Because nothing visitors see changes, the existing unit, component and end-to-end suites must pass unchanged.
- **Every rule that moves gets checked by hand once in its tool swap.** A deliberate violation is introduced locally to confirm the new setup reports it, then removed. This covers house rules such as `func-style` and the `^_` patterns, and paper-plane's `**` and `Math.*` bans.
- **The package is tested at its public interface:** each exported layer is run through the Oxlint CLI against small fixture files. Each fixture either must pass or must report a named rule, for example: a function declaration fails `base`, `_unused` passes `base`, an unawaited promise fails `typeAware`, and a hook called conditionally fails `react`. The tests run under Vitest in the package's CI.
- **Formatting is checked by `check:format`** and by reviewing each reformat commit, which contains formatting only.

## Out of Scope

- Any change to what users of the sites see.
- Rules from Oxlint's `pedantic`, `style`, `restriction` and `nursery` categories, beyond the house rules listed here.
- Sharing tsconfig bases or the Oxfmt config through a package.
- Moving any repo into a monorepo.
- Upgrading the repos' own TypeScript versions.
- Other repos, such as sand-box and pile-up.
- Replacing `terraform fmt` or any custom `check:*` script.

## Further Notes

- **Ticket order:**
  1. akli-ui tool swap, then its type-aware PR.
  2. The package in `vandelay87/oxlint-config`, then its first publish, which is a human step because npm trusted publishing is set up on npmjs.com. Then akli-ui switches to the package.
  3. personal-website tool swap, then its type-aware PR. personal-website is the package's first consumer outside akli-ui.
  4. pokedex, akli-infrastructure and paper-plane, each a tool swap followed by its type-aware PR. They depend only on personal-website's tool swap, not on each other.

  Two preparation tickets can start straight away:
  - pokedex's Node, pnpm, Dependabot and `typecheck` changes.
  - akli-infrastructure's switch to `const` arrow functions under its current ESLint.

  Each ticket lives in the repo it changes. `vandelay87/oxlint-config` already exists, with the repo settings and agent skills workflow but no package yet.
- **Alpha and pre-1.0 parts:** Oxfmt and the JS plugin API are pre-1.0 and can change between versions. Every Oxc bump arrives as one grouped Dependabot PR and runs the gates, so a breaking change fails CI instead of slipping through.
- **If the copies of a layer's rules ever need to differ between repos**, the difference goes in that repo's own config, not in a new layer, unless more than one repo needs it.
