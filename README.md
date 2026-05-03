# libgen-cleanup

`libgen-cleanup` is currently a very early Rust scaffold for a future Library Genesis cleanup utility.

## Intent

The project name strongly suggests a maintenance tool for cleaning, normalizing, or reorganizing LibGen-derived data or files without baking that logic into ad hoc shell scripts.

## Ambition

Because the repo currently contains only a bootstrap binary, the longer-term ambition is necessarily inferred: likely a focused CLI for library hygiene, metadata cleanup, or corpus normalization around LibGen workflows.

## Current Status

This repository is still at the skeleton stage. The only checked-in application behavior is the default starter `Hello, world!` program.

## Core Capabilities Or Focus Areas

- Rust crate scaffolding.
- A root binary entrypoint ready for implementation.
- Minimal project setup for future cleanup workflows.

## Project Layout

- `src/`: Rust source for the main crate or application entrypoint.
- `Cargo.toml`: crate or workspace manifest and the first place to check for package structure.

## Setup And Requirements

- Rust toolchain.

## Build / Run / Test Commands

```bash
cargo build
cargo test
cargo run
```

## Notes, Limitations, Or Known Gaps

- There is not yet an implemented cleanup pipeline in the repo.
- Any product claims beyond the project name should be treated as provisional.

## Next Steps Or Roadmap Hints

- Define the exact cleanup domain: filenames, metadata, duplicates, or corpus structure.
- Replace the bootstrap binary with a first real ingest/cleanup command path.
