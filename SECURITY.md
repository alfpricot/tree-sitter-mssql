# Security policy

## Reporting a vulnerability

Do not open a public issue. Report it privately through [GitHub's private vulnerability reporting](https://github.com/alfpricot/tree-sitter-mssql/security/advisories/new), and include what you found, how to reproduce it, and the impact you expect.

## Scope

This policy covers the grammar, the generated parser, the scanner, and every package built from this repository:

- the `tree-sitter-mssql` crate on crates.io;
- the `tree-sitter-mssql` package on npm and its `@alfpricot/tree-sitter-mssql` copy on GitHub Packages, including the prebuilt native addons;
- the `tree-sitter-mssql` Python package, once it is published to PyPI;
- the Go module `github.com/alfpricot/tree-sitter-mssql`;
- the `tree-sitter-mssql.wasm` build attached to each GitHub Release.

A memory-safety bug, a hang, or runaway memory use on untrusted input is in scope. With a report, include the input (or a minimized version) and which binding you used (Rust, Node.js, Python, Go, the WebAssembly build, or the C API).

## Supported versions

Only the latest release receives fixes. A fix ships as a new release cut from `main`.

## Practices

- No credentials in the repository: `Verify` scans the working tree and the Git history for secrets on every pull request.
- npm dependencies are pinned to exact versions in `package.json`.
- crates.io, npm, and PyPI publish through trusted publishing (OIDC), so the repository stores no registry token.
