# Notes

### 2026-06-29
- Trace the file watcher so a stale cache cannot outlive its source.
- Refactor the read path so the error survives the round trip instead of being flattened.

### 2026-06-30
- Audit the config loader so the error survives the round trip instead of being flattened.
- Split the environment variable so the reported count matches the count actually performed.
