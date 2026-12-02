# Rust-Anything — Incremental Rust Porting & Behavior Parity

**Trigger:** Activate when building new CLI/backend tools in Rust or porting slow/bloated Python, JS/TS, Go, or shell code into fast, zero/minimal-dependency Rust.

## Core Rules
1. **Incremental over big-bang:** Never rewrite an entire app in one shot. Port one module, CLI subcommand, or endpoint at a time.
2. **Record baseline first:** Capture the original program's exact inputs, stdout/stderr, exit codes, and edge cases *before* porting.
3. **Pure stdlib first (`ponytail`):** Prefer pure Rust `std` (`std::fs`, `std::process`, `std::io`) with zero external crates whenever possible; compile directly with `rustc -O` or a minimal `Cargo.toml`.
4. **Verify parity at every step:** Run the Rust unit against the same baseline inputs (`harness-execution` gates) — output and exit codes must match before moving to the next unit.
5. **Keep modules `<=100` lines** where practical, with zero `unwrap()` on untrusted input (`A10:2025` fail-closed error handling).
