# SPEC: Scaffold a Node.js SDK project

| | |
|---|---|
| Spec version | 1.0.0 |
| Date | 2026-12-14 |
| Source of truth | The guide "V2: How to create an SDK project, step by step", called "the source" below |
| Audience | Any LLM or coding agent, with or without file and shell tools |
| Output | A Node.js/TypeScript SDK workspace containing one generated SDK package |

This document is the whole instruction. You do not need the source to follow it: section 3 restates every rule from the source with its ID. Where this spec adds a decision the source does not make, the decision is marked **[DEFAULT]** and listed in section 12. A rule from the source always wins over a **[DEFAULT]**.

The words MUST, MUST NOT, SHOULD and MAY are used as in RFC 2119.

---

## 1. Your task

Generate the scaffold of an SDK project: the directory layout, configuration, typed public contract, configuration and secrets wiring, test harness, examples harness, documentation skeletons, repository checks and CI definition. The scaffold is finished when the exit checks in section 10 pass.

The scaffold covers the ten steps of the source as follows:

| Step | Name | What the scaffold delivers |
|---|---|---|
| 1 | Investigate the provider | `docs/provider/` with a place for the vendored spec, a curl reference, and a filled capability table. Open questions written down. |
| 2 | Classify and name | Names that pass the scope check. A registry entry. |
| 3 | Write the design layers | Design docs filled from the inputs, each layer linked up and down, plus non-goals. |
| 4 | Scaffold from the template | The generator, the template, and the package the generator wrote. Lint, typecheck and test pass on the empty package. |
| 5 | Define the public contract | Types, exports map, error codes, the surface file, a tier on every capability. |
| 6 | Wire configuration and secrets | Config loader, `check:credentials`, `SETUP.md`, `docs/keychain-env.md`. |
| 7 | Build the core | Typed contracts and a mock transport. Capability bodies are stubs marked `TODO(step-7)`. |
| 8 | Write runnable examples | `examples/config.mjs`, the paced runner, one example stub per capability. `examples-list` works offline. |
| 9 | Verify everything | Unit, contract, shared-spec and live test harnesses. Repo checks. CI workflow. |
| 10 | Document and publish | Doc skeletons and the publish gate. **You MUST NOT publish.** |

Steps 1 to 6 are done for real. Steps 7 to 10 are prepared: the structure, contracts and gates exist, and the provider-specific bodies are left as marked stubs for the engineer or a later run.

---

## 2. How to execute this spec

### 2.1 Order of work

1. **Read the inputs.** Take them from `sdk.inputs.yaml` if the user supplied one (schema in section 4), otherwise from the conversation.
2. **Resolve what is missing.** For each required input that is absent, ask the user once, all questions together. If you cannot ask, stop and list the missing inputs. Do not invent a provider, a scope, a capability or a credential name.
3. **Inspect the target directory.** If a workspace already exists (a root `package.json` with `workspaces` and a `registry.json`), go to mode B. Otherwise use mode A.
4. **Generate.**
   - **Mode A, new workspace.** Create the workspace files (section 5), the shared core package (section 6), the template and the generator (section 7). Then create the SDK package by running the generator with `make scaffold INPUTS=<file>`. If you have no shell, emit the files the generator would write and say in your report that the generator was not executed.
   - **Mode B, existing workspace.** Run the existing generator to add the package: `make scaffold INPUTS=<file>`, or `make new INPUTS=<file>` to scaffold, fix and verify in one command. Do not copy a sibling package. Do not rewrite workspace files; if one of them conflicts with this spec, report the conflict and leave the file alone.
5. **Fill** the generated package from the inputs (sections 8 and 9).
6. **Verify** with the exit checks (section 10).
7. **Report** in the format of section 11.

### 2.2 If you have no file or shell tools

Emit every file as its own fenced code block, preceded by a line that holds only the path relative to the workspace root, like this:

````
FILE: sdks/design-sdk-figma/package.json
```json
{ ... }
```
````

Emit files in the order of sections 5 to 9. Do not abbreviate a file with "..." or "rest unchanged". End with the report of section 11, and mark every exit check you could not run as `NOT RUN`.

### 2.3 Rules that hold throughout

- Never write a secret, token or real credential into any file. Use environment variable names only.
- Never write an absolute host path into a script, test, config or doc. Resolve paths relative to the calling file (`import.meta.url`).
- Never load a `.env` file and never assign to `process.env`.
- Never run `npm publish`, `git push`, or a live example or live test that spends provider quota, unless the user asked for it in this session.
- Never add a second list of packages, test keys or versions. Each list lives in one file (section 5.3).
- Never drop a provider option or event silently. What is not supported is declared in the capability table and in `docs/limitations.md`.
- If the source and the user's input disagree, follow the user and record the deviation in the report.

---

## 3. Foundations (normative, from the source)

Every file you generate must be consistent with these. IDs are cited throughout this spec and MUST be cited in the design docs you generate.

### 3.1 Principles: why

| ID | Principle | Rule |
|---|---|---|
| P1 | Foundation, not application | An SDK holds no business logic and never depends on the systems that consume it. |
| P2 | Preserve the provider; declare the gaps | Keep provider features reachable, label what is shared and what is provider-only, never drop an option silently. |
| P3 | Every call is governed | All operations pass one pipeline where limits, hooks, telemetry and errors always apply. |
| P4 | Output is untrusted until code checks it | Validate, repair within bounds, then verify in code. |
| P5 | Secure by default | Secrets come from the environment or keychain, TLS stays on, nothing sensitive is logged. |
| P6 | Bounded resources | Estimate before use, cap by policy, account after use: tokens, retries, time, processes. |
| P7 | Contracts are executable | A promise counts only while a check fails the build when it breaks. |
| P8 | Lean core that degrades gracefully | Few dependencies; a missing optional part never takes down the main path. |
| P9 | Explicit lifecycle and ownership | Whoever opens a resource closes it; closing never kills what the SDK did not start. |
| P10 | One source of truth | Each list (packages, test keys, versions, config) lives in one file that everything reads. |

### 3.2 Primitives: the parts every SDK is built from

| ID | Primitive | Rule |
|---|---|---|
| M1 | Client facade | One entry class, safe defaults, launch/connect/close, escape hatches to the upstream client. |
| M2 | Config loader | Explicit options, then env, then defaults; validated before the first call. |
| M3 | Coded errors | One base error with a code union, cause kept, retryable flag. |
| M4 | Transport core | Pluggable fetch with rate limit, bounded retry, cache, proxy, CA support, interceptors. |
| M5 | Capabilities | One module per operation, each testable alone. |
| M6 | Pipeline and hooks | A fixed run pipeline; hooks can veto, events only observe. |
| M7 | Budget and usage | Preflight estimate, ceilings that block or warn, usage from the provider. |
| M8 | Events and telemetry | `sdk.initialized`, `execution.started`, `execution.completed`, `execution.failed`, `sdk.closed`; consumer-supplied logger. |
| M9 | Surface file | Machine-readable exports and capability manifest (`surface.json` or `capabilities.yaml`). |
| M10 | Testing export | Mock transport and fixtures shipped as a `./testing` subpath. |

### 3.3 Standards: fixed conventions, no local choice

| ID | Standard | Rule |
|---|---|---|
| T1 | Naming | `<domain>-sdk-<provider>`, `<domain>-agent-sdk-<provider>`, `<tool>-sdk`; one npm scope. |
| T2 | Layout | `packages/ts` (and `packages/py`) when more languages are planned, otherwise one root package. |
| T3 | Package config | ESM, strict NodeNext tsconfig, `.d.ts` output, exports map, one Node floor, files list. |
| T4 | Lint and format | One shared Biome config pinned to an exact version, mirrored in `.editorconfig`. |
| T5 | Workspace | npm workspaces, one committed lockfile, no phantom dependencies. |
| T6 | Make targets | `install`, `build`, `typecheck`, `lint`, `test`, `test:integration`, `examples-list`, `examples`, `check:credentials`. |
| T7 | Docs set | README (V1 blueprint), SETUP, keychain-env, contract docs, LEARNINGS. |
| T8 | Secrets | Tokens only in env, filled from the keychain; no token means print the commands and exit 0. |
| T9 | Versioning | Semver per package, a changelog, a new `vNNN` folder only for a rewrite. |
| T10 | CI gates | Lint, typecheck, unit, contract and conformance, scope, phantom deps, secret scan. |

### 3.4 Patterns: proven solutions

| ID | Pattern | Rule |
|---|---|---|
| N1 | Managed vs attached | Launch a fresh runtime or connect to a running one; close detaches only. |
| N2 | Primitives plus helpers | Single-action methods next to one-call workflows. |
| N3 | Capability tiers | HARNESS (shared), PASSTHROUGH (forwarded), SDK-NATIVE (provider-only), with a promotion rule. |
| N4 | Shared core package | Provider-neutral engine as a workspace dependency, not copied files. |
| N5 | Scaffold generator | New packages come from the template by one command. |
| N6 | Discovered registry | Scripts walk the tree or read one registry file; no hand-written lists. |
| N7 | Env-driven examples | `examples/config.mjs` plus a paced runner: `examples-list` is free, `examples` spends. |
| N8 | Shared spec suite | One behaviour suite run against every provider on a mock transport. |
| N9 | Test-data manifest | Live inputs from one manifest, resolved relative to the calling file. |
| N10 | Gated publish | Preview the copy set, secret-scan, then mirror; the gate cannot be bypassed. |

### 3.5 Steps and their gates

| Step | Uses | Done when |
|---|---|---|
| 1 Investigate the provider | P2, P5, T7, M9 | `docs/` holds the spec and a capability table; open questions are written down. |
| 2 Classify and name | P1, P10, T1, T2, N6 | Names pass the scope check; the registry lists the package. |
| 3 Write the design layers | P1, P7, T7, N3 | The design docs lint clean and every capability traces to a principle. |
| 4 Scaffold from the template | P8, P10, T3 to T6, N4, N5 | `make lint typecheck test` passes on the empty package. |
| 5 Define the public contract | P2, P7, T3, N3, M3, M9 | The surface check passes; no `any` in public types; every export has a type. |
| 6 Wire configuration and secrets | P5, T8, M2 | With no token the run prints its commands and exits 0; secrets never appear in logs. |
| 7 Build the core | P3, P4, P6, P9, T3, N1, N2, M1, M4 to M8 | Every capability has unit tests on the mock transport; `close()` leaves external resources alone. |
| 8 Write runnable examples | P6, T6, N7 | `examples-list` runs offline; every capability appears in at least one example. |
| 9 Verify everything | P7, P10, T10, N6, N8, N9, M10 | All CI gates are green in hosted CI, not only locally. |
| 10 Document and publish | P5, P7, T7, T9, N10 | The Definition of Done list is ticked and the secret scan is clean. |

The source also names "enhancement cards" absorbed by each step (SDK S1 to S12, Figma F1 to F12). Their content is not in the source. Section 12 says how to treat them.

### 3.6 Definition of done (from the source)

1. Structure follows the standards (T1 to T6) and was generated, not copied.
2. The public surface is typed and matches the surface file.
3. Every capability is labelled with its tier and has an example.
4. Configuration is validated; secrets come only from the environment.
5. Unit, contract and shared-spec tests pass offline; live tests pass or skip cleanly.
6. Repo checks pass: scope, phantom deps, registry, Biome.
7. README, SETUP and limitations match the real behaviour.
8. The publish preview was reviewed and the secret scan is clean.

### 3.7 Anti-patterns to reject

1. Copying a sibling package instead of running the generator.
2. A second list of packages, test keys or versions.
3. Application logic or a dependency on a consumer inside the SDK.
4. Silently dropping a provider option or event.
5. Retrying side-effecting calls without proven idempotency.
6. Absolute host paths in scripts or tests.
7. Loading `.env` files or changing global process env implicitly.
8. A green live suite that ran zero inputs.

---

## 4. Inputs

A filled example is in `sdk.inputs.example.yaml` next to this file.

| Key | Required | Meaning |
|---|---|---|
| `kind` | yes | `provider`, `agent` or `tooling`. Selects the naming pattern (T1). |
| `domain` | for `provider` and `agent` | Lowercase domain word, for example `design`. |
| `provider` | for `provider` and `agent` | Lowercase provider word, for example `figma`. |
| `tool` | for `tooling` | Lowercase tool word. |
| `npm_scope` | yes | The single npm scope, with the `@`, for example `@internal`. |
| `description` | yes | One sentence saying what the SDK wraps. |
| `languages_planned` | yes | List. `[ts]` means one root package. More than one entry selects the `packages/ts` layout (T2). |
| `node_floor` | yes | One Node major, for example `22`. Must be a release line that is still supported on the day you generate. |
| `versions.biome`, `versions.typescript`, `versions.types_node` | yes | Exact Biome version; TypeScript and `@types/node` versions. If you have a shell, resolve them with `npm view <pkg> version`. If not, ask. Do not guess a version number. |
| `license` | yes | SPDX identifier, or `UNLICENSED`. |
| `provider_spec` | yes | Where the provider's API spec comes from (URL or file), or `unknown`. |
| `credentials` | yes | List of `{ env, description, keychain_service, keychain_account }`. `env` is a variable name, never a value. May be empty for a tooling SDK. |
| `runtime` | yes | `stateless` (plain HTTP API) or `process` (the SDK can launch or attach to a running runtime). Drives N1. |
| `capabilities` | yes | List, at least one entry. See 4.1. |
| `non_goals` | yes | List of things this SDK will not do (step 3). |
| `tenets` | no | List of short product tenets. If absent, write `TODO(step-3)` in `docs/design/tenets.md`. |
| `ci_provider` | no | Default `github-actions`. |
| `mirror_target` | no | Where N10 "mirror" publishes to. Default `none`. |

### 4.1 Capability entry

```yaml
- id: post-comment          # kebab-case, unique
  summary: Post a comment on a file.
  tier: HARNESS              # HARNESS | PASSTHROUGH | SDK-NATIVE  (N3)
  principle: P2              # the principle this capability traces to (step 3)
  idempotent: false          # true only when retrying is proven safe
  status:
    supported: true          # the provider offers it
    implemented: false       # this SDK implements it. The scaffold sets false.
    environment: true        # the target environment allows it
    policy: true             # policy allows it
  permissions: ["file_comments:write"]
  limits: see the provider rate-limit docs
  binaries: []               # required local binaries, if any
```

### 4.2 Derived names

| Name | Rule | Example |
|---|---|---|
| `sdk_name` | `provider`: `<domain>-sdk-<provider>`. `agent`: `<domain>-agent-sdk-<provider>`. `tooling`: `<tool>-sdk`. | `design-sdk-figma` |
| `package_name` | `<npm_scope>/<sdk_name>` | `@internal/design-sdk-figma` |
| `core_name` | `<npm_scope>/core-sdk` **[DEFAULT]** | `@internal/core-sdk` |
| `sdk_dir` | `sdks/<sdk_name>` **[DEFAULT]** | `sdks/design-sdk-figma` |
| `pkg_dir` | `sdk_dir` when `languages_planned` is `[ts]`, otherwise `<sdk_dir>/packages/ts` | |
| `ClientClass` | PascalCase of `<provider>` or `<tool>`, plus `Client` | `FigmaClient` |
| `ENV_PREFIX` | Upper snake case of `sdk_name` | `DESIGN_SDK_FIGMA` |

Every name segment MUST match `[a-z][a-z0-9]*`. `sdk_name` MUST match one of the three T1 patterns. If it does not, stop and report it.

---

## 5. Workspace files (mode A)

### 5.1 Tree

```
<workspace>/
├─ .editorconfig
├─ .gitignore
├─ .nvmrc
├─ .github/workflows/ci.yml
├─ Makefile
├─ biome.json
├─ package.json
├─ package-lock.json          written by npm install, committed
├─ registry.json
├─ tsconfig.base.json
├─ core/                      the shared core package (section 6)
├─ scripts/                   the generator, the runner and the repo checks (section 7)
├─ templates/sdk-package/     the template the generator reads (section 7)
└─ sdks/<sdk_name>/           written by the generator (section 8)
```

### 5.2 File contents

**`package.json`** (root). `core` is listed first so it builds before the packages that import it. The globs discover packages; they are not a list of packages.

```json
{
  "name": "{{workspace_name}}",
  "private": true,
  "type": "module",
  "engines": { "node": ">={{node_floor}}" },
  "workspaces": ["core", "sdks/*", "sdks/*/packages/ts"],
  "devDependencies": {
    "@biomejs/biome": "{{versions.biome}}",
    "@types/node": "{{versions.types_node}}",
    "typescript": "{{versions.typescript}}"
  }
}
```

The Biome version MUST be exact: no `^`, no `~` (T4). Dev tools are declared only here.

**`.nvmrc`**: one line holding `{{node_floor}}`. This file is the single source for the Node floor (T3, P10). Every `engines.node` in the workspace MUST equal `>={{node_floor}}`, and `check-registry` enforces it.

**`tsconfig.base.json`**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "types": ["node"]
  }
}
```

**`biome.json`**. The schema URL carries the same exact version as `package.json`.

```json
{
  "$schema": "https://biomejs.dev/schemas/{{versions.biome}}/schema.json",
  "vcs": { "enabled": true, "clientKind": "git", "useIgnoreFile": true },
  "files": { "includes": ["**", "!**/dist", "!**/.build"] },
  "formatter": { "enabled": true, "indentStyle": "space", "indentWidth": 2, "lineWidth": 100 },
  "linter": {
    "enabled": true,
    "rules": { "recommended": true, "suspicious": { "noExplicitAny": "error" } }
  }
}
```

This shape is valid for Biome 2.x. If the pinned version rejects it, run `biome migrate` and keep the result. After generating files, run `biome check --write .` once so imports and formatting match what `lint` enforces.

**`.editorconfig`** mirrors the Biome formatter (T4):

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 2
max_line_length = 100

[Makefile]
indent_style = tab
```

**`.gitignore`**: `node_modules/`, `dist/`, `.build/`, `*.tgz`, `.env`, `.env.*`. The lockfile is not ignored.

**`Makefile`**. It has two layers. The single-purpose targets each do one thing; their names are fixed by T6. The orchestrators each run a whole flow by calling the single-purpose targets in order, and stop at the first failure. Two target names contain a colon, which is escaped with a backslash in the rule and written plainly on the command line (`make test:integration`). Recipes are indented with a tab. Every target carries a `## description`, which `make help` prints, so the help text has no second list to keep in step (P10).

```make
PKG ?=
INPUTS ?= sdk.inputs.yaml
SPEND ?=
WS := $(if $(PKG),-w $(PKG),--workspaces --if-present)

.DEFAULT_GOAL := help

.PHONY: help install build typecheck lint format test test\:integration examples-list examples \
	check\:credentials checks ci surface scaffold setup new fix verify live publish-preview clean

# --- Single-purpose targets (T6 names are fixed) ---

install: ## Install dependencies from the lockfile
	@if [ -f package-lock.json ]; then npm ci; else npm install; fi

build: ## Compile every package, core first
	npm run build $(WS)

typecheck: build ## Typecheck source and tests
	npm run typecheck $(WS)

lint: ## Check lint and format with Biome
	npm exec -- biome ci .

format: ## Apply Biome fixes and formatting
	npm exec -- biome check --write .

test: build ## Run unit, contract and shared-spec tests, offline
	npm run test $(WS)

test\:integration: build ## Run live tests; they skip unless SDK_LIVE=1
	npm run test:integration $(WS)

examples-list: ## List examples; free and offline
	node scripts/examples.mjs --list $(PKG)

examples: ## Run examples through the paced runner; spends quota
	node scripts/examples.mjs $(PKG)

check\:credentials: ## Report which credentials are set; never prints values
	node scripts/check-credentials.mjs $(PKG)

checks: ## Run repo checks: scope, registry, phantom deps, docs, surface, secret scan
	node scripts/check-scope.mjs
	node scripts/check-registry.mjs
	node scripts/check-phantom-deps.mjs
	node scripts/check-docs.mjs
	node scripts/surface.mjs --check
	node scripts/secret-scan.mjs

ci: lint typecheck test checks ## Run every CI gate (T10)

surface: build ## Regenerate surface.json for every package
	node scripts/surface.mjs --write

scaffold: ## Create one package from INPUTS with the generator
	node scripts/scaffold.mjs --inputs $(INPUTS)

# --- Orchestrators: each runs a whole flow, in order, and stops at the first failure ---

setup: ## First run on a clone: install, build, check credentials, list examples
	$(MAKE) install
	$(MAKE) build
	$(MAKE) check:credentials
	$(MAKE) examples-list

new: ## Add a package: scaffold from INPUTS, relink, fix, then verify
	$(MAKE) scaffold INPUTS=$(INPUTS)
	npm install
	$(MAKE) fix
	$(MAKE) verify

fix: ## Apply everything that can be fixed by a tool: format, then surface
	$(MAKE) format
	$(MAKE) surface

verify: ## Run exit checks 1 to 8 in order, without spending quota
	$(MAKE) install
	$(MAKE) ci
	$(MAKE) check:credentials
	$(MAKE) examples-list
	env -u SDK_LIVE $(MAKE) test:integration

live: ## Run live tests, then examples. Spends quota: needs SPEND=1
	@if [ "$(SPEND)" != "1" ]; then echo "live spends provider quota. Run: make live SPEND=1"; exit 1; fi
	$(MAKE) check:credentials
	SDK_LIVE=1 $(MAKE) test:integration
	$(MAKE) examples

publish-preview: ## Run the publish gate: copy set, secret scan, CI. Publishes nothing
	node scripts/publish-gate.mjs $(PKG)

clean: ## Remove build output; keeps node_modules and the lockfile
	find core sdks -name node_modules -prune -o -type d \( -name dist -o -name .build \) -exec rm -rf {} +

help: ## List targets
	@sed -n 's/^\([a-zA-Z][a-zA-Z0-9_\\:-]*\):.* ## \(.*\)$$/\1|\2/p' $(MAKEFILE_LIST) | sed 's/\\//' | awk -F'|' '{ printf "  %-18s %s\n", $$1, $$2 }'
```

Orchestrators:

| Command | Runs, in order | Use it when |
|---|---|---|
| `make` or `make help` | Prints every target with its description. | You need to see what exists. |
| `make setup` | `install`, `build`, `check:credentials`, `examples-list` | First run on a fresh clone. |
| `make new INPUTS=<file>` | `scaffold`, `npm install`, `fix`, `verify` | Adding a package. This is the one command of N5. |
| `make fix` | `format`, `surface` | A check failed on formatting or on a stale `surface.json`. |
| `make verify` | `install`, `ci`, `check:credentials`, `examples-list`, `test:integration` | Proving the scaffold: exit checks 1 to 8 of section 10. |
| `make ci` | `lint`, `typecheck`, `test`, `checks` | Hosted CI, and before every commit. |
| `make live SPEND=1` | `check:credentials`, `test:integration` with `SDK_LIVE=1`, `examples` | A human chose to spend provider quota. |
| `make publish-preview` | The publish gate of N10. | Reviewing what a publish would ship. Publishes nothing. |
| `make clean` | Removes `dist/` and `.build/` under `core` and `sdks`. | Build output is stale. |

Rules for the orchestrators:

- An orchestrator contains no logic of its own. It calls single-purpose targets with `$(MAKE)`, so the order is fixed and a failure stops the flow with a non-zero exit.
- `PKG=<package name>` narrows `build`, `typecheck`, `test`, `test:integration`, `examples-list`, `examples`, `check:credentials` and `publish-preview` to one package, and passes through the orchestrators. Without `PKG` every workspace runs.
- `make new` calls `npm install`, not `npm ci`, because a new workspace package changes the lockfile. Commit the updated lockfile.
- `make verify` never spends quota: it removes `SDK_LIVE` from the environment before the live suite, so that suite reports skipped.
- `make live` refuses to run without `SPEND=1`. You MUST NOT run it, or `make examples`, unless the user asked for it in this session.
- No target publishes. `make publish-preview` ends before any publish.

**`.github/workflows/ci.yml`** (when `ci_provider` is `github-actions`). Use the current major of each action.

```yaml
name: ci
on:
  push:
  pull_request:
permissions:
  contents: read
jobs:
  gates:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: make install
      - run: make ci
```

Live tests are not part of `ci`. They are opt-in (section 9.3).

### 5.3 Sources of truth (P10)

| List | Lives in | Read by |
|---|---|---|
| Packages | `registry.json` | every script in `scripts/` |
| Test keys (env names of credentials) | `registry.json`, field `credentials` | `check-credentials`, `secret-scan`, live tests, `examples/config.mjs` |
| Node floor | `.nvmrc` | CI, `check-registry` |
| Dev tool versions | root `package.json` | npm |
| Package version | that package's `package.json` | `CHANGELOG.md` check, publish gate |
| Capabilities | `<pkg_dir>/src/capabilities/manifest.ts` | `surface.mjs`, `check-docs`, the examples runner |

No script may hold its own copy of one of these lists.

**`registry.json`**

```json
{
  "scope": "{{npm_scope}}",
  "packages": [
    { "name": "{{core_name}}", "dir": "core", "kind": "core", "language": "ts", "credentials": [] },
    {
      "name": "{{package_name}}",
      "dir": "{{pkg_dir}}",
      "kind": "{{kind}}",
      "language": "ts",
      "credentials": [
        { "env": "FIGMA_API_TOKEN", "keychainService": "figma-api", "keychainAccount": "default" }
      ]
    }
  ]
}
```

`check-registry` fails when a directory matched by the workspace globs is missing from the registry, or the reverse (N6).

---

## 6. The shared core package (N4)

`core/` is a normal workspace package named `{{core_name}}`. SDK packages depend on it through `dependencies` with a caret range that the workspace copy satisfies, so npm links it. Its files are never copied into an SDK package.

It has the same `package.json` shape, `tsconfig.json`, `tsconfig.test.json` and scripts as an SDK package (section 8.2) and zero runtime dependencies (P8).

```
core/
├─ package.json  tsconfig.json  tsconfig.test.json  README.md  CHANGELOG.md
├─ src/
│  ├─ index.ts           explicit named re-exports only
│  ├─ errors.ts          M3
│  ├─ config.ts          M2
│  ├─ transport.ts       M4
│  ├─ pipeline.ts        M6
│  ├─ budget.ts          M7
│  ├─ events.ts          M8
│  ├─ lifecycle.ts       N1, P9
│  └─ testing/
│     ├─ index.ts        M10
│     ├─ mock-transport.ts
│     └─ shared-spec.ts  N8
└─ test/unit/*.test.ts
```

### 6.1 Contracts

The names and shapes below are normative. Internals are yours to write. No `any` appears in an exported type; use `unknown` and narrow.

```ts
// errors.ts (M3)
export type CoreErrorCode =
  | "CONFIG_INVALID" | "CREDENTIALS_MISSING" | "TRANSPORT_FAILED" | "TIMEOUT"
  | "RATE_LIMITED" | "BUDGET_EXCEEDED" | "HOOK_VETOED" | "INPUT_INVALID"
  | "OUTPUT_INVALID" | "CAPABILITY_UNAVAILABLE" | "NOT_IMPLEMENTED"
  | "PROVIDER_ERROR" | "CLOSED";

export class SdkError<C extends string = CoreErrorCode> extends Error {
  readonly code: C;
  readonly retryable: boolean;
  constructor(code: C, message: string, options?: { cause?: unknown; retryable?: boolean });
}
```

`cause` is passed to `Error` so it is kept. `retryable` defaults to `false`. The code list is a **[DEFAULT]**; a provider package extends it with its own union.

```ts
// config.ts (M2)
export interface ConfigField<T> {
  env?: string;                       // variable name to read
  default?: T;
  required?: boolean;
  secret?: boolean;                   // redacted in every log and error message
  parse(raw: string): T;
  validate?(value: T): string | undefined;   // a message means invalid
}
export function loadConfig<S extends Record<string, ConfigField<unknown>>>(
  schema: S,
  explicit: Partial<ConfigOf<S>>,
  env?: Readonly<Record<string, string | undefined>>,   // defaults to process.env, read only
): ConfigOf<S>;
export function redact(config: object, schema: Record<string, ConfigField<unknown>>): object;
```

Precedence is explicit options, then env, then defaults. `loadConfig` throws `SdkError("CONFIG_INVALID")` listing every invalid field by name, and `SdkError("CREDENTIALS_MISSING")` for a missing required secret. It never prints or embeds a secret value. It never writes to `process.env` and never reads a `.env` file.

```ts
// transport.ts (M4)
export interface TransportRequest {
  method: string; url: string;
  headers?: Record<string, string>; body?: unknown;
  idempotent: boolean; signal?: AbortSignal;
}
export interface TransportResponse { status: number; headers: Record<string, string>; body: unknown; }
export interface Transport { send(request: TransportRequest): Promise<TransportResponse>; }
export interface Interceptor {
  onRequest?(request: TransportRequest): TransportRequest | Promise<TransportRequest>;
  onResponse?(response: TransportResponse): TransportResponse | Promise<TransportResponse>;
}
export interface TransportOptions {
  fetch?: typeof fetch;                                    // pluggable; proxy and custom CA arrive through it
  timeoutMs?: number;
  rateLimit?: { requests: number; perMs: number };
  retry?: { maxAttempts: number; baseDelayMs: number; maxDelayMs: number };
  cache?: { get(key: string): unknown; set(key: string, value: unknown): void };
  interceptors?: readonly Interceptor[];
}
export function createTransport(options?: TransportOptions): Transport;
```

Retry is bounded by `maxAttempts` and applies only when `request.idempotent` is `true` (anti-pattern 5). The transport never disables TLS verification and offers no option to do so (P5). Proxy and CA support are provided by accepting a consumer-supplied `fetch`; the scaffold leaves a `TODO(step-7)` for a built-in helper.

```ts
// events.ts (M8)
export type SdkEventName =
  | "sdk.initialized" | "execution.started" | "execution.completed"
  | "execution.failed" | "sdk.closed";
export interface SdkEvent { name: SdkEventName; at: string; capability?: string; data?: Record<string, unknown>; }
export interface Logger { debug(m: string, d?: object): void; info(m: string, d?: object): void; warn(m: string, d?: object): void; error(m: string, d?: object): void; }
export type EventListener = (event: SdkEvent) => void;
```

The logger is supplied by the consumer. The default is a no-op. A listener that throws is caught and ignored: events only observe.

```ts
// budget.ts (M7)
export interface Usage { [unit: string]: number; }              // tokens, requests, ms
export interface BudgetPolicy { ceilings: Usage; onExceed: "block" | "warn"; }
export interface Budget { preflight(estimate: Usage): void; record(actual: Usage): void; readonly used: Usage; }
export function createBudget(policy?: BudgetPolicy): Budget;
```

`preflight` throws `SdkError("BUDGET_EXCEEDED")` when the policy is `block`. Recorded usage is what the provider reported, not the estimate.

```ts
// pipeline.ts (M6, P3, P4)
export type Tier = "HARNESS" | "PASSTHROUGH" | "SDK-NATIVE";
export interface Capability<I, O> {
  readonly id: string; readonly tier: Tier; readonly idempotent: boolean;
  validateInput(input: unknown): I;
  estimate?(input: I): Usage;
  execute(input: I, context: ExecutionContext): Promise<unknown>;
  validateOutput(raw: unknown): O;
  repair?(raw: unknown): unknown;          // at most one bounded repair attempt
  usage?(raw: unknown): Usage;
}
export interface Hooks {
  before?(call: { capability: string; input: unknown }): void | { veto: string } | Promise<void | { veto: string }>;
  after?(call: { capability: string; output: unknown }): void | Promise<void>;
}
export interface ExecutionContext { transport: Transport; signal: AbortSignal; logger: Logger; }
export function createPipeline(parts: { transport: Transport; budget: Budget; hooks?: Hooks; emit: EventListener; logger: Logger; }): {
  run<I, O>(capability: Capability<I, O>, input: unknown): Promise<O>;
};
```

`run` executes these stages in this fixed order **[DEFAULT order]**:

1. Emit `execution.started`.
2. `validateInput`.
3. `budget.preflight(estimate)`.
4. `hooks.before`. A veto throws `SdkError("HOOK_VETOED")`.
5. `capability.execute`.
6. `validateOutput`. On failure, `repair` once, then validate again. A second failure throws `SdkError("OUTPUT_INVALID")`.
7. `budget.record(usage)`.
8. `hooks.after`.
9. Emit `execution.completed`. Any thrown error emits `execution.failed` instead and is rethrown as an `SdkError` with the original as `cause`.

Every capability call in every SDK package goes through `run`. Nothing calls `execute` directly.

```ts
// lifecycle.ts (N1, P9)
export type Ownership = "managed" | "attached";
export interface Closeable { close(): Promise<void>; }
```

A `managed` resource was started by the SDK and is stopped by `close()`. An `attached` resource was started by someone else; `close()` detaches and leaves it running.

```ts
// testing/index.ts (M10)
export function createMockTransport(routes?: readonly MockRoute[]): Transport & { readonly calls: readonly TransportRequest[] };
export interface MockRoute { method: string; url: string | RegExp; respond: TransportResponse | ((r: TransportRequest) => TransportResponse); }
export function runSharedSpec(subject: SharedSpecSubject): void;   // N8
export interface SharedSpecSubject {
  name: string;
  createClient(transport: Transport): Promise<Closeable & { on(listener: EventListener): void }>;
  capabilities: readonly { id: string; tier: Tier; idempotent: boolean }[];
}
```

`runSharedSpec` registers `node:test` cases that every provider must pass on the mock transport. At minimum: `sdk.initialized` and `sdk.closed` are emitted once each; a call after `close()` fails with `CLOSED`; a non-idempotent call is not retried; a hook veto stops the call before the transport is touched; no configured secret appears in any emitted event.

### 6.2 What the scaffold implements in core

Write working code for `errors`, `config`, `events`, `budget`, `pipeline`, `lifecycle`, the mock transport and the shared spec. `createTransport` MUST work for the plain path (fetch, timeout, bounded idempotent retry, interceptors). Rate limit and cache MAY be `TODO(step-7)` stubs that are honest: an option that is not implemented throws `SdkError("NOT_IMPLEMENTED")` when set, it is not ignored.

Each module has unit tests in `core/test/unit/`.

---

## 7. Generator, template and scripts

All scripts are plain ESM `.mjs`, use only Node built-ins, resolve paths from `import.meta.url`, read packages from `scripts/lib/registry.mjs`, and exit non-zero on failure with one line per problem.

| Script | Behaviour |
|---|---|
| `scripts/lib/registry.mjs` | Loads `registry.json`. The only reader of that file. |
| `scripts/scaffold.mjs` | N5. `node scripts/scaffold.mjs --inputs <file>`, reached through `make scaffold` and `make new`. Validates names (4.2), refuses to overwrite an existing directory, copies `templates/sdk-package/` to `pkg_dir` replacing `{{placeholders}}`, adds the registry entry, reads the core version from `core/package.json` for the dependency range. It is the only way a package is created. |
| `scripts/check-scope.mjs` | Every package name starts with `registry.scope` and its unscoped part matches a T1 pattern. |
| `scripts/check-registry.mjs` | Registry and tree agree in both directions. Every `engines.node` equals the `.nvmrc` floor. Every package version is valid semver and has a matching `CHANGELOG.md` heading. |
| `scripts/check-phantom-deps.mjs` | Every bare import specifier in a package's `src/`, `test/` and `examples/` is a Node built-in, the package itself, or declared in that package's own `package.json`. |
| `scripts/check-docs.mjs` | Design docs lint (step 3): every required doc exists; every capability in the manifest appears in `docs/capabilities.md` and `docs/design/capabilities.md` with a tier and a principle ID that exists; every principle, primitive and pattern ID cited exists in section 3; no `{{` placeholder is left in any generated file. |
| `scripts/surface.mjs` | M9. `--write` regenerates each package's `surface.json`; `--check` fails when the file on disk differs from what would be generated. |
| `scripts/check-credentials.mjs` | T8. For each credential in the registry, reports set or not set, never the value. When any is missing it prints the keychain and export commands from `docs/keychain-env.md` and exits 0. |
| `scripts/examples.mjs` | N7. `--list` prints every example of every package with its capability, without importing provider code and without network. Without `--list` it runs examples one at a time with a pause between them, and when a credential is missing it prints the setup commands and exits 0. |
| `scripts/secret-scan.mjs` | Scans tracked files and each package's publish copy set for common token shapes and for the current values of the registry's credential variables. Prints file and line, never the match. |
| `scripts/publish-gate.mjs` | N10. Prints the copy set (`npm pack --dry-run --json`), runs the secret scan, runs `make ci`, and exits non-zero unless all pass. Each package's `prepublishOnly` calls it, so `npm publish` cannot skip it. It does not publish. |

`templates/sdk-package/` holds every file of section 8 with `{{placeholders}}`. The template is the only definition of a package's shape. After mode A, the generated package and the template differ only by substituted values and by the content you fill in section 9.

---

## 8. The SDK package (written by the generator)

### 8.1 Tree

```
<pkg_dir>/
├─ package.json  tsconfig.json  tsconfig.test.json
├─ README.md  SETUP.md  LEARNINGS.md  CHANGELOG.md
├─ surface.json                       generated by scripts/surface.mjs
├─ docs/
│  ├─ provider/README.md              where the vendored API spec goes, and its source
│  ├─ provider/curl-reference.md      one curl call per capability
│  ├─ capabilities.md                 the capability table (step 1)
│  ├─ design/tenets.md  principles.md  primitives.md  capabilities.md  non-goals.md
│  ├─ contracts/public-api.md  errors.md  events.md
│  ├─ keychain-env.md
│  ├─ limitations.md
│  └─ dependency-map.md
├─ src/
│  ├─ index.ts                        explicit named re-exports only
│  ├─ client.ts                       M1
│  ├─ config.ts                       M2 schema for this provider
│  ├─ errors.ts                       M3 code union for this provider
│  ├─ capabilities/
│  │  ├─ manifest.ts                  the capability list (P10)
│  │  └─ <capability-id>.ts           one module per capability (M5)
│  └─ testing/index.ts                M10
├─ test/
│  ├─ unit/<capability-id>.test.ts  client.test.ts  config.test.ts
│  ├─ contract/surface.test.ts  shared-spec.test.ts
│  └─ live/live.test.ts
├─ test-data/manifest.json            N9
└─ examples/
   ├─ config.mjs
   ├─ 00-attach.mjs
   ├─ NN-<capability-id>.mjs          one per capability
   └─ 90-error-paths.mjs
```

When `languages_planned` has more than one entry, this tree sits in `sdks/<sdk_name>/packages/ts/` and each other language gets `sdks/<sdk_name>/packages/<lang>/README.md` saying it is planned. Nothing else is generated for other languages.

### 8.2 Package configuration (T3)

```json
{
  "name": "{{package_name}}",
  "version": "0.1.0",
  "description": "{{description}}",
  "license": "{{license}}",
  "type": "module",
  "engines": { "node": ">={{node_floor}}" },
  "exports": {
    ".": { "types": "./dist/index.d.ts", "import": "./dist/index.js" },
    "./testing": { "types": "./dist/testing/index.d.ts", "import": "./dist/testing/index.js" },
    "./package.json": "./package.json"
  },
  "files": ["dist", "surface.json", "README.md", "SETUP.md", "CHANGELOG.md"],
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "typecheck": "tsc -p tsconfig.test.json --noEmit",
    "test": "tsc -p tsconfig.test.json && node --test \".build/test/unit/**/*.test.js\" \".build/test/contract/**/*.test.js\"",
    "test:integration": "tsc -p tsconfig.test.json && node --test \".build/test/live/**/*.test.js\"",
    "prepublishOnly": "node {{root_rel}}/scripts/publish-gate.mjs"
  },
  "dependencies": { "{{core_name}}": "^{{core_version}}" }
}
```

`{{root_rel}}` is the relative path from `pkg_dir` to the workspace root (`../..` or `../../../..`). No CommonJS entry, no `main` field. Runtime dependencies are the core package and nothing else unless the provider's own client is wrapped, in which case it is declared here.

**`tsconfig.json`** (build):

```json
{
  "extends": "{{root_rel}}/tsconfig.base.json",
  "compilerOptions": { "rootDir": "src", "outDir": "dist" },
  "include": ["src"]
}
```

**`tsconfig.test.json`** (typecheck and tests, compiled to `.build/`):

```json
{
  "extends": "{{root_rel}}/tsconfig.base.json",
  "compilerOptions": { "rootDir": ".", "outDir": ".build", "declaration": false, "declarationMap": false },
  "include": ["src", "test"]
}
```

Tests use `node:test` and `node:assert/strict` and import source as `../../src/index.js`. Relative imports always carry the `.js` extension.

### 8.3 Public contract (step 5)

**`src/index.ts`** contains only explicit named re-exports: `export { A } from "./a.js";` and `export type { B } from "./b.js";`. No `export *`, no default export, no declarations. This is what lets `surface.mjs` read the surface without a compiler API.

**`src/errors.ts`** declares the provider's code union as the core codes plus provider codes, and a `{{ClientClass}}`-specific error class extending `SdkError`.

**`src/capabilities/manifest.ts`** is the single capability list:

```ts
export const capabilities = [
  {
    id: "post-comment",
    tier: "HARNESS",
    principle: "P2",
    idempotent: false,
    status: { supported: true, implemented: false, environment: true, policy: true },
    method: "postComment",
    example: "examples/01-post-comment.mjs",
  },
] as const satisfies readonly CapabilityEntry[];
```

**`src/capabilities/<capability-id>.ts`** exports one `Capability<I, O>` with typed `I` and `O` interfaces. In the scaffold, `validateInput` and `validateOutput` are written against the provider spec when you have it. `execute` throws `SdkError("NOT_IMPLEMENTED")` and carries `// TODO(step-7)`. The manifest says `implemented: false` for as long as that is true.

**`src/client.ts`** (M1, N1, N2, P9):

```ts
export class {{ClientClass}} implements Closeable {
  static launch(options?: {{ClientClass}}Options): Promise<{{ClientClass}}>;   // owns what it opens: "managed"
  static connect(target: ConnectTarget, options?: {{ClientClass}}Options): Promise<{{ClientClass}}>;   // "attached"
  readonly ownership: Ownership;
  on(listener: EventListener): void;
  close(): Promise<void>;
  get raw(): UpstreamClient;                 // escape hatch to the upstream client or transport
  // one method per capability, named by manifest `method`; each delegates to pipeline.run
}
```

- The constructor is private. `launch` and `connect` are the only ways in. Both load and validate config before any call and emit `sdk.initialized`.
- When `runtime` is `stateless`, `launch` creates the transport and owns it; `connect` takes a consumer-supplied transport or upstream client and does not own it.
- When `runtime` is `process`, `launch` starts the runtime and `close()` stops it; `connect` attaches to a running one and `close()` only detaches.
- `close()` is idempotent, emits `sdk.closed` once, and any later call fails with `CLOSED`.
- Single-action methods come first. One-call workflow helpers (N2) are added only when an input capability calls for one, and they are built from the single-action methods.
- An option the provider accepts and the SDK does not model is forwarded through a typed `passthrough` field, not dropped (P2).

**`src/testing/index.ts`** re-exports the mock transport from core and exports fixtures for this provider.

**`surface.json`** is generated, never hand-edited:

```json
{
  "package": "{{package_name}}",
  "exports": {
    ".": [{ "name": "FigmaClient", "kind": "value" }, { "name": "FigmaClientOptions", "kind": "type" }],
    "./testing": [{ "name": "createMockTransport", "kind": "value" }]
  },
  "capabilities": [
    { "id": "post-comment", "tier": "HARNESS", "idempotent": false, "method": "postComment",
      "example": "examples/01-post-comment.mjs",
      "status": { "supported": true, "implemented": false, "environment": true, "policy": true } }
  ]
}
```

`exports` comes from parsing the named re-exports of `src/index.ts` and `src/testing/index.ts`, sorted by name. `capabilities` comes from the manifest. The file holds no version, so the version keeps one home.

### 8.4 Configuration and secrets (step 6)

- `src/config.ts` defines the schema passed to `loadConfig`. Each credential from the inputs is a field with `secret: true` and its `env` name.
- Tokens are read only from the environment. `docs/keychain-env.md` shows how to fill the environment from the OS keychain, one block per credential, for example on macOS:

  ```sh
  security add-generic-password -s "<keychain_service>" -a "<keychain_account>" -w
  export FIGMA_API_TOKEN="$(security find-generic-password -s "<keychain_service>" -a "<keychain_account>" -w)"
  ```

  Add the equivalent for Linux (`secret-tool`) and Windows. The doc never contains a value.
- `SETUP.md` walks through: Node version, storing the token, then `make setup`, which installs, builds, checks credentials and lists the examples. It ends with `make test`.
- With no token: `make check:credentials`, `make examples` and `make test:integration` each print the commands needed and exit 0 (T8).
- Secret values never reach a log line, an event payload, an error message or a test snapshot. `test/unit/config.test.ts` asserts this by loading a config with a marker value and searching every emitted event and thrown message for it.

### 8.5 Examples (step 8)

- `examples/config.mjs` reads everything from environment variables with the `{{ENV_PREFIX}}_` prefix and exports one frozen object. It reads `process.env` and never writes it.
- Each example file exports `meta = { capability, spends }` and a default async function. The runner reads `meta` for `--list`.
- There is one example per capability, one for attach mode (`00-attach.mjs`) and one for error paths (`90-error-paths.mjs`).
- `make examples-list` costs nothing and needs no network or token. `make examples` may spend quota and is never run by CI or by you.

---

## 9. Tests, docs and versioning

### 9.1 Unit tests

One test file per capability, on the mock transport, covering valid input, invalid input and invalid output. In the scaffold, the behaviour that is not yet implemented is asserted honestly: the test expects `NOT_IMPLEMENTED` and carries `// TODO(step-7)`. `client.test.ts` covers launch, connect, close, and that `close()` on an attached client leaves the external resource untouched.

### 9.2 Contract and shared-spec tests

- `test/contract/surface.test.ts` runs the same comparison as `surface.mjs --check` for this package and asserts that every `value` export exists at runtime in the built output.
- `test/contract/shared-spec.test.ts` calls `runSharedSpec` from the core testing export with this package's client factory.

Both run offline.

### 9.3 Live tests

- Opt-in: they run only when `SDK_LIVE=1` and every credential of the package is set.
- Inputs come only from `test-data/manifest.json`, resolved relative to the test file with `import.meta.url` (N9).
- Not opted in: each case is registered with `skip` and a reason, so the run reports skipped, not passed, and exits 0.
- Opted in: the suite fails when the manifest yields zero inputs, and it prints how many inputs ran (anti-pattern 8).

```json
{ "inputs": [{ "id": "smoke-1", "capability": "post-comment", "file": "inputs/smoke-1.json" }] }
```

### 9.4 Docs set (T7)

| File | Content in the scaffold |
|---|---|
| `README.md` | Sections: what it is, install, quick start, capability table with tiers, configuration, errors, events, testing, limitations, links. Mark it `<!-- TODO: align with V1 README blueprint -->` (section 12). |
| `SETUP.md` | Section 8.4. |
| `docs/keychain-env.md` | Section 8.4. |
| `docs/capabilities.md` | One row per capability: id, summary, tier, supported, implemented, environment, policy, permissions, limits, binaries. Then an "Open questions" list. Never empty: write "None recorded" if there are none. |
| `docs/provider/` | Where the spec came from, its retrieval date, and the vendored file if you were given one. One curl call per capability with the token as `$ENV_NAME`. |
| `docs/design/*.md` | Tenets, principles, primitives, capabilities, non-goals. Each entry links one level up and one level down: a tenet names the principles it leads to, a principle names its tenet and its primitives, a primitive names its principles and its capabilities, a capability names its primitive, tier and principle. |
| `docs/design/capabilities.md` | Also states the N3 promotion rule: a PASSTHROUGH or SDK-NATIVE capability is promoted to HARNESS when a second provider implements it with the same contract and it passes the shared spec. **[DEFAULT wording]** |
| `docs/contracts/*.md` | Public API, error codes with `retryable`, event names with payload fields. These restate what the code enforces. |
| `docs/limitations.md` | Every capability whose status has a `false`, every provider option not modelled, every `TODO(step-N)` left in the code. |
| `docs/dependency-map.md` | Runtime and dev dependencies of this package and why each is there. |
| `LEARNINGS.md` | Dated entries. Start with one entry recording the generation and its open questions. |
| `CHANGELOG.md` | `## 0.1.0` with "Scaffold generated." |

### 9.5 Versioning (T9)

Semver per package, starting at `0.1.0`. A `vNNN` folder is created only for a rewrite, never for a normal release.

---

## 10. Exit checks

Run these from the workspace root, in order. `make verify` runs checks 1 to 8 in this order and stops at the first failure; run it after `make fix`, then run checks 9 to 12 yourself. All MUST pass before you report success. If you cannot run a command, report it as `NOT RUN`, never as passed.

| # | Command | Passes when | Source |
|---|---|---|---|
| 1 | `make install` | Exit 0. `package-lock.json` exists. | T5 |
| 2 | `make lint` | Exit 0. | T4, step 4 |
| 3 | `make typecheck` | Exit 0. | T3, step 4 |
| 4 | `make test` | Exit 0, at least one test ran in each package, none failed. | step 4, DoD 5 |
| 5 | `make checks` | Exit 0: scope, registry, phantom deps, docs, surface, secret scan. | steps 2, 3, 5, DoD 6 |
| 6 | `make check:credentials` with the credential variables unset | Prints the setup commands. Exit 0. | T8, step 6 |
| 7 | `make examples-list` with no network and no token | Lists at least one example per capability. Exit 0. | step 8 |
| 8 | `make test:integration` with `SDK_LIVE` unset | Reports skipped tests. Exit 0. | DoD 5 |
| 9 | Grep A below | No match. | step 5 |
| 10 | Grep B below | No match. | anti-pattern 7 |
| 11 | Grep C below | No match. | anti-pattern 6 |
| 12 | `node scripts/scaffold.mjs --inputs <same file>` a second time | Refuses, because the directory exists. Exit non-zero. Nothing changed. | N5 |

```sh
# Grep A: no `any` in source types
grep -rnE ':[[:space:]]*any([^A-Za-z_]|$)|[[:space:]]as[[:space:]]+any([^A-Za-z_]|$)|<any>' \
  --include='*.ts' --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=.build core sdks

# Grep B: no .env loading, no writes to process.env
grep -rnE 'dotenv|process\.env(\.[A-Za-z_]+|\[[^]]+\])[[:space:]]*=[^=]' \
  --include='*.ts' --include='*.mjs' --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=.build \
  scripts core sdks templates

# Grep C: no absolute host paths
grep -rnE '/Users/|/home/|[A-Z]:\\\\' \
  --include='*.ts' --include='*.mjs' --include='*.json' \
  --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=.build scripts core sdks templates
```

`grep` exits 1 when it finds nothing. That is the passing result here.

Then review by reading, since no command covers these:

- [ ] No file in `<pkg_dir>` was copied from a sibling package (anti-pattern 1).
- [ ] No list from section 5.3 appears in a second place (anti-pattern 2).
- [ ] `src/` holds no business logic and imports nothing from a consumer (P1, anti-pattern 3).
- [ ] Every capability and option in the inputs is implemented, forwarded, or listed in `docs/limitations.md` (anti-pattern 4).
- [ ] Every capability with `idempotent: false` reaches the transport with `idempotent: false` (anti-pattern 5).
- [ ] Every capability has a tier, a principle and an example file (DoD 3).
- [ ] README, SETUP and limitations describe the scaffold as it is, stubs included (DoD 7).

What the scaffold leaves open, and you MUST say so in the report: step 7 capability bodies, step 9 in hosted CI (a local pass is not the gate), and step 10 publishing.

---

## 11. Final report

End with this report and nothing after it.

```
SDK scaffold report
Package:        <package_name> at <pkg_dir>
Mode:           A (new workspace) | B (existing workspace)
Generator:      executed | emitted but not executed
Versions:       node floor <n>, biome <x.y.z>, typescript <x.y.z>

Exit checks
 1 make install             PASS | FAIL | NOT RUN   <one line of evidence>
 ...
12 scaffold refuses rerun   PASS | FAIL | NOT RUN

Capabilities
 <id>   <tier>   implemented: false   example: <path>

Left open
 - step 7: <capability bodies still stubbed>
 - step 9: hosted CI not yet run
 - step 10: not published
 - <every TODO(step-N) you left, with file path>

Deviations and assumptions
 - <each [DEFAULT] you changed, each input you were not given, each conflict found>

Open questions
 - <from docs/capabilities.md>
```

A `FAIL` or `NOT RUN` line means the scaffold is not done. Say so in the first line of your reply.

---

## 12. What the source does not define

The source is a one-page overview. It names things it does not specify. This spec fills those gaps with the defaults below so that the scaffold is buildable. Each is a choice of this spec, not a rule of the source, and the user may override any of them.

| Gap in the source | What this spec does |
|---|---|
| The "V1" documents, including the V1 README blueprint and "V1 section 32" | Not available. Section 3.6 uses the tightened Definition of Done printed in the source. The README uses the section list in 9.4 and is marked for alignment. If the user supplies V1, V1 governs the details. |
| Enhancement cards SDK S1 to S12 and Figma F1 to F12 | Named per step in the source, content not given. Do not invent their content. Record in `LEARNINGS.md` that they were not applied. |
| How the repo relates to the workspace (T1 names a repo per SDK, T5 and N4 need a shared workspace, T2 names `packages/ts`) | One workspace with `core/` and `sdks/<sdk_name>/`. T2 is applied inside each SDK directory. |
| The generator's implementation | `scripts/scaffold.mjs` plus `templates/sdk-package/`. |
| Core package name | `<scope>/core-sdk`, which fits the `<tool>-sdk` pattern of T1. |
| Surface file format (the source allows `surface.json` or `capabilities.yaml`) | `surface.json`, shape in 8.3. |
| Test runner | `node:test` on compiled output. No test dependency (P8). |
| Error code list, pipeline stage order, promotion rule wording | Sections 6.1 and 9.4. |
| "Contract and conformance" checks | The surface test and the shared spec suite. |
| "Mutation runs" in step 9 | Not scaffolded. Listed in `docs/limitations.md` as open. |
| "Mirror" in N10 | Not performed. The gate ends before any publish. `mirror_target` records the intent. |
| Hosted CI system | GitHub Actions. |
| Keychain tooling | The OS keychain CLI: `security` on macOS, `secret-tool` on Linux. |
| Node floor and tool versions | Inputs. Resolved on the day of generation, never guessed. |

Configuration verified when this spec was written (2026-12-14): the `tsconfig`, `package.json` scripts, `biome.json` and the Makefile in sections 5 and 8 were run on Node 26.13, npm 11.20, GNU Make 3.81, TypeScript 7.0.2 and Biome 2.6.11. The Makefile orchestrators were run against stub scripts, which proves their order, guards and stop-on-failure, not the scripts they call. Newer tool versions may need small changes; the exit checks in section 10 are the authority.
