<p align="center">
  <img alt="justusepostgres" src="assets/justusepostgres-symbol.svg" width="84">
</p>

<h1 align="center">justusepostgres</h1>

<p align="center">
  <strong>One database, fewer moving parts.</strong><br>
  Rust &amp; <code>pgrx</code> extensions that bring columnar analytics, in-memory caching, and event streaming directly into PostgreSQL.
</p>

---

## Projects

| Project | Workload | Overview | Stack |
| --- | --- | --- | --- |
| [**`pg_lamina`**](https://github.com/justusepostgres/pg_lamina) | Columnar OLAP | Converts PostgreSQL heap tables into transactional Parquet segments and runs vectorized analytical SQL directly from your PostgreSQL connection (PostgreSQL 17–19). | Rust, `pgrx`, Apache DataFusion, Arrow/Parquet |
| [**`pg_flaro`**](https://github.com/justusepostgres/pg_flaro) | In-Memory Cache *(experimental)* | Serves a Redis RESP2 command subset (strings, hashes, lists, sets, sorted sets, and experimental Cluster mode) from memory with asynchronous batched persistence to WAL-logged PostgreSQL tables. | Rust, `pgrx`, RESP2 TCP |
| [**`pg_broker`**](https://github.com/justusepostgres/pg_broker) | Event Streaming *(MVP)* | PostgreSQL-backed partitioned event log paired with a stateless Rust TCP gateway supporting a Kafka 0.11-era API subset, classic consumer groups, and transactional offset allocation. | Rust, `pgrx`, Kafka wire protocol |

---

## Design Principles

- **PostgreSQL as the system of record** — Every project stores durable state in ordinary, WAL-logged PostgreSQL tables—no separate storage engine, custom WAL, or unlogged shortcuts.
- **Standard operations & recovery** — Physical streaming replication, point-in-time recovery, `pg_dump`/`pg_restore`, and [CloudNativePG](https://cloudnative-pg.io/) failover work natively without extra clusters to operate.
- **Familiar SQL & wire protocols** — Meet existing clients where they are: vectorized analytical SQL inside PostgreSQL, Redis RESP2 over TCP, and Apache Kafka clients (`kafka-python`, `confluent-kafka`).
- **Measured, honest engineering** — Each repository publishes its exact scope, trade-offs, durability semantics, and reproducible benchmark/verification artifacts.

---

## Getting Started

Each project is self-contained with local build instructions, test suites, and CloudNativePG deployment manifests:

- **Columnar analytics:** [`pg_lamina` Quick Start &amp; Releases](https://github.com/justusepostgres/pg_lamina#quick-start) · [ClickBench results](https://github.com/justusepostgres/pg_lamina#clickbench-performance) · [CNPG guide](https://github.com/justusepostgres/pg_lamina/blob/main/infra/cnpg/README.md)
- **Redis-compatible cache:** [`pg_flaro` Architecture &amp; Setup](https://github.com/justusepostgres/pg_flaro#architecture-and-durability) · [Collection benchmarks](https://github.com/justusepostgres/pg_flaro/blob/main/docs/collection-performance-arm64.md) · [CNPG notes](https://github.com/justusepostgres/pg_flaro/blob/main/deploy/cnpg/README.md)
- **Kafka-compatible event log:** [`pg_broker` Architecture &amp; Setup](https://github.com/justusepostgres/pg_broker#architecture) · [Compatibility matrix](https://github.com/justusepostgres/pg_broker/blob/main/docs/compatibility.md) · [CNPG guide](https://github.com/justusepostgres/pg_broker/blob/main/deploy/cnpg/README.md)
