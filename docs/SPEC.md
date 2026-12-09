# Specification & Contracts

## 1. Refund Service Specification

This specification models a single-order refund service for stateful logic checking (not a production payment processor):

- Each check session models one paid order. `paid` is a non-negative safe integer (minor currency units).
- Each request contains `id` (a string that is non-empty after `.trim()`) and `amount` (a positive safe integer). IDs are compared verbatim without trimming or case folding.
- Invalid inputs return `invalid` and must not mutate state.
- A previously accepted `id` retried with the **same** `amount` returns `accepted` without increasing the refunded total, even when the remaining balance is `0`.
- A previously accepted `id` retried with a **different** `amount` returns `conflict` and must not mutate state.
- A new `id` whose `amount` exceeds the remaining balance returns `exceeds-balance` and must not mutate state.
- A new valid `id` within the remaining balance increases the refunded total by `amount` and records `id` as accepted.
- Only accepted IDs are stored; rejected requests do not occupy an ID slot.
- All operations run sequentially in a single in-memory process (no database, concurrency, crash recovery, or TTL).

### Checked Properties & Reference Model

- Refunded total always remains within `[0, paid]`.
- Rejected requests never change the refunded total.
- New accepted requests increase the total by exactly `amount`; accepted retries leave the total unchanged.
- Both the returned `status` and `total()` are compared against `src/model.ts` on every step, catching defective implementations such as always-reject services.

## 2. External Refund Adapter Contract

`npm run check-module -- <path/to/adapter.mjs> [seed]` loads an ES module exporting:

```ts
export function create(paid: number): {
  refund(req: { id: string; amount: number }): {
    status: 'accepted' | 'invalid' | 'conflict' | 'exceeds-balance';
  };
  total(): number;
};
```

- Each call to `create(paid)` must return a fresh, isolated service instance.
- Exceptions thrown during `refund()`/`total()` are classified as `service-threw`, and malformed return values (non-object results, invalid statuses, or non-safe-integer totals) are classified as `contract-violation`.
- Invalid module shapes (missing `create` or malformed instance returned by `create()`) exit with code `2`.
- **Exit codes:** `0` = no violation across 100 generated sequences; `1` = violation detected (minimized sequence printed and schema v3 report exported); `2` = invalid arguments or broken adapter contract.
- **Trust boundary:** Adapters execute with the current user's Node.js permissions (trusted code only; no sandbox or per-operation timeout).

## 3. External Lock-Store Adapter Contract

`npm run check-store -- <path/to/adapter.mjs> [seed]` loads an ES module exporting:

```ts
export function create(options: { maxSize: number }): {
  get(key: string): Promise<unknown>;
  lock(key: string): Promise<boolean>;
  complete(key: string): Promise<void>;
  delete(key: string): Promise<void>;
};
```

- Rules and real-world case details are documented in [CASE-001.md](CASE-001.md).
- Exit codes follow the same `0` / `1` / `2` convention and export schema v3 reports on failure.

## 4. Report Formats & Replay

### Built-in Reports (Schema v1 / v2)

- `check:buggy` writes `reports/<run>/failure.json` (`schema: 2`) and `repro.test.ts` into a unique timestamped + random hex directory.
- `replay` accepts schema v1 (legacy) and v2, and rejects unknown schemas or empty request sequences with exit code `2`.

### External Reports (Schema v3)

- `check-module` and `check-store` write `failure.json` (`schema: 3`), `report.html`, and `repro.test.ts` into a unique directory created via `mkdtemp`.
- Schema v3 records `contract`, `config` (`paid` or `maxSize`), `seed`, minimized `operations`, `originalLength`, `failure`, and `provenance` (tool version, timestamp, `runId`, adapter basename, and entry-file SHA-256 hash).
- `replay-external <report> <adapter> [--allow-changed]` validates the report and compares the adapter's entry-file SHA-256 hash _before_ calling `import()`. Hash mismatches exit with code `2` unless `--allow-changed` is explicitly set.
- Exported `repro.test.ts` requires `PATCHLAB_ADAPTER` (and `PATCHLAB_ALLOW_CHANGED=1` when intentionally testing a modified/fixed implementation).
- Static HTML reports escape all dynamic values and contain no scripts.

### Benchmark Timing (`--timing`)

- `benchmark [n] --timing` adds `Check ms` and `Shrink ms` columns along with Node.js/OS environment details.
- Check timing includes service/model creation and checking (excluding sequence generation, with no warmup). Failure counts remain deterministic regardless of timing.
