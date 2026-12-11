# Contributing to tree-sitter-mssql

A tree-sitter grammar for Microsoft SQL Server T-SQL, with Rust, Node.js, Python, and Go bindings.

## Before you start

1. Branch from **`dev`**. `main` is the production branch: promotion pull requests from `dev` update it, and each merge to `main` cuts a release automatically.
2. Read [ARCHITECTURE.md](ARCHITECTURE.md), [docs/scope.md](docs/scope.md), and [docs/development.md](docs/development.md).

## Local setup

```sh
npm ci --ignore-scripts
npm rebuild tree-sitter-cli
npx --no-install tree-sitter generate
cargo build
```

You need Node.js 26 (`.nvmrc`; `package.json` requires 24 or newer) and Rust 1.90 or newer. The crate itself builds with 1.85, its declared `rust-version`, but `cargo test` and `cargo clippy --all-targets` also build the `tree-sitter` dev-dependency, which needs 1.90.

`--ignore-scripts` skips the package's own `node-gyp-build` install script, which needs a C++ build toolchain. It also skips the CLI's binary download, which `npm rebuild tree-sitter-cli` fetches. The exact tree-sitter CLI version is declared in `package.json` and resolved by `package-lock.json`; CI uses the same lockfile.

Regenerate the parser and commit the diff after any `grammar.js` change; a committed parser that has drifted from the grammar is a CI failure. On a machine without MSVC, prefix `tree-sitter test` and `tree-sitter parse` with `CC=gcc CXX=g++`.

## Validation before a pull request

```sh
npx --no-install tree-sitter test
node test/generate-node-kinds.mjs
node test/check-registries.mjs
node --test tools/*.test.mjs
npm run lint
npm run format:check
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
npm test
```

`test/corpus/` holds per-construct tree assertions and `test/fixtures/*.sql` are larger files checked for `ERROR`, `MISSING`, and zero-width nodes; [docs/development.md](docs/development.md) has the fixture loop. `npm run lint` also type-checks `test/`, `tools/`, and `bindings/node/` with `tsc`. `npm test` needs a full `npm ci` so the native addon is built.

When you touch the Go binding or the parser, also run the Go test, which needs Go 1.26 or newer and cgo:

```sh
go test ./bindings/go
```

When you touch the Python binding or the parser, run the Python tests in a virtual environment:

```sh
pip install . pytest "tree-sitter~=0.25"
pytest bindings/python/tests
```

CI (`Verify`) runs all of this, plus secret scanning, workflow linting, a PR title check, and the version, package-contents, and job-plan checks from the shared [tree-sitter-tools](https://github.com/alfpricot/tree-sitter-tools) actions. It also compiles `src/scanner.c` with `-Wall -Wextra -Wpedantic -Werror`. Depending on what changed, it also:

- fuzzes the parser with `npx --no-install tree-sitter fuzz` when the scanner or `verify.yml` changes (the command exits 0 even when a case fails, so read its summary for `failed fuzzing`);
- builds the crate with Rust 1.85, its declared `rust-version`, when a path the crate builds from changes;
- runs the Python tests against the sdist when a path the Python package builds from changes;
- builds and tests the Python wheels with cibuildwheel when the Python packaging files change, and on every pull request into `main`.

A pull request that changes only root or `docs/` markdown, `NOTICE`, `CODEOWNERS`, or the Dependabot config skips the build jobs. So does a draft, whose final `Verify` check fails until it is marked ready.

The two release scripts in `tools/` (`release-policy.mjs` and `package-check.mjs`) are not what CI runs, apart from `release-policy.test.mjs`: Verify and Release call the shared actions instead. They stay for local checks, and because a release re-run of a tag cut before the move to the shared actions runs that tag's own `release.yml`, which reads them from `main`. To run the shared versions locally, clone tree-sitter-tools next to this repository and run `node ../tree-sitter-tools/scripts/package-check.mjs` (or `release-policy.mjs versions`) from here.

## Pull requests

- Open pull requests against **`dev`**.
- Use a Conventional Commit title (`feat:`, `fix:`, `docs:`, `chore:`, `test:`, ...).
- Keep each pull request to one change; link the issue it resolves in the body.
- Regenerate and commit `src/parser.c` and `test/node-kinds.txt` alongside any `grammar.js` change; CI diffs both against a fresh regenerate and fails on drift.
- Add a corpus case, or extend a fixture, for any new construct.
- A node-kind addition, removal, or rename is part of the published API surface (see [docs/consuming.md](docs/consuming.md)); call it out in the description so it reaches `CHANGELOG.md`.

## Copied files

Some files are shared with the other `alfpricot/tree-sitter-*` grammar repositories and differ between them only in the grammar name. Each starts with a header naming the reference copy in [`tree-sitter-snowflake`](https://github.com/alfpricot/tree-sitter-snowflake): `.github/dependabot.yml`, `.oxfmtrc.json`, `.oxlintrc.json`, `.rustfmt.toml`. When you fix one of them, carry the same fix to the reference copy and the other grammar repositories, or say in the pull request why it does not apply there.

The workflows in `.github/workflows/`, the binding scaffolding under `bindings/`, `pyproject.toml`, and `setup.py` follow the same layout in every grammar without being identical, so a fix to a part they share is ported the same way. The release, package-content, version, and CI-plan checks are not copied: Verify and Release run them from the shared actions in [`alfpricot/tree-sitter-tools`](https://github.com/alfpricot/tree-sitter-tools), pinned at `@v1`, so a fix to those goes there.

## Releases

Releases are cut by gala from the Conventional Commit history when `dev` is promoted to `main`; do not bump versions or edit `CHANGELOG.md` by hand. `feat` commits bump the minor version, `fix`, `perf`, `refactor` and `revert` bump the patch version, and a `!` suffix or `BREAKING CHANGE:` footer bumps the major version. The version lives in `Cargo.toml`, `package.json`, `tree-sitter.json`, and `pyproject.toml`, and a release bumps all four and regenerates the parser in the release commit.

The release workflows need this repository setup:

- Two environments, `release` and `publish`.
- The `RELEASE_DEPLOY_KEY` secret in the `release` environment (not at repository level), with a matching write deploy key that is a bypass actor on the `main` and `dev` rulesets and the `v*` tag ruleset. The `Gala release` workflow runs in that environment and passes the key only to the step that runs gala.
- A trusted publisher on crates.io for `tree-sitter-mssql` and on npm for `tree-sitter-mssql`, each naming this repository, the workflow file `release.yml`, and the environment `publish`. The `Release` workflow exchanges the job's OIDC token for short-lived publish credentials, so the current workflow uses no `CARGO_REGISTRY_TOKEN` or `NPM_TOKEN` secret. Neither secret is set. The `release.yml` of every tag up to v1.0.1 reads both, so add them back before re-running one of those releases. GitHub Packages uses the workflow's own token.
- A pending trusted publisher on PyPI for `tree-sitter-mssql` naming this repository, the workflow `release.yml`, and the environment `publish` (PyPI accepts a pending publisher for a project that does not exist yet), then the repository variable `PUBLISH_PYPI` set to `true`. Until it is `true`, the release builds the wheels and sdist but publishes nothing to PyPI.
- Go needs no setup: it reads the module from the repository tags.

## Documentation

| Document | Covers |
| --- | --- |
| [docs/scope.md](docs/scope.md) | What the grammar covers and how it treats SQL Server versions |
| [docs/consuming.md](docs/consuming.md) | Symbol, ABI, query files, node-kind stability |
| [docs/development.md](docs/development.md) | Building, testing, linting, fuzzing |
| [docs/accepted-gaps.md](docs/accepted-gaps.md) | Known differences from SQL Server |
