<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img alt="Suneeth Reddy Peddamallu — AI & Python Backend Engineer" src="./assets/header-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://suneeth.live"><strong>suneeth.live</strong></a> &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/suneeth-reddy-peddamallu">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/u/suneeth2005">LeetCode</a> &nbsp;·&nbsp;
  <a href="https://codechef.com/users/suneethreddy">CodeChef</a> &nbsp;·&nbsp;
  <a href="mailto:suneethreddy2005@gmail.com">suneethreddy2005@gmail.com</a>
</p>

---

Final-year B.Tech CSE student at **VIT-AP (`8.79 / 10`)**, based in **Bengaluru / Hyderabad, India**, focused on **Python backend engineering, PostgreSQL safety boundaries, Model Context Protocol (MCP) tooling, and deterministic CI evaluation**.

### Engineering Build & Learning Lab

- [**`sql-gate-mcp`**](https://github.com/Suneeth12/sql-gate-mcp) *(Python 3.12 · MCP 2.x · FastAPI · PostgreSQL 17 CI)* — Hands-on systems build and learning lab enforcing defense-in-depth read-only SQL execution for LLM agents: Pydantic v2 `extra="forbid"`, recursive `sqlglot` AST guards (blocking writable CTEs, `COPY`, `DO $$`, `pg_sleep`, `CROSS JOIN`), `EXPLAIN (FORMAT JSON)` cost ceilings, `SET TRANSACTION READ ONLY` + `statement_timeout`, immutable JSONL audit logs, and a **25/25 adversarial + analytics CI eval suite**.

### Selected Open-Source Contributions (Merged Upstream)

| Repository | Pull Requests | Scope & Engineering Change |
| :--- | :--- | :--- |
| [**`ClickHouse/loom`**](https://github.com/ClickHouse/loom/pull/2171) | `#2171` *(Python)* | Recursive unknown-key rejection for nested object schemas in `memory.apply` (`285/285` tests passing). |
| [**`fallow-rs/fallow`**](https://github.com/fallow-rs/fallow/pulls?q=author%3ASuneeth12) | `#5843`, `#5749`, `#5691` *(Rust)* | Barrel re-export provenance (`chain_origin_edges`), linear-time `O(n)` balanced `${...}` shell parameter parsing, and chained constructor AST unwrapping (`new m.Widget().used()`). |
| [**`punkpeye/fastmcp`**](https://github.com/punkpeye/fastmcp/pull/582) | `#582` *(TypeScript · v4.30.3)* | Propagated verified OAuth proxy token claims onto `OAuthSession` for authenticated MCP tool handlers. |

### Core Stack

- **Languages:** Python, SQL (PostgreSQL / SQLite), TypeScript, Rust, Java, Bash
- **Backend & AI Systems:** FastAPI, Pydantic v2, `psycopg` v3, Model Context Protocol (MCP 2.x), `sqlglot`, Pytest, Deterministic CI Evals
- **Infrastructure & Cloud:** Docker, Linux, Git, GitHub Actions, AWS (Certified Cloud Practitioner / Architecting), Microsoft Azure (DP-900), Oracle OCI 2025 GenAI & Data Science, MongoDB DBA
