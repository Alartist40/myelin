# Anneal — Formal Rust Verification & Boundary Audit

Adapted from `google/anneal` (`cargo-anneal`, `spec-authoring`, `boundary-audit`).
**Trigger:** Activate alongside `rust-anything.md` when verifying critical, `unsafe`, FFI, or low-level Rust code.

## 1. Body-Last Spec Authoring (Prevent Echo & Vacuity)
- **Gather `>=2` non-body sources first:** Synthesize preconditions (`Specs.safety`) and postconditions (`Specs.property`) from docstrings (`/// # Safety`), tests, callers, and ABI/RFC docs *before* reading the Rust body.
- **Discrepancy rule:** If the Rust body contradicts `>=2` non-body channels, stop and raise an Intent Decision — never relax the spec to fit buggy code.
- **Anti-echo & non-vacuity:** Never copy Rust control flow branch-for-branch into specs; state behavioral invariants (bounds, conservation, round-trip). Ensure preconditions are satisfiable (not `False`) and test with dual-polar mutation checks.

## 2. Verification (`cargo anneal verify`)
- Run `cargo anneal verify --request <req.json> --receipt-out <receipt.json>`.
- Treat exit codes (`0` verified, `1` fail, `2` arg/op error, `3` un-replayed fast-check) and Receipt v3 taint (`[OK]` vs `[SCOPED]` vs `[WARN]` vs `[TAINTED]` vs `[FAIL]`) as authoritative.

## 3. Pre-Ship Boundary Audit (`boundary-audit`)
Run a blind read-only audit (ignoring `// SAFETY:` prose and chat claims) before shipping whenever the crate has:
- `unsafe`, `extern`, `asm!` / `naked_asm!`, raw pointers/slices, or `unsafe fn` specs;
- Non-default build/panic/overflow flags (`RUSTFLAGS`, linker flags);
- Any `taint_reasons`, `excluded_items`, `assumed_stubs`, or `spec_warnings` in the receipt.
Verify: (1) theorem vs shipped code, (2) build flags vs captured config, (3) caller `# Safety` non-vacuity, (4) FFI/ABI wrappers outside MIR, and (5) receipt hashes.
