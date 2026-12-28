<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/assets/checks-logo.svg" />
  <source media="(prefers-color-scheme: light)" srcset="site/assets/checks-logo-light.svg" />
  <img src="site/assets/checks-logo-light.svg" alt="bloody-checks" height="64" />
</picture>

<p><strong>A standalone, content-hashed incremental verifier in Blood — parallel DAG waves, portable verdict cache, and native policy rules.</strong></p>

<p>
  <a href="https://checks.hlix.ai"><img src="https://img.shields.io/badge/docs-checks.hlix.ai-E40017?style=flat-square" alt="docs" /></a>
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.26+-FF7A00?style=flat-square" alt="Blood" /></a>
  <a href="https://checks.hlix.ai/#benchmarks"><img src="https://img.shields.io/badge/binary-817%20KB-FFCC00?style=flat-square" alt="binary" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0B0B0C?style=flat-square" alt="license" /></a>
</p>

<p>
  <a href="#quick-start">Quick Start</a> ·
  <a href="#benchmarks--proof">Benchmarks &amp; Proof</a> ·
  <a href="#saving-ci-minutes-with-github-actions">CI</a> ·
  <a href="https://checks.hlix.ai/#docs">Docs</a> ·
  <a href="#part-of-the-hlix-open-source-blood-stack">Blood Stack</a>
  <br/>
  ⭐ <a href="https://github.com/hlix-ai/bloody-checks">Support us with a star on GitHub</a>
</p>

</div>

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
# Build the standalone native binary (Blood 0.0.26)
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

## Benchmarks & Proof

Real-world production monorepo benchmark: **21,508 files · 18 packages · 23 checks across a 3-wave DAG · TypeScript + Astro + Bun monorepo on Apple M5 Max**, plus 3 native Blood static policy rules.

<p align="center">
  <img src="site/assets/benchmarks/snap-01-speed-progression.png" alt="bloody-checks speed progression: 79.43 s sequential baseline to 2.31 s warm cached run" width="100%" />
</p>

| Run | Time | Speedup vs. baseline | Cache |
| --- | ---: | --- | --- |
| Sequential baseline (18 TypeScript typechecks + vocab + tokens) | **79.43 s** | 1.0× | 0/20 |
| `bloody-checks` cold (3-wave parallel DAG, 0 cached) | **63.44 s** (31.76 s with warm `.astro`) | 1.25× (2.5×) | 0/23 |
| 1-file PR edit, full 23-target suite | **7.40 s** | **10.7× faster** | 19/23 cached |
| 1-file PR edit with `--changed` | **5.13 s** | **15.5× faster** | 7 targets, 3 cached |
| Warm cached run (0 files changed) | **2.31 s** | **34.4× faster** | 23/23 cached |
| Native Blood 3 policy rules (9,731 file scans, uncached) vs. Bun/TS equivalent | **465.4 ms** (142 ms pure parallel scan) vs. **622.1 ms** | **1.34× faster** | Identical 0-violation findings |

Binary: **817 KB** (836,154 bytes) standalone native executable. `packages/core` declares `caps: []`; `blood check` ok, 0 lint findings, 8/8 tests passing.

<p align="center">
  <img src="site/assets/benchmarks/snap-02-terminal-diff-and-cache.png" alt="Real terminal transcripts: 1-file PR edit vs. warm cached run across 23 checks" width="100%" />
</p>

<p align="center">
  <img src="site/assets/benchmarks/snap-03-native-policy-vs-bun.png" alt="Native Blood static policy rules vs. Bun/TypeScript equivalent" width="100%" />
</p>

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

> [!TIP]
> **Enjoying bloody-checks?** Support the project with a star on GitHub: [⭐ Star hlix-ai/bloody-checks](https://github.com/hlix-ai/bloody-checks). It helps other Blood developers discover it, and it genuinely helps us keep improving it.

## Part of the Hlix Open-Source Blood Stack

| Project | What it does | Docs | Source |
| --- | --- | --- | --- |
| **plasma** | Blood-native web framework with compile-time DI, OpenAPI 3.1, async HTTP/1.1 keep-alive, and Cloudflare Workers Wasm | [plasma.hlix.ai](https://plasma.hlix.ai) | [hlix-ai/plasma](https://github.com/hlix-ai/plasma) |
| **bloody-agents** | Durable serverless agent runtime with append-only replay logs, human approvals, and explicit capabilities | [agents.hlix.ai](https://agents.hlix.ai) | [hlix-ai/bloody-agents](https://github.com/hlix-ai/bloody-agents) |
| **bloody-checks** | Incremental content-hashed verification runner and native Blood policy scanner | [checks.hlix.ai](https://checks.hlix.ai) | [hlix-ai/bloody-checks](https://github.com/hlix-ai/bloody-checks) |

Built in Blood by [hlix.ai](https://hlix.ai).
