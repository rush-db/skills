# SQL guide

The rules `getSchemaMarkdown` puts in front of the schema in the SQL toolset. Write one read-only SELECT (PostgreSQL dialect, Apache DataFusion) and run it with `runSql`. Use only the tables, columns and relationship types the schema lists.

- Every label is a table; quote it with its exact spelling: `"Person"`. Table names match case-insensitively, so two labels that differ only by case are one table.
- Columns: `__id` (record id, text) plus one column per property listed for that label. Quote property names: `"firstName"`. A record that lacks a property reads `NULL`.
- Every relationship type is a table `rushdb_edges.<type in lowercase>` with columns `__id`, `__source_id`, `__target_id`, `__type` and the edge properties. A row `(A)-[:T]->(B)` means `A.__id = __source_id` and `B.__id = __target_id`; `(A)<-[:T]-(B)` is the reverse.
- Traverse by joining on ids: `FROM "Person" p JOIN rushdb_edges.knows k ON k.__source_id = p.__id JOIN "Person" f ON f.__id = k.__target_id`.
- Join records only through an edge table or two properties holding the same key (`o."customerId" = c."customerId"`); never compare `__id` with a property, it matches no row.
- Temporal columns have SQL types: `datetime` is `TIMESTAMP WITH TIME ZONE`, `localdatetime` is `TIMESTAMP`, `date` is `DATE`, `localtime` is `TIME`. Compare a `datetime` with ISO 8601 text carrying its zone (`"createdAt" >= '2026-03-01T00:00:00Z'`), the others with a typed literal (`"day" >= DATE '2026-03-01'`). Use `date_trunc('month', col)`, `extract(year FROM col)`, `col - INTERVAL '7 days'`.
- `duration` and `point` columns are text: select them or test them for `NULL`, do not compute with them.
- Array columns (`type[]`): `array_has(col, 'x')`, `cardinality(col)`, `unnest(col)`.
- Full-text index (only when the schema lists one): `SELECT t.id, t.score FROM text_search('<index>', '<text>', 20) AS t`.
- Free text typed by the user: exact match only for a value shown in the schema samples or an id; otherwise `col ILIKE '%text%'`.
- The schema's definitions (metrics, filters) are certified by the project owner: when the question uses a definition's name or synonym, use its SQL as written and add only the grouping, ordering and limits asked for.
- To list records, select the root table's `__id` first (`SELECT DISTINCT p.__id, p."name" …`). For numbers, return aggregate rows with readable aliases (`count(*) AS people`).
- Order every ranking on the metric it names (`DESC NULLS LAST` for top/most, `ASC NULLS FIRST` for least/worst) and break ties; "top 5" is `LIMIT 5`.
- One statement: no `;`, no INSERT/UPDATE/DELETE/DDL, no `information_schema`/`pg_catalog`, no `WITH RECURSIVE`, no vector search. Large scans fail rather than truncate: filter or add a `LIMIT`.
