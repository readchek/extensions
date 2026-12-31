# AGENTS.md

Guidance for anyone changing this repository, human or agent.

## What this is

Chek's official public source extensions, published at
`https://extensions.chek.page/index.json`. Each folder is a crate that builds to
a WebAssembly component against `chek-extension`, the SDK in
[readchek/chek](https://github.com/readchek/chek/tree/main/extensions).

| Path | Contents |
| --- | --- |
| `peppercarrot/`, `gutenberg/` | One source each |
| `scripts/package.ts` | Turns `dist/` into Cloudflare's prebuilt output |
| `.github/actions/chek-cli` | Installs the `chek` command in CI |

## Build and test

Rust 1.97 with the `wasm32-wasip2` target, Bun, and the `chek` command from the
release `CHEK_CLI_VERSION` names in `.github/workflows/`.

Use exactly 1.97: `chek ext build` calls whichever `cargo` is the default, so run
`rustup override set 1.97` first.

```sh
rustup target add wasm32-wasip2
cargo fmt --all --check
cargo clippy --locked --target wasm32-wasip2 --all-targets -- -D warnings
cargo test --locked
bun install --frozen-lockfile
bun run build      # chek ext build, then packaging
```

## Rules

- Publish only sources whose publications are public domain or openly licensed,
  with attribution. Bundle no artwork.
- Bump a source's version whenever its code changes. Chek offers an update only
  when the index lists a new version.
- Move the SDK's pinned `rev` on purpose, after the sources build against it.
- Keep `CHEK_CLI_VERSION` the same in the CI and Deploy workflows.
- **Every push to `main` publishes the catalog**, so merge only with a
  maintainer's approval.
- Never commit `dist/`, `.chek/` or a token.
