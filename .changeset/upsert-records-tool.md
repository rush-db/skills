---
'@rushdb/skills': patch
---

Point idempotent writes in `rushdb-agent-memory` to the MCP `upsertRecords` tool. `createRecord` and `bulkCreateRecords` no longer accept `mergeBy` / `mergeStrategy` in `@rushdb/mcp-server`; the explicit preference example now calls `upsertRecords`, and the `rushdb-query-builder` mutation table lists it.
