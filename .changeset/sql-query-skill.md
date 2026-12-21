---
'@rushdb/skills': minor
---

New `rushdb-sql-query` skill for the MCP server's SQL toolset (`@rushdb/mcp-server` 3.9 and later): read the schema once, answer with one `runSql` statement, apply certified metrics and filters, and repair a statement from its error or catalog warnings. Works against RushDB Cloud and a standalone engine that runs SQL.

`@rushdb/mcp-server` 3.9 removes `findRecords` and `getSearchQuerySpec`, so the skills that used them change: `rushdb-query-builder` is now the skill for SearchQuery in SDK code (`db.records.find`) and for MCP servers before 3.9; `rushdb-faceted-search` builds its `where` for the SDK and previews results with `runSql`; `rushdb-domain-template` gives its starter queries as SQL; `rushdb-agent-memory` looks memories up with `runSql` or vector search.
