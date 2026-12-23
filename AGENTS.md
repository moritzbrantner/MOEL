# MOEL

A data language that is a strict superset of TOML, with a Rust parser, Serde support and a CLI. `docs/language.md` is the language definition.

## Boundaries

- Every valid TOML document stays a valid MOEL document with the same meaning. A change that breaks this is not allowed, whatever it adds.
- `src/lib.rs` owns parsing and values, `src/schema.rs` optional `schema.moel` validation, `src/de.rs` Serde deserialization, `src/diagnostics.rs` error paths and spans. `src/bin/moel.rs` only presents them.
- Ordinary parsing and `from_str` never look for or require a schema.
- A UUID or UTC timestamp is only the explicit MOEL primitive. Do not infer one from a string.
- Parsing, serialization and diagnostics are deterministic. Error text and spans are covered by `tests/diagnostics.rs`.

## Checks

`cargo fmt --all -- --check`, `cargo clippy --all-targets --all-features -- -D warnings`, `cargo test --all-features`.

A language change updates `docs/language.md` and `tests/language.rs` together.
