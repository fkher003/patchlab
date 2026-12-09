# Case Study 001: Reproducing `paveg/hono-idempotency #89`

| Field            | Value                                                                            |
| ---------------- | -------------------------------------------------------------------------------- |
| Upstream project | `paveg/hono-idempotency` (MIT licensed; verified via upstream `LICENSE`)         |
| Issue            | https://github.com/paveg/hono-idempotency/issues/89 (closed)                     |
| Fix commit       | `28e0f9e4c36426c1e0d3ca6c5600ac6d65bbca02` (PR #98)                              |
| Parent commit    | `dc5c675ed3498894c795ce7d80ba5fde090ec610`                                       |
| Vendored source  | `vendor/hono-idempotency/` (verbatim upstream files + `LICENSE` and `NOTICE.md`) |
| Scope            | In-memory `memoryStore` only, executed sequentially (no Hono HTTP framework)     |

## Bug Summary

When `memoryStore({ maxSize })` exceeds its capacity, the parent implementation evicts the oldest entry from the map regardless of its status—even if that entry is still `processing`. Once evicted, a subsequent `get(key)` returns `undefined` or a duplicate `lock(key)` returns `true`, allowing a concurrent/duplicate request to bypass the active idempotency lock.

## Reproducing with PatchLab

```bash
npm run check-store -- examples/hono-parent.mjs   # exit 1: FAIL, shrunk from 30 -> 4 operations
npm run check-store -- examples/hono-fixed.mjs    # exit 0: PASS across 100 sequences
```

Or run the complete end-to-end flow (detect, shrink, replay parent/fixed, and run the exported regression test):

```bash
npm run showcase
```

`test/lockstore.test.ts` also directly verifies the minimal sequence from issue #89 (`maxSize = 1`: `lock k1`, `lock k2`, `lock k1` → `processing-key-relocked`) on the parent code and confirms the fixed version passes.

## Checked Invariants & Limitations

- **Invariant:** Based on the upstream store contract (`lock` returns `false` if a key already exists), any key locked and not yet completed or deleted must remain visible to `get()` and must not be re-lockable.
- **Completed keys:** The checker intentionally places no retention requirement on `completed` keys, since evicting completed entries under `maxSize` pressure is valid.
- **Limitations:** TTL expiration, real concurrency races, and other upstream store backends are not tested. A `PASS` result covers 100 generated sequences × 30 operations at `maxSize = 2` and is not a formal proof of correctness.
- **Attribution:** PatchLab reproduces this previously disclosed public bug for validation purposes and is not affiliated with the upstream project.
