# Suneeth Reddy Peddamallu

**AI Engineer (Python)** · Bengaluru / Hyderabad, India  
VIT-AP B.Tech CSE '26 (`8.79 CGPA`) · [suneeth.live](https://suneeth.live) · [LinkedIn](https://linkedin.com/in/suneeth-reddy-peddamallu) · [LeetCode](https://leetcode.com/u/suneeth2005) · [CodeChef](https://codechef.com/users/suneethreddy)

I build Python tooling for AI systems: read-only SQL Model Context Protocol (MCP) servers, hybrid retrieval engines, and deterministic CI evaluation gates — and contribute to open-source projects across Python, Rust, and TypeScript.

---

### Public Engineering Builds (Live CI)

| Repository | What It Does | Verification |
| :--- | :--- | :--- |
| **[sql-gate-mcp](https://github.com/Suneeth12/sql-gate-mcp)** | Layered read-only SQL MCP 2.x server & FastAPI gateway (`sqlglot` AST guard, `EXPLAIN` cost cap, `SET TRANSACTION READ ONLY`, JSONL audit) | Live `postgres:17` CI · `23` pytest checks + `25/25` evals (`15/15` attacks blocked, `10/10` analytics passed) · `mypy --strict` & `pytest-cov` |
| **[ctx-pack](https://github.com/Suneeth12/ctx-pack)** | Offline hybrid retrieval CLI & FastAPI `/pack` engine fusing SQLite FTS5 BM25 with a pluggable `Embedder` protocol (hashed default + optional ONNX/Gemini) via RRF (`k=60`) | `25` tests (`91%` cov) · `mypy --strict` · 40-query A/B CI (`Hybrid MRR@5 0.9667` > `Dense 0.9333` > `Lexical 0.9000`, `10/10` refusals) |
| **[eval-gate](https://github.com/Suneeth12/eval-gate)** | Zero-SaaS CI/CD regression gate for AI traces detecting secrets/PII, tool loops, schema drift, latency spikes, SQLite `history`, and `sql-gate-mcp` audit ingestion | `13` tests (`96%` cov) · `mypy --strict` · 20-trace golden fixtures (`140ms -> 148ms` exit `0`, regressed bundle exit `1`) |

---

### Merged Open-Source Contributions (`6` Upstream PRs)

| Repository | Pull Requests | Engineering Scope |
| :--- | :--- | :--- |
| **[callstack/agent-device](https://github.com/callstack/agent-device/pull/5416)** (`TypeScript`) | `#5416` | Separated local cleanup admission from credentialed remote access for expired cloud bookings & classified absent vs. invalid remote state (`211/211` tests passing) |
| **[ClickHouse/loom](https://github.com/ClickHouse/loom/pull/2171)** (`Python`) | `#2171` | Recursive unknown-key rejection inside nested object schemas for `memory.apply` (`+138` prod LOC; `285/285` tests passing) |
| **[fallow-rs/fallow](https://github.com/fallow-rs/fallow/pulls?q=author%3ASuneeth12)** (`Rust`) | `#5843`, `#5749`, `#5691` | Barrel re-export provenance (`chain_origin_edges`), linear-time `O(n)` balanced `${...}` shell parameter parsing, and AST constructor unwrapping |
| **[punkpeye/fastmcp](https://github.com/punkpeye/fastmcp/pull/582)** (`TypeScript`) | `#582` (`v4.30.3`) | Propagated verified OAuth proxy token claims onto `OAuthSession` across the MCP authentication boundary (`+131/-2` LOC) |

---

### Core Stack

- **Languages:** Python 3.12+, SQL (`PostgreSQL 17`, `SQLite`), TypeScript, Rust, Java, Bash
- **AI, RAG & MCP:** Model Context Protocol (`MCP 2.x`), Hybrid Search (`FTS5 BM25` + Dense Cosine RRF), LLM CI Evals, Structured Outputs, `sqlglot`, PyTorch
- **Backend & Cloud:** FastAPI, Pydantic v2, `psycopg` v3, Docker, Linux, GitHub Actions, Pytest, Mypy, Ruff, AWS, Azure
- **Certifications:** AWS Cloud Practitioner / Foundations / Architecting · Azure DP-900 · Oracle OCI 2025 GenAI & Data Science · MongoDB Intermediate DBA

**Contact:** [suneethreddy2005@gmail.com](mailto:suneethreddy2005@gmail.com) · [Resume PDF](https://suneeth.live/Suneeth_Reddy_Peddamallu_Resume.pdf)
