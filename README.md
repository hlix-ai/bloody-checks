<!-- hlix-site-header -->
<p align="left">
  <a href="https://checks.hlix.ai"><img src="site/assets/checks-logo.svg" alt="bloody-checks" height="48" /></a>
</p>

[![Website](https://img.shields.io/badge/docs-checks.hlix.ai-E40017?style=flat-square)](https://checks.hlix.ai) [![Built by hlix.ai](https://img.shields.io/badge/by-hlix.ai-0B0B0C?style=flat-square)](https://hlix.ai)
# bloody-checks

A standalone, project-agnostic, content-hashed incremental verifier written in [Blood](https://blood-lang.org).

Compiles to a single **~817 KB native binary** with zero Node, Python, or JVM runtime overhead. Works in any repository (TypeScript, Rust, Go, Python, Blood, monorepos) to turn multi-minute pre-push and CI verification suites into milliseconds on unchanged packages.

## Features

- **Project-agnostic `bloody-checks.toml`:** Declare `[[check]]` shell checks (with per-package `inputs` globs, `cwd`, and `depends_on`) and `[[rule]]` native Blood static/policy rules in one file.
- **Content-hashed incremental verdict cache (`.bloody-checks-cache/`):** Pure-Blood parallel SHA-256 hashing over each target's command/spec, matched input file paths & contents, and upstream dependency hashes. Cache keys use relative paths only so `.bloody-checks-cache/` is portable across local runs and GitHub Actions `actions/cache`.
- **Parallel DAG wave execution:** Schedules independent checks and native rules concurrently across OS threads (`std.tasks.PoolTasks`) in topological dependency order with cycle detection.
- **Diff-aware filtering (`--changed` / `--base <ref>`):** Runs only checks/rules whose inputs intersect git changes (plus downstream dependents).
- **Native Blood policy rules:** Built-in parallel `forbid_pattern`, `require_pattern`, and `config_boundary` scanners running directly in native Blood without spawning Node or Python.
- **Structured JSON receipts:** Writes `.bloody-checks-cache/last-receipt.json` on every run (or stdout with `--json`) with overall pass/fail, wall-clock ms, per-target ms, `cached` status, SHA-256 hash, and `file:line` violations.

## Quick Start

```bash
# Build the standalone native binary (Blood 0.0.23)
blood build bloody_checks.cli.main --release -o ./bin/bloody-checks

# Generate a starter bloody-checks.toml in any repo
./bin/bloody-checks init

# Inspect the DAG waves and cache status without running anything
./bin/bloody-checks explain

# Run all checks & rules (populates .bloody-checks-cache/)
./bin/bloody-checks run

# Run only checks affected by your current git diff
./bin/bloody-checks run --changed --base origin/main

# Emit a structured JSON receipt for CI or AI agents
./bin/bloody-checks run --json

# Run a single target + its transitive dependencies
./bin/bloody-checks run --only typecheck:backend

# Clear the cache
./bin/bloody-checks clean
```

## Saving CI Minutes with GitHub Actions

Because `.bloody-checks-cache/` keys verdicts purely on relative paths, file contents, commands, and dependency hashes, you can restore it across PR runs with `actions/cache`:

```yaml
# .github/workflows/bloody-checks-example.yml
name: bloody-checks
on:
  pull_request:
  push:
    branches: [main]

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Restore bloody-checks verdict cache
        uses: actions/cache@v4
        with:
          path: .bloody-checks-cache
          key: bloody-checks-${{ runner.os }}-${{ hashFiles('bloody-checks.toml', 'bun.lock') }}-${{ github.sha }}
          restore-keys: |
            bloody-checks-${{ runner.os }}-${{ hashFiles('bloody-checks.toml', 'bun.lock') }}-
            bloody-checks-${{ runner.os }}-

      - name: Run incremental verification
        run: bloody-checks run --json > verdict.json
```

## Workspace Layout

- `packages/core` (`bloody_checks`, `caps: []`): Reusable pure-Blood library (TOML parser, glob matcher & repo walker, pure-Blood SHA-256, Kahn DAG scheduler, parallel native rule engine, verdict cache, JSON receipt formatter).
- `packages/cli` (`bloody_checks.cli`, `caps: [.Env, .Fs, .Process, .Stdio, .Scheduler]`): Standalone CLI binary.

## License

MIT
