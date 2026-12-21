---
'@rushdb/skills': minor
---

New `rushdb-sql-query` skill for the MCP server's default SQL toolset: read the schema once, answer with one `runSql` statement, apply certified metrics and filters, and repair a statement from its error or catalog warnings. `rushdb-query-builder` now points to it when the server lists `runSql`, and stays the skill for the classic toolset and standalone engines.
