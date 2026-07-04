# Notes

### 2026-06-29
- Trace the file watcher so a stale cache cannot outlive its source.
- Refactor the read path so the error survives the round trip instead of being flattened.

### 2026-06-30
- Audit the config loader so the error survives the round trip instead of being flattened.
- Split the environment variable so the reported count matches the count actually performed.

### 2026-07-01
- Extend the error message so the cost is paid once instead of once per page.
- Document the read path so the same input no longer produces two different results.
- Guard the build step so a truncated input is rejected rather than silently accepted.

### 2026-07-02
- Audit the lint rule so the same input no longer produces two different results.

### 2026-07-03
- Land the pagination cursor so a stale cache cannot outlive its source.

### 2026-07-04
- Land the error message so the reported count matches the count actually performed.
- Split the null check so the slow path is only taken when it is needed.
- Rewrite the pagination cursor so the cost is paid once instead of once per page.
