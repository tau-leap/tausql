# TauSQL

English | [日本語](README.ja.md)

A fast, local-first desktop GUI for **DuckDB**. Drag and drop CSV, TSV, Parquet, JSON, or Excel files into a local DuckDB database, analyze them with SQL, visualize results, and share the same local database with Python, DuckDB CLI, or AI coding agents.

- **Website:** https://tauleap.com/product/tausql/
- **Download:** [GitHub Releases](https://github.com/tau-leap/tausql/releases/latest)
- **Tutorial (Japanese):** https://tauleap.com/product/tausql/ja/tutorial/
- **Demo Video (Japanese narration):** https://youtu.be/vQSogDeNN4w
- **Support:** support@tauleap.com

---

## Why TauSQL?

- **Local-first & private:** No account, no sign-in, no telemetry. Your data stays in a local DuckDB file on your machine.
- **Built on DuckDB:** Analyze millions of rows directly on your desktop without setting up a database server.
- **End-to-end workflow:** Import files, run SQL, inspect summary statistics and charts, export results, and connect from external tools in one app.

---

## Supported Platforms & Download

Download the latest installer from [Releases](https://github.com/tau-leap/tausql/releases/latest) or the [official website](https://tauleap.com/product/tausql/).

| Platform | Architecture | Package |
| --- | --- | --- |
| **macOS** | Apple Silicon (`aarch64`) | `.dmg` |
| **Windows** | x64 | NSIS installer (`.exe`) |
| **Linux** | x86_64 | `.deb` / `.AppImage` / `.rpm` |

- **Auto-update feed:** [`latest.json`](https://github.com/tau-leap/tausql/releases/latest/download/latest.json)

---

## Key Features

### Data Import
- **Local files:** Drag and drop or pick CSV, TSV, Parquet (`.parquet`, `.pq`), JSON, JSONL / NDJSON, Excel (`.xlsx`, `.xls`), and gzip-compressed files (`.csv.gz`, `.tsv.gz`, `.json.gz`, `.jsonl.gz`, `.ndjson.gz`).
- **Preview & schema detection:** Inspect detected columns, headers, and inferred types before importing. Create a new table, append to an existing table (with automatic `ADD COLUMN` confirmation for new columns), or merge 11+ CSV/TSV files into a single table *(Pro)*.
- **URL & Cloud storage:** Import directly from HTTP(S) URLs, or from Amazon S3 (`s3://`) and Google Cloud Storage (`gs://`) *(Pro)*.
- **OS integration:** Open CSV, TSV, Parquet, JSON, Excel, `.duckdb`, or `.sql` files directly from Finder / Explorer / file manager.

### SQL Editor & Exploration
- **Multi-statement execution:** Run semicolon-separated SQL statements and inspect each result in its own tab.
- **Productivity tools:** Table/column autocomplete, SQL formatting (`Shift+Alt+F` / `⇧⌥F`), `EXPLAIN` query plans, query cancellation (`Cmd+.` / `Ctrl+.`), and opening `.sql` files directly in the editor.
- **History:** Browse and re-run past queries in **QueryHistory** (with favorites and naming) and inspect per-table import history in **File**.

### Result View, Charts & Export
- **Result grid:** High-speed virtual-scrolling table with column filtering, sorting, and one-click copy as TSV or GFM Markdown table.
- **Stats & Charts:** Switch between **Table**, **Stats** (`SUMMARIZE` column profile *(Pro)*), and **Chart** (bar / line charts).
- **Export:** Save query results as CSV, TSV (custom encoding, newline, delimiter, quoting, all/selected rows), Excel (`.xlsx`), Parquet *(Pro)*, JSON *(Pro)*, NDJSON *(Pro)*, or save directly as a new DuckDB table *(Pro)*.

### Tables & Connections
- **Multi-source sidebar:** Work with the app-local DuckDB database, attach existing `.duckdb` files on disk, or connect to remote Quack / DuckLake servers.
- **Table management:** Inspect schemas, rename or drop tables, and alter column types *(Pro)* in the **Structure** view.

### CLI (`tausql`)
Import files from the terminal using the same pipeline as the GUI, or open `.sql` files directly in the TauSQL editor (configure `PATH` from **Settings → General**).

```bash
tausql import ./data.csv                 # Infer table name from filename
tausql import ./data.csv -t my_table     # Specify table name
tausql import ./more.csv -t my_table -a  # Append to existing table
tausql import './part*.csv' -t big       # Import multiple files via glob
tausql import ./query.sql                # Open in the GUI SQL editor
```

### External Tools & AI Integration (Local Quack Server & DuckDB UI)
- **Local Quack server (`quack:localhost`):** Start/stop from the bottom status bar to query your TauSQL tables (and attached `.duckdb` files) from **Python**, **DuckDB CLI**, or **AI coding agents** (Claude Code, Codex, etc.) while keeping data local.
- **Agent Skill included:** Ready-to-use Quack connection skill for AI agents is hosted in [`quack-connect/SKILL.md`](quack-connect/SKILL.md).
- **DuckDB UI:** Launch and open DuckDB's built-in local web UI (`http://localhost:4213`) directly from the status bar.

---

## Quick Start

1. Download and install TauSQL from [Releases](https://github.com/tau-leap/tausql/releases/latest).
2. Launch TauSQL (no sign-in required) and drag a CSV, Parquet, JSON, or Excel file onto the window.
3. Confirm the preview and click **Import** — your table is ready to query with SQL, inspect, chart, or export.

---

## Data Storage & Privacy

Imported tables are persisted in a local DuckDB file so your data remains available across restarts:

- **macOS:** `~/Library/Application Support/com.tauleap.tausql/main.duckdb`
- **Windows:** `%APPDATA%\com.tauleap.tausql\main.duckdb`
- **Linux:** `~/.local/share/com.tauleap.tausql/main.duckdb`

No user account is required and no usage analytics are collected.

---

## Pricing (Free & Pro)

TauSQL includes a **10-day full-featured free trial**. After the trial, core features remain free forever.

- **Pro plans:** **$2.99 / month**, **$24.99 / year**, or **$49.99 lifetime**
- **Pro features include:** S3 / GCS cloud import, merging 11+ CSV/TSV files, column statistics profile (`Stats`), Parquet / JSON / NDJSON export, saving query results as a new table, and column type alteration.

---

## About This Repository

This repository hosts the public README, release builds, and the [`quack-connect/SKILL.md`](quack-connect/SKILL.md) agent skill.

For questions, bug reports, or feedback, contact **support@tauleap.com**.
