<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Suneeth Reddy Peddamallu — AI & Python Backend Engineer" src="./assets/header-dark.svg" width="100%">
</picture>

<br/>

Building reliable **Python & Applied AI backend systems** — strict tool/schema boundaries, PostgreSQL (`pgvector`) retrieval, Model Context Protocol (MCP) servers, and deterministic CI evaluation harnesses. Final-year B.Tech CSE at **VIT-AP (`8.79 / 10`)**, based in **Bengaluru / Hyderabad, India**.

### Merged Upstream Open-Source Contributions

| Repository | Stack | Pull Request | Systems Engineering Change | Verification |
|---|---|---|---|---|
| **[ClickHouse/loom](https://github.com/ClickHouse/loom)** | Python | [#2171](https://github.com/ClickHouse/loom/pull/2171) | Enforced strict unknown-key rejection across nested objects in `memory.apply` schemas | `285/285` tests · Merged |
| **[fallow-rs/fallow](https://github.com/fallow-rs/fallow)** | Rust | [#5843](https://github.com/fallow-rs/fallow/pull/5843) | Added `chain_origin_edges` barrel re-export provenance tracking in module graph resolution | Full workspace suite · Merged |
| **[fallow-rs/fallow](https://github.com/fallow-rs/fallow)** | Rust | [#5749](https://github.com/fallow-rs/fallow/pull/5749) | Implemented linear-time $O(n)$ balanced `${...}` shell parameter expansion parsing | Regression + unit suite · Merged |
| **[fallow-rs/fallow](https://github.com/fallow-rs/fallow)** | Rust | [#5691](https://github.com/fallow-rs/fallow/pull/5691) | Fixed `member_chain_name` AST unwrapping for `new m.Widget().used()` member extraction | Full AST test suite · Merged |
| **[punkpeye/fastmcp](https://github.com/punkpeye/fastmcp)** | TypeScript | [#582](https://github.com/punkpeye/fastmcp/pull/582) | Propagated extracted OAuth proxy token claims onto `OAuthSession` for MCP servers | Shipped in `v4.30.3` · Merged |

### Active Public Build Queue (2026)

- [**`sql-gate-mcp`**](https://github.com/Suneeth12/sql-gate-mcp) *(Shipped · Postgres 17 CI · 25/25 Evals)* — Read-only PostgreSQL + SQLite MCP server using `sqlglot` AST guards (`COPY`/`DO $$`/writable CTE blocking), `SET TRANSACTION READ ONLY`, `EXPLAIN (FORMAT JSON)` cost caps, FastAPI, and a 25-trace CI replay eval gate.
- **`ctx-pack`** *(planned next)* — Token-budgeted hybrid BM25 + `pgvector` HNSW Reciprocal Rank Fusion context compiler with exact `file:line` citations, insufficient-evidence refusal, and a 40-query offline A/B eval harness.
- **`trace-gate`** *(planned)* — Zero-dependency JSONL/SQLite agent trace replay, failure harvester, and GitHub Actions CI regression gate.

### Core Technical Stack

| Domain | Tools & Foundations |
|---|---|
| **Languages** | Python 3.12+, SQL (PostgreSQL / SQLite), TypeScript, Rust, Bash |
| **Backend & Data** | FastAPI, Pydantic v2, `psycopg` v3, `pgvector`, REST APIs, Pytest |
| **Applied AI & Evals** | Model Context Protocol (MCP), Tool-Calling & Schema Guards, Hybrid RAG, Deterministic CI Evals |
| **Infrastructure** | Docker, Linux, Git, GitHub Actions, AWS, Azure |

### Education, Certifications & Contact

- **Education:** B.Tech in Computer Science & Engineering, VIT-AP (2022–2026) — **CGPA `8.79 / 10.0`**
- **Certifications:** AWS Cloud Practitioner / Cloud Architecting · Microsoft Azure Data Fundamentals (`DP-900`) · Oracle OCI 2025 Generative AI Professional · MongoDB Intermediate DBA
- **Publication:** *Predicting Crop Yield Using Decision Trees*, ICISML Conference 2026
- **Links:** [suneeth.live](https://suneeth.live) · [LinkedIn](https://linkedin.com/in/suneeth-reddy-peddamallu) · [LeetCode](https://leetcode.com/u/suneeth2005) · `suneethreddy2005@gmail.com`
