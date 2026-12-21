---
name: rushdb-sql-query
description: Answer questions about data stored in RushDB with SQL through the RushDB MCP server. Use whenever an agent needs to count, list, filter, rank, group or join records, follow relationships, or apply the project's certified metrics, and the server lists runSql (its default toolset).
---

# RushDB SQL Query

The shortest path from a question to an answer: read the schema once, write one SQL statement, run it.

**Never guess table, column or value names. Read them from the schema.**

## Prerequisites

- The **RushDB MCP server** is connected and lists `runSql` (`@rushdb/mcp-server` 3.9 and later). Remote: `https://mcp.rushdb.com/mcp`. Local: `npx @rushdb/mcp-server` with `RUSHDB_API_KEY`, or `RUSHDB_MODE=direct` against a standalone engine that runs SQL (`sql` among `rushdb serve --languages`, as in the default set). See https://docs.rushdb.com/mcp-server/quickstart
- If the server lists `findRecords` but not `runSql` (an `@rushdb/mcp-server` before 3.9), use the `rushdb-query-builder` skill instead.

## Workflow

### 1. Schema (first call, once per conversation)

```
getSchemaMarkdown()
```

It starts with how to query this project in SQL (the same rules as [references/sql-guide.md](references/sql-guide.md), plus this engine's temporal rules), then lists every label with its record count, the properties with type and sample values or ranges, the relationships, the owner's certified metrics and filters, and where synced data comes from. Pass `{ force: true }` if labels were added in the last hour.

### 2. Values you don't know the spelling of

- A name, code or phrase the user typed: `searchValues({ query: "berlin" })` returns where it is stored and how it is spelled.
- A word that is not a label or property: `resolveNames({ names: ["patients"] })`.

### 3. One statement

```
runSql({ sql: "SELECT c.\"name\", count(*) AS orders FROM \"Customer\" c JOIN rushdb_edges.placed p ON p.__source_id = c.__id GROUP BY c.\"name\" ORDER BY orders DESC NULLS LAST, c.\"name\" LIMIT 5" })
```

The result is `{ columns, rows, skip, hasMore }`. `hasMore: true` means more rows at `skip + limit` (`limit` defaults to 100, at most 1000).

### 4. Read the result

- **An error** names what to fix: an unknown table or column (with suggestions), a syntax or type error, a time limit (filter earlier, join on `__id`, add a `LIMIT`) or a size cap (add filters or a `LIMIT`). Fix the statement and run it again.
- **Catalog warnings** mean the statement compares a text no row holds (for example `'berlin'` where the data stores `'Berlin'`). Re-run with the stored spelling before saying nothing matched, and tell the user.

## Rules that decide correctness

- **Aggregate in SQL.** "How many", "total", "average", "per X" are `count(*)`, `sum(…)`, `avg(…)` with `GROUP BY`; never fetch rows to count them.
- **Certified definitions win.** When the question uses a metric's or filter's name or synonym, use its SQL as written and only add the grouping, ordering and limit asked for.
- **Rank on the metric the words name**, best end `DESC NULLS LAST`, worst end `ASC NULLS FIRST` with a `LEFT JOIN` and `COALESCE(…, 0)` so records with nothing still appear; break ties. "Top 5" is `LIMIT 5`; without a number, no `LIMIT`.
- **Join through relationships or shared keys only.** `rushdb_edges.<type>` on `__source_id` / `__target_id`, or two properties that hold the same key. Never compare `__id` with a property.
- **Free text** is `ILIKE '%text%'` unless the exact stored value is known.
- **Lists** select the root table's `__id` first, then the columns the user needs; `DISTINCT` when joins repeat a record.

## Other tools

- Meaning-based search over text with an embedding index: `semanticSearch` / `vectorSearch`. Keyword search: `textSearch`.
- Writes (`createRecord`, `upsertRecords`, `attachRelation`, `bulkDeleteRecords` …) only when asked. Confirm deletes and overwrites, and show what a bulk delete would hit with `runSql` first. Tools that take a `where` (`bulkDeleteRecords`, `exportRecords`, `findOneRecord` …) state its syntax in their description.
- `smartSearch` turns a question into SQL on the server and uses AI credits: only when the user asks for Smart search.
