# Architecture & Module Boundaries

## Overview

```mermaid
flowchart LR
  CLI[CLI Entrypoint] --> G[Seeded Generator]
  G --> C[Model / Invariant Checker]
  C --> S[Target Service / Adapter]
  C --> F[Observed Violation]
  F --> M[1-Minimal Shrinker]
  M --> C
  M --> R[JSON + HTML + Regression Test]
```

| Module                   | Responsibility                                                       | Out of Scope                              |
| ------------------------ | -------------------------------------------------------------------- | ----------------------------------------- |
| `src/refunds.ts`         | Refund service contract and built-in sample implementations          | Database, networking, concurrency         |
| `src/model.ts`           | Independent reference model for refund state transitions             | Calling target implementations            |
| `src/generator.ts`       | Deterministic seeded operation sequence generation                   | Determining pass/fail                     |
| `src/checker.ts`         | Model comparison, invariant observation, and shrinking               | File I/O or external calls                |
| `src/adapter.ts`         | Loading and validating external JS/TS adapter contracts              | Sandboxing untrusted code                 |
| `src/lockstore.ts`       | Generator, invariant checker, and shrinker for lock stores           | Inspecting store internals, concurrency   |
| `src/external-report.ts` | Schema v3 validation, SHA-256 provenance, HTML/test export, replay   | Transitive dependency hashing             |
| `src/benchmark.ts`       | Multi-seed deterministic benchmark with optional check/shrink timing | Cross-tool performance benchmarking       |
| `src/cli.ts`             | Argument parsing, orchestration, file I/O, and exit codes            | Security sandboxing                       |
| `test/*.test.ts`         | Unit, contract, CLI, provenance, and end-to-end showcase tests       | Formal verification of arbitrary programs |

## Key Design Decisions

- **Local-first CLI with zero runtime dependencies:** Keeps replay and CI simple and reproducible. Uses Node's built-in `node:test` runner and runs `tsc --noEmit` separately for strict type checking.
- **Sequential, in-memory execution:** Guarantees deterministic replay from saved sequences and seeds; does not claim thread-safety or distributed concurrency guarantees.
- **Independent reference model (`src/model.ts`):** Comparing both status and cumulative refunded total catches trivial mutants such as an always-reject service that would otherwise satisfy balance-safety properties. Because a reference model can still misunderstand a spec, independent example tests are kept alongside it.
- **1-minimal shrinking:** Removes single operations while preserving the exact failure rule (`failure.rule`). Guarantees no single operation can be deleted further, though not global minimality when two interdependent steps must be removed together.

## Execution Pipelines

1. **Refund model checking:** `generator` → `checker` + `model` → built-in service or external adapter. Exports JSON reports and regression tests.
2. **Idempotency lock-store checking:** `generateStoreOps` → `checkStore` → external store adapter. Minimizes failing sequences and exports schema v3 JSON, static HTML, and executable regression tests.
3. **Deterministic benchmarking (`src/benchmark.ts`):** Runs targets across deterministic seeds (`0..N-1`), reporting failing counts and average minimized lengths, with optional `--timing` separating check and shrink durations.

## Trust Model & Evidence Pipeline (Schema v3)

- Reports are treated as untrusted data and validated before replay. Built-in `replay` accepts schemas v1 and v2; external modules and lock stores use schema v3 via `src/external-report.ts`.
- `replay-external` never auto-executes file paths embedded inside a report. The user must explicitly pass the target adapter path on the CLI.
- Metadata and the adapter entry-file SHA-256 hash are verified _before_ calling `import()`. Modified files are rejected (exit code `2`) unless `--allow-changed` is explicitly provided.
- Hash verification covers the adapter entry file only (`scope: "entry-file-only"`), not transitive dependencies imported by that file.
- Static HTML reports escape all dynamic fields and contain no executable scripts. Each run writes to a unique directory created via `mkdtemp`.
