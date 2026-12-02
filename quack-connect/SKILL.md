---
name: tausql-quack-connect
description: >-
  Connect to TauSQL's local DuckDB Quack server (quack:localhost) via the Quack
  protocol, attach as catalog tausql, list tables, and run local queries.
  Use when TauSQL Quack server is running, or the user asks to query TauSQL /
  local DuckDB over Quack.
---

# TauSQL Quack connection

When TauSQL is running a local DuckDB Quack server, access the database over the Quack protocol.

## Prerequisites

- TauSQL local Quack server is **running**
- The auth token changes on each start (or rotate). Ask the user for the **current token** from the TauSQL Quack UI and substitute it for `<TOKEN>`

## Connection details

| Item | Value |
|------|-------|
| URI | `quack:localhost` |
| Auth token | Provided by the user (changes on each start) |
| Catalog alias after ATTACH | `tausql` |

## Steps

1. Ensure the Quack extension is available in the DuckDB client (if needed: `INSTALL quack; LOAD quack;`).
2. Create a Quack secret:

```sql
CREATE SECRET tausql_quack (
  TYPE quack,
  TOKEN '<TOKEN>',
  SCOPE 'quack:localhost'
);
```

3. Attach:

```sql
ATTACH 'quack:localhost' AS tausql;
```

4. List tables:

```sql
SHOW ALL TABLES;
```

5. Query as needed (example):

```sql
SELECT * FROM tausql.main.<table_name> LIMIT 20;
```

On-device `.duckdb` files opened in TauSQL may appear as **additional catalogs** on the same server. Discover them with `SHOW ALL TABLES` and query with qualified names the same way.

## Constraints

- Keep queries and data local
- Do not send data to external services unless the user explicitly asks
