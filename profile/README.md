<div align="center">

# DB Desk

**A database client that stays out of your way.**

[dbdesk.app](https://dbdesk.app) · [Docs](https://dbdesk.app/docs/) · [Download](https://github.com/DBDesk/dbdesk-app/releases/latest) · [Security](https://dbdesk.app/security/)

</div>

DB Desk is a desktop SQL client for people who already know what they want to type. One Rust engine, one
binary — no Electron, no Python runtime in the bundle, nothing else in the path between you and your database.

### What it does

- **Twenty engines in one window.** PostgreSQL, MySQL/MariaDB, SQL Server, CockroachDB, Redshift, Greenplum,
  SingleStore, ClickHouse, SQLite, DuckDB, libSQL, MongoDB, Redis/Valkey, Elasticsearch, InfluxDB 3, Cassandra
  and ScyllaDB, Oracle, HTTP gateways and MCP servers.
- **Read-only until you say otherwise.** Writes are a per-connection switch, and production writes are written to
  an audit log and can notify you.
- **Your credentials stay on your disk.** They are sealed with a key on the device and never sent anywhere. The AI
  helper is given SQL and schema only — never rows, never passwords.
- **Come across from TablePlus** in one step, groups and SSH details included.
- **Agents welcome.** A loopback MCP server lets Claude Desktop, Cursor or any MCP client drive the app.
- **[CLI](https://dbdesk.app/docs/cli.html) included** — the same engine, without a window, for scripts.

### Install

Builds for macOS (Apple silicon and Intel), Windows and Linux are published on the
[releases page](https://github.com/DBDesk/dbdesk-app/releases/latest). Every release is built and attested in
CI, and the app updates itself from that page with a signature it verifies.

The macOS build is **ad-hoc signed, not notarised** — the Apple Developer identity is not in the repository's
CI secrets — so macOS asks you to confirm once: right-click the app → **Open**, or clear the quarantine flag.
Windows SmartScreen may ask the same. See [install notes](https://dbdesk.app/docs/getting-started.html).

### Open source

MIT licensed. The source, the docs and the release pipeline all live in
[`dbdesk-app`](https://github.com/DBDesk/dbdesk-app). Found a security issue? Please use the
[private advisory form](https://github.com/DBDesk/dbdesk-app/security/advisories/new) instead of a public issue.
