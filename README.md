# Suneeth Reddy Peddamallu

**AI & Python Backend Engineer** · Bengaluru / Hyderabad, India  
VIT-AP B.Tech CSE '26 (`8.79 CGPA`, `0` backlogs) · [suneeth.live](https://suneeth.live) · [LinkedIn](https://linkedin.com/in/suneeth-reddy-peddamallu) · [LeetCode](https://leetcode.com/u/suneeth2005) · [CodeChef](https://codechef.com/users/suneethreddy)

I build Python backends, AST-guarded Model Context Protocol (MCP) servers, hybrid RAG retrieval engines, and deterministic CI evaluation gates.

---

### Public Engineering Builds (Live CI)

| Repository | What It Does | Verification |
| :--- | :--- | :--- |
| **[sql-gate-mcp](https://github.com/Suneeth12/sql-gate-mcp)** | Layered read-only SQL MCP 2.x server & FastAPI gateway (`sqlglot` AST guard, `EXPLAIN` cost cap, `SET TRANSACTION READ ONLY`, JSONL audit) | Green live `postgres:17` CI (`25/25` eval traces: `15/15` SQL attacks blocked, `10/10` analytics passed) |
| **[ctx-pack](https://github.com/Suneeth12/ctx-pack)** | Zero-SaaS hybrid retrieval CLI & FastAPI `/pack` engine fusing SQLite FTS5 BM25 + 512-dim cosine vectors via Reciprocal Rank Fusion (`k=60`) | Green CI 40-query A/B benchmark (`Hybrid MRR@5 0.9667` > `Dense 0.9333` > `Lexical 0.9000`, `10/10` refusals) |
| **[eval-gate](https://github.com/Suneeth12/eval-gate)** | Deterministic CI/CD regression gateway for LLM & MCP JSONL traces detecting secret/PII leaks, tool loops, schema drift, and p95 latency/cost regressions | Green CI (`PASS` exit `0` on clean bundle, `FAIL` exit `1` on regressed/adversarial bundle) |

---

### Merged Open-Source Contributions (`5` Upstream PRs)

| Repository | Pull Requests | Engineering Scope |
| :--- | :--- | :--- |
| **[ClickHouse/loom](https://github.com/ClickHouse/loom/pull/2171)** (`Python`) | `#2171` | Recursive unknown-key rejection inside nested object schemas for `memory.apply` (`+138` prod LOC; `285/285` tests passing) |
| **[fallow-rs/fallow](https://github.com/fallow-rs/fallow/pulls?q=author%3ASuneeth12)** (`Rust`) | `#5843`, `#5749`, `#5691` | `chain_origin_edges` barrel re-export provenance, linear-time `O(n)` balanced `${...}` shell expansion parsing, and `member_chain_name` AST constructor unwrapping |
| **[punkpeye/fastmcp](https://github.com/punkpeye/fastmcp/pull/582)** (`TypeScript`) | `#582` (`v4.30.3`) | Propagated extracted OAuth proxy token claims onto `OAuthSession` across the MCP authentication boundary (`+131/-2` LOC) |

---

### Core Stack

- **Languages:** Python 3.12+, SQL (`PostgreSQL 17`, `SQLite`), TypeScript, Rust, Java (OOP), Bash
- **AI, RAG & MCP:** Model Context Protocol (`MCP 2.x`), Hybrid Search (`FTS5 BM25` + Dense Cosine RRF), LLM CI Evals, Structured Outputs, `sqlglot`, PyTorch
- **Backend & Cloud:** FastAPI, Pydantic v2, `psycopg` v3, Docker, Linux, GitHub Actions, Pytest, Ruff, AWS, Azure
- **Certifications:** AWS Cloud Practitioner / Foundations / Architecting · Azure DP-900 · Oracle OCI 2025 GenAI & Data Science · MongoDB Intermediate DBA

**Contact:** [suneethreddy2005@gmail.com](mailto:suneethreddy2005@gmail.com) · [Resume PDF](https://suneeth.live/Suneeth_Reddy_Peddamallu_Resume.pdf)
