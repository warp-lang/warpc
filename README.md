<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/warp-lang/.github/main/profile/warp-logo-white.svg">
    <img src="https://raw.githubusercontent.com/warp-lang/.github/main/profile/warp-logo.svg" alt="Warp" width="260">
  </picture>
</p>

# warpc

`warpc` is the compiler for [Warp](https://github.com/warp-lang/warp), a statically typed language designed to be written by fleets of AI agents working in parallel and reviewed by humans.

The compiler checks, lowers, and builds Warp programs. Its output is meant for agents as much as for people: structured diagnostics with stable codes, precise locations, expected and found types, and machine-applicable fix edits.

**Status: design stage.** There is no working compiler yet — no parser, no checker, no code generator. Development starts from the language specification in [warp-lang/warp](https://github.com/warp-lang/warp).

`warpc` is written in Warp. It is built by a bootstrap compiler written in Rust ([decision 0001](https://github.com/warp-lang/warp/blob/main/docs/decisions/0001-bootstrap-compiler-in-rust.md)), and until `warpc` can build itself the two implementations must agree on the corpus — item for item, diagnostic for diagnostic — with the bootstrap as the reference until `warpc` passes parity and `warpc` as the reference after.

## What it will do

1. **Parse into a canonical syntax tree.** One grammar, one formatter, one tree shape, so every edit produces a minimal and predictable diff.
2. **Check incrementally.** Recompute only what an edit affects, and share results across agents working on the same codebase at once.
3. **Check contracts.** Effects, preconditions, and declared error cases are part of the signature and are verified by the compiler. Examples attached to a function run as its tests.
4. **Report diagnostics that name the fix.** Stable codes, exact spans, expected and found types, and a machine-applicable edit for the common corrections. The same mistake always produces the same message.
5. **Produce a typed IR** for tooling: semantic change summaries, item-level addressing by stable ID, and traceability of what was checked.
6. **Build native code** competitive with C and Rust on compute-heavy work.

## Current state

Nothing is implemented. The milestones ahead are the grammar specification, a baseline task set for measuring agent performance on the language, and a prototype of the canonical syntax tree. Work is tracked in issues on this repository and on [warp-lang/warp](https://github.com/warp-lang/warp); the language itself is specified in that repository.

## Contributing

Every change starts as an issue and lands as its own pull request that closes it. Read [AGENTS.md](AGENTS.md) before opening either.
