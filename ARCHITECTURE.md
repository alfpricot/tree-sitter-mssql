# tree-sitter-mssql architecture

`tree-sitter-mssql` is a tree-sitter grammar for Microsoft SQL Server T-SQL. The grammar is written in JavaScript, compiled by the tree-sitter CLI into a C parser that is committed to the repository, and wrapped by Rust, Node.js, Python, and Go bindings so editors, linters, and formatters can parse T-SQL into a concrete syntax tree.

The main design choice is one grammar for every SQL Server version: it accepts the union of all versions' syntax and gives version-specific constructs their own node kinds, instead of switching behavior at run time. The grammar began as a fork of a general-SQL grammar; the rest of this document describes the parts that exist now. See [docs/scope.md](docs/scope.md) for the scope rules.

Its scope is the syntax of T-SQL and nothing else. It owns the grammar, the generated parser, and the bindings that hand a consumer a concrete syntax tree. Other SQL dialects are out of scope, and connecting to SQL Server, validating or formatting statements, and semantic checks belong to the tools built on top of it. Because it checks syntax only, it accepts some statements SQL Server rejects and rejects some it accepts, and [docs/accepted-gaps.md](docs/accepted-gaps.md) records those differences.

## Major components

### [grammar.js](grammar.js) and [grammar/](grammar)

`grammar.js` is the grammar's entry point. The rules live in modules under `grammar/`: `expressions.js`, `types.js`, `keywords.js`, `column-lists.js`, `transactions.js`, `helpers.js`, and one file per statement family under [grammar/statements/](grammar/statements) (`select.js`, `insert.js`, `create.js`, `alter.js`, `security.js`, and so on).

### [src/](src)

The generated parser: `parser.c`, `grammar.json`, and `node-types.json` come from `tree-sitter generate` and are committed, so consumers build the parser without the CLI. `scanner.c` is hand-written. It lexes nested block comments, and it checks what follows a sqlcmd command name (whitespace, or an argument on the same line), neither of which a regular expression can express.

### [queries/](queries)

Tree-sitter query files for editors: `highlights.scm`, `indents.scm`, `injections.scm`, `locals.scm`, and `tags.scm`. The Rust, Node.js, and Python bindings export them (the Go package exposes only the language); the Python module has one attribute per file (`HIGHLIGHTS_QUERY`, `INDENTS_QUERY`, `INJECTIONS_QUERY`, `LOCALS_QUERY`, `TAGS_QUERY`).

### [bindings/](bindings)

`bindings/rust` is the crate (`lib.rs`, with `build.rs` compiling the C sources). `bindings/node` is the Node.js addon (`binding.cc`, `index.js`, type definitions, and its tests), built through `binding.gyp`. `bindings/python/tree_sitter_mssql` is the Python extension module (`binding.c`, `__init__.py`, type stubs, and a `py.typed` marker), with its tests under `bindings/python/tests`, built from `pyproject.toml` and `setup.py` as abi3 wheels for Python 3.11 and newer. `bindings/go` is the Go package (`binding.go` and its test), which compiles the C sources through cgo and is served as the module in `go.mod`.

### [test/](test)

`corpus/` holds per-construct expected trees, `fixtures/` holds larger T-SQL files that must parse without errors, and `highlight/` holds highlight-query tests. `node-kinds.txt` is the generated list of node kinds that serves as the public API surface, and `check-registries.mjs` and `generate-node-kinds.mjs` maintain and check it.

### [tools/](tools)

Release-support scripts: `release-policy.mjs` validates a tag against the manifests, and `package-check.mjs` verifies that the publishable crate and npm package contents are complete. CI no longer calls them, though Verify still runs `release-policy.test.mjs`: Verify and Release call the same checks from the shared [tree-sitter-tools](https://github.com/alfpricot/tree-sitter-tools) composite actions. They stay only for local checks and because a release re-run of a tag cut before that move runs the tag's own `release.yml`, which reads them from `main`; delete them once no such tag can need a re-run.

### [fuzz/](fuzz)

A `cargo-fuzz` target that parses arbitrary bytes through the grammar under AddressSanitizer. It is run locally, not in CI; `Verify` runs the shorter `tree-sitter fuzz` instead when the scanner changes. See [docs/development.md](docs/development.md).

### [docs/](docs)

Hand-written documents on scope, consuming the grammar, development, and the ledger of accepted gaps. `versions.json` at the root maps node kinds to minimum SQL Server versions and deprecation status.

## External systems and data flow

The repository talks to no database or service at run time. A consumer passes T-SQL text to the parser through one of the bindings and receives a syntax tree.

```text
T-SQL text -> binding (Rust crate, Node addon, Python module, or Go package) -> src/parser.c + src/scanner.c -> syntax tree
```

At publish time the project pushes to up to four registries: crates.io (the crate), npm (the package), GitHub Packages (a copy scoped to the repository owner), and PyPI (the Python package, once PyPI publishing is enabled). Go needs no registry: it reads the module from the repository tags. Each GitHub Release also carries a WebAssembly build, `test/node-kinds.txt`, and `versions.json`.

## Build, test, release, and deploy

The `Verify` workflow ([.github/workflows/verify.yml](.github/workflows/verify.yml)) runs on pull requests, pushes to `dev` and `main`, and manual dispatch. The version check, the job plan, the package-contents check, and the final roll-up come from the shared composite actions in [alfpricot/tree-sitter-tools](https://github.com/alfpricot/tree-sitter-tools), called at its moving `v1` tag.

Its first job, `changes`, runs on every event and never skips. It:

- scans the working tree and Git history for secrets with Gitleaks (with `--redact`, so a finding never prints the secret into the log);
- lints the workflow files with actionlint and checks every YAML file parses;
- runs the `tools/` script tests;
- checks that `Cargo.toml`, `package.json`, `tree-sitter.json`, and `pyproject.toml` carry one version;
- decides which build jobs the change needs.

A `PR title` job checks the pull request title against Conventional Commits. The build jobs:

- regenerate the parser and fail on drift in the generated files or the node-kind snapshot;
- compile the scanner with warnings as errors;
- fail if a `create`/`alter`/`drop` rule is unregistered or `versions.json` cites a missing node kind or corpus case;
- lint, type-check, and format-check the JavaScript;
- run the corpus, highlight, and fixture checks, and report fixture parse performance in the job summary;
- fuzz the parser when the scanner or `verify.yml` changes;
- run `cargo fmt`, `clippy`, and `cargo test`, then `go test ./bindings/go`, and check the crate and npm package contents;
- build the crate at its declared `rust-version` (1.85) when a path it builds from changes;
- build and test the Node binding on Linux, and on Windows too when the addon build or the C sources it compiles (including the regenerated `src/parser.c`) change, and on every push to `main` and every manual run.

A `python-binding` job builds the sdist, installs it with `tree-sitter~=0.25` and pytest, and runs `pytest bindings/python/tests`. It runs whenever a path the Python package builds from changes: `bindings/python/`, `pyproject.toml`, `setup.py`, `src/`, `queries/`, `verify.yml`, or the fixture named in `tree-sitter-tools.json`. It uses Python 3.15, and 3.11 too when the wheel job is not running. A `python-wheels` job builds and tests the abi3 wheels with cibuildwheel on 64-bit Linux and Windows. It runs when `pyproject.toml`, `setup.py`, a C file under `bindings/python/`, `verify.yml`, or `release.yml` changes, and on every pull request into `main`.

A pull request that changes only root or `docs/` markdown, `NOTICE`, `CODEOWNERS`, or the Dependabot config skips the build jobs. So does a title or body edit when the last completed run for the same head passed. A draft pull request skips them too, and the final check fails until it is marked ready. That final job rolls everything up into one `Verify` status, which accepts only the skips the `changes` job planned.

Dependabot proposes npm, Cargo, Go module, pip, and GitHub Actions updates weekly against `dev`.

The `Gala release` workflow ([.github/workflows/gala-release.yml](.github/workflows/gala-release.yml)) runs [gala](https://github.com/alfpricot/gala) on pushes to `main` and on manual runs from `main`. From the Conventional Commits since the last `v*` tag it:

1. bumps the version in `Cargo.toml`, `package.json`, `tree-sitter.json`, and `pyproject.toml`;
2. refreshes `package-lock.json` and regenerates the parser, whose metadata embeds the `tree-sitter.json` version;
3. writes `CHANGELOG.md`, commits, tags, and pushes;
4. fast-forwards `dev` to the release commit.

[.gala.toml](.gala.toml) holds the configuration. Its `[[goModule]]` entry makes gala refuse a major-version release unless the module path in `go.mod` has the matching `/v<major>` suffix. The workflow runs in the `release` environment. Checkout keeps no credential, and only the step that runs gala receives the `RELEASE_DEPLOY_KEY` deploy key, which it uses for the pushes.

It then dispatches the `Release` workflow ([.github/workflows/release.yml](.github/workflows/release.yml)) for the new tag. `Release`:

- re-verifies the tagged commit;
- builds Node prebuilds for 64-bit Linux and Windows with the locked `prebuildify`, and the WASM grammar;
- builds the Python wheels (64-bit Linux and Windows, abi3 for CPython 3.11 and newer) and an sdist in a `python-dist` job, for any tag that has `pyproject.toml`;
- publishes the crate to crates.io and the npm package to npm and GitHub Packages;
- creates the GitHub Release with the WASM build, `test/node-kinds.txt`, and `versions.json` attached.

A `publish-pypi` job uploads the wheels and sdist to PyPI only when the repository variable `PUBLISH_PYPI` is `true`. The crate, npm, and GitHub Packages publishes wait for the Python build, and while `PUBLISH_PYPI` is `true` they do not run unless it succeeded or the tag has no Python build, so no registry gets a version the others lack. The GitHub Release does not wait for PyPI.

No registry publish runs unless both prebuilds succeeded, so a prebuild failure never leaves a version on crates.io alone. The shared `prebuild-check` action also fails an npm publish if the tarball lacks either prebuild, because a published version cannot be replaced. The release checks (tag resolution, package contents, npm versions, prebuilds) come from tree-sitter-tools too.

crates.io, npm, and PyPI are published through trusted publishing (OIDC) from jobs in the `publish` environment, so the repository stores no registry token. Each registry names `release.yml` and the `publish` environment as the package's trusted publisher, so renaming either means updating every registry. GitHub Packages uses the job's `GITHUB_TOKEN`. [CONTRIBUTING.md](CONTRIBUTING.md) lists the repository setup this needs.

The `Cleanup stale caches` workflow ([.github/workflows/cache-cleanup.yml](.github/workflows/cache-cleanup.yml)) runs daily and deletes Actions caches belonging to closed pull requests and deleted branches. Nothing is deployed: the repository publishes libraries only.

## Where things live

| Path | Holds |
| --- | --- |
| `grammar.js`, `grammar/` | Grammar source |
| `src/` | Generated parser and hand-written scanner |
| `queries/` | Tree-sitter query files |
| `bindings/rust`, `bindings/node`, `bindings/python`, `bindings/go` | Rust crate, Node.js addon, Python module, and Go package |
| `pyproject.toml`, `setup.py` | Python package build |
| `go.mod` | Go module |
| `test/` | Corpus, fixtures, highlight tests, node-kind snapshot |
| `tools/` | Release-policy and package-check scripts, kept only for local checks and for release re-runs of tags cut before the move to the shared actions |
| `fuzz/` | Fuzz target |
| `docs/` | Project documentation |
| `.github/` | `Verify`, `Gala release`, `Release`, and cache cleanup workflows, Dependabot and code owners |
