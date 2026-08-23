# Building

```bash
git clone --recurse-submodules https://github.com/mazhar266/QQ-Lang
cd QQ-Lang
cargo build --release
cargo test
```

Rust 2021 on a stable toolchain. Nightly is only for Miri and `cargo-fuzz`.

If you cloned without `--recurse-submodules`:

```bash
git submodule update --init
```

## What gets built

| Artifact | For |
| --- | --- |
| `libqql.rlib` | Rust consumers |
| `libqql.so` / `qql.dll` / `libqql.dylib` | the C ABI, dynamically linked |
| `libqql.a` | the C ABI, statically linked |
| `qql` | the CLI |
| `qql-index` | index builder, with `--features fulltext` |

## Features

| Feature | Adds | Cost |
| --- | --- | --- |
| *(none)* | everything except ranked search | `serde` + `serde_json` |
| `vector` | `` `term` `` similarity | no new dependency; 21 MB of committed indexes |
| `fulltext` | `?"term"` ranked search | tantivy, a large dependency tree |

```bash
cargo build --release --features vector
cargo build --release --features fulltext
cargo build --release --features vector,fulltext
```

Both are off by default so the core stays small for embedded and mobile use.
Without a feature, its query form is refused with `QQL_UNSUPPORTED` — never
silently downgraded.

> **The feature set is baked into the shared library.** A plain
> `cargo build --release` overwrites `libqql.so` with a featureless one, which
> is what [Dart](Dart-Binding) and [C](C-API) consumers load.

## Indexes

| Index | Built by | Committed? | Time / size |
| --- | --- | --- | --- |
| `sources/vectors/*.qv` | `python3 scripts/build-vectors.py` | **yes** | ~90 s, 21 MB |
| `sources/fulltext/<CODE>/` | `cargo run --features fulltext --bin qql-index` | no | ~3 s, 16 MB |

Vector indexes are one deterministic file per source, so they are carried and
the feature needs no build step. Tantivy indexes are directories of binary
segments that churn on every rebuild, so they are generated locally.

Rebuild both after changing any text.

## Data

Text lives in `sources/`, read in each upstream project's own layout — no ETL
step and no second copy. See [Sources](Sources) for provenance, including why
the Quran text is generated from Tanzil rather than vendored.

## Checks

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
./scripts/c-smoke.sh                    # C header + link check
cargo +nightly miri test --test ffi     # after touching src/ffi.rs
cargo +nightly fuzz run parse           # the parser must never panic
```

When touching search, test **every** combination:

```bash
cargo test
cargo test --features vector
cargo test --features fulltext
cargo test --features vector,fulltext
```

Dart:

```bash
cargo build --release --features vector,fulltext
cd bindings/dart && dart pub get && dart test
```

## CI

`.github/workflows/ci.yml` runs fmt, clippy, tests, the C smoke test, Miri on
the FFI tests, short fuzz runs, both feature jobs, and the Dart binding.
