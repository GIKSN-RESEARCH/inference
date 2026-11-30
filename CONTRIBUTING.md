# Contributing

The [org-wide contribution rules](https://github.com/GIKSN-RESEARCH/.github/blob/main/CONTRIBUTING.md) apply here.

## Where things go

| Path | Contents |
| --- | --- |
| `research/` | Research notes, experiments and how to run them on Kaggle |
| `rfps/` | Design proposals and decisions |
| `crates/` | The engine, one crate per concern. Empty until designs are accepted |
| `docs/ROADMAP.md` | The planned order of work |

## Commands

```bash
cargo fmt --all
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps
cargo +1.85.0 test --workspace --locked
cargo deny check
```

Once GPU tests exist, run them with:

```bash
cargo test --workspace --features gpu
```

## Unsafe code

Only `giksn-kernels` and `giksn-gpu` may use unsafe code. Everywhere else `unsafe_code` is forbidden. Each unsafe block will need a `// SAFETY:` comment explaining why it is sound.

## Correctness first

No optimisation will be merged unless the golden reference test still passes. Tests will state their tolerances next to the assertion. Tolerances will loosen only where precision really drops.

## Reference hardware

See [reference hardware](research/hardware.md). Record the hardware and environment with every measurement.

## Running research on Kaggle

See [the Kaggle guide](research/kaggle/README.md).

## Governance checks

The governance callers pin a reviewed central commit. A bot updates PR guidance and syncs label definitions. Manual label runs preview by default. During solo maintenance, PRs enter the squash queue after the required checks pass and review threads are resolved. See the [shared maintainer guide](https://github.com/GIKSN-RESEARCH/.github/blob/main/MAINTAINERS.md). Rust 1.85.0 is the minimum supported version. GPU fixtures are not run on hosted CI.
