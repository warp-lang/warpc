<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/warp-lang/.github/main/profile/warp-logo-white.svg">
    <img src="https://raw.githubusercontent.com/warp-lang/.github/main/profile/warp-logo.svg" alt="Warp" width="240">
  </picture>
</p>

# warpc

`warpc` is the compiler for [Warp](https://github.com/warp-lang/warp), written in Warp and built by [`warpboot`](https://github.com/warp-lang/warpboot) until it can build itself.

**Status: no source yet.** The repository holds this README, `AGENTS.md`, and `LICENSE`: there is no compiler to build, no `SPEC.lock`, and nothing to run.

## Start here

| Read | What it covers |
| --- | --- |
| [The design](https://github.com/warp-lang/warp/blob/main/docs/design.md) | What the compiler is for, and what the first version keeps. |
| [The toolchain contract](https://github.com/warp-lang/warp/blob/main/docs/toolchain-api.md) | The interface `warpc` implements: edits, checks, diagnostics, and the change summary. |
| [The grammar](https://github.com/warp-lang/warp/blob/main/docs/grammar.md) | The syntax it parses and the tree it prints. |
| [How the repositories work](https://github.com/warp-lang/warp/blob/main/docs/repositories.md) | The pin, the corpus, the parity rule, and what a merge requires. |
| [Decision 0001](https://github.com/warp-lang/warp/blob/main/docs/decisions/0001-bootstrap-compiler-in-rust.md) | Why the compiler is written in Warp and bootstrapped in Rust. |
| [AGENTS.md](AGENTS.md) | The rules a change here follows. |

## License

MIT. See [LICENSE](LICENSE).
