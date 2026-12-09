# Benchmark Methodology & Results

Command: `npm run benchmark -- 500` (deterministic seeds `0..499`, 30 operations per sequence). Exits with code `0` if every `correct` target has `0` failures and every `bug` target is detected at least once.

## Deterministic 500-Seed Results

| Target                                               | Expected | Sequences | Failing | Detected | Avg Length | Avg Minimized |
| ---------------------------------------------------- | -------- | --------: | ------: | -------: | ---------: | ------------: |
| `refund fixed`                                       | correct  |       500 |       0 |     0.0% |          0 |             0 |
| `refund buggy` (retry not recognised)                | bug      |       500 |     499 |    99.8% |         30 |             2 |
| `refund always-reject` (mutant)                      | bug      |       500 |     500 |   100.0% |         30 |             1 |
| `hono-idempotency memoryStore fixed (28e0f9e)`       | correct  |       500 |       0 |     0.0% |          0 |             0 |
| `hono-idempotency memoryStore parent (dc5c675, #89)` | bug      |       500 |     431 |    86.2% |         30 |             4 |

**How to read the table:**

- For `correct` targets, `Detected` is the false-positive rate (`0.0%` expected).
- For `bug` targets, `Detected` is the fraction of generated sequences that triggered a failure under this specific generator.
- `Avg Length` and `Avg Minimized` are averaged over failing sequences only (`0` on passing targets simply means no sequence failed).

## Observed Check & Shrink Timings

Run with `npm run benchmark:timing` (single run, no warmup) on Node.js `v24.22.1`, Windows 11 (`win32/x64 10.0.26200`), Intel Core i5-12500H:

| Target                 | Check ms | Shrink ms |
| ---------------------- | -------: | --------: |
| `refund fixed`         |    6.149 |     0.000 |
| `refund buggy`         |    0.642 |    27.500 |
| `refund always-reject` |    0.301 |     9.828 |
| `store fixed`          |    9.789 |     0.000 |
| `store parent`         |    3.724 |   100.551 |

Check time includes service/model instantiation and checking (excluding sequence generation). Shrink time includes all re-checks performed during operation removal. Failure counts are deterministic; timings vary by hardware and runtime environment.

## Limitations

- The benchmark covers 5 targets (3 simulated refund implementations and 2 pinned upstream lock-store versions) with 1 real public bug ([CASE-001.md](CASE-001.md)).
- Detection rates depend strongly on generator parameters (small key/amount domain, `maxSize = 2`, 30 operations) and must not be extrapolated as general bug-detection accuracy across arbitrary software.
