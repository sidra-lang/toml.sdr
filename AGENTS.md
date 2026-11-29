# AGENTS.md — Maintenance & PR Rules (`toml.gsa`)

Pure-Geisha TOML v1.0 parser, canonical serializer, and span-based comment-preserving `patch` built on `parsec` and `std.codec` (`native`, `wasm32`, `wasm-gc`, `js`, `ios`).

## Branch, Worktree & Pull Request Workflow (No Direct Push to `main`)

`main` is protected on GitHub and gated by `Test (linux-x86_64)` and `Test (darwin-arm64)`.

1. **Never edit or commit directly on `main` in `~/code/toml.gsa`**:
   - Keep `~/code/toml.gsa` strictly on clean `main` (`git pull --ff-only`).
   - Always open an isolated `git worktree` on a feature/fix branch (`git -C ~/code/toml.gsa worktree add -b <type>/<topic> <workspace>/toml-wt origin/main`).
2. **Open a Pull Request & wait for CI before merging**:
   - Push your branch (`git push -u origin <branch>`), open a PR via `gh pr create`, and merge only after CI passes.
   - Do not self-merge breaking public API changes without user review.

## Architecture & Invariants

1. **Built on `parsec` + `std.codec`**:
   - Both `parse` and `patch` (`scanTomlSections`) share the same `parsec.ByteCursor` grammar rules (`SimdByteSet` bare-key/comment/scalar scanning, O(1) `ptrSliceFromStr`, and `formatParseError`).
   - Reuse `std.codec.{Value, DecodeErr, Decoder, Encode, ...}` so parsed manifests and configs share the exact same `Value` type across `toml`, `json`, and the `geisha` compiler.
2. **TOML v1.0 & `patch` fidelity**:
   - Preserve comments, blank lines, section/key ordering, `[deps]` / `[overrides]` inline-table compact style, `[[array_of_tables]]` updates/appends, and idempotency (`patch(patched, parse(patched)) == patched`).
3. **Contracts & verification**:
   - Keep `verified def` contracts passing `geisha verify`.

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 geisha fmt --check
MACOSX_DEPLOYMENT_TARGET=14.0 geisha check
MACOSX_DEPLOYMENT_TARGET=14.0 geisha verify
MACOSX_DEPLOYMENT_TARGET=14.0 geisha doc toml
MACOSX_DEPLOYMENT_TARGET=14.0 geisha test
```
