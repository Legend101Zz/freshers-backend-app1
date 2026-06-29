# Notes

### 2026-06-29
- Trace the file watcher so a stale cache cannot outlive its source.
- Refactor the read path so the error survives the round trip instead of being flattened.
