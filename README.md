# route-telemetry-agent

An AI agent that answers questions, in Portuguese, about the telemetry sessions of **Fórmula Route UFSCar**. It queries a PostgreSQL database (Supabase) with **read-only SQL** and searches the KPI documentation (RAG). The LLM decides which tool to call (tool calling, ReAct loop).

> **Status: planning.** The scope is defined in [`CONTRATO.md`](CONTRATO.md) (in Portuguese). No code has been written yet, so nothing below should be read as already working.

## Why

The team's data pipeline, [Route-Telemetry-Converter](https://github.com/DaniloSelliJunior/Route-Telemetry-Converter), turns binary datalogger files into KPIs per session. Comparing sessions still means opening reports by hand. The goal is to ask in plain language and get numbers back from the database instead.

Questions the MVP should answer:

- Which session had the highest top speed?
- Compare the braking of session A with session B.
- In which sessions did the engine temperature go over the limit, and for how long?
- What does the KPI `Sobreposicao_Freio_Acelerador_Pct` mean, and which threshold does it use?
- Which sessions had quality warnings in the log?

## Planned architecture

```
.bin ──► Route-Telemetry-Converter (unchanged) ──► ingest/ (this repo)
                                                      │  one transaction per file
                                                      ▼
                                            PostgreSQL (Supabase, free tier)
                                                      ▲  role agent_reader (SELECT only)
question ──► agent (LangChain + Gemini) ──┬──► executar_sql ─┘
                                          ├──► descrever_banco
                                          └──► buscar_documentacao ──► local vector index
                                                                       (KPI glossary)
```

Main decisions:

- **The converter stays unchanged.** All database writes live in this repo and use the converter's public API.
- **The agent only reads.** It connects with a PostgreSQL role that has `SELECT` only, a read-only default transaction and a 5 s statement timeout, so the protection holds in the database and not only in the code.
- **Numbers come from SQL, definitions come from RAG.** Values are never produced by the LLM itself.
- **Zero cost:** Supabase free tier and the Gemini free API tier.

## Planned MVP

| Part | What it will do |
|---|---|
| `db/` | Schema with `sessions`, `kpis`, `kpi_catalog`, `channel_stats` and `quality_warnings`, plus the read-only role |
| `ingest/` | Loads `.bin` logs through the converter; one transaction per file, idempotent by file hash |
| `scripts/` | Synthetic demo sessions with real variation between them (no real team data on GitHub) and the KPI glossary generator |
| `agent/` | Three tools (`descrever_banco`, `executar_sql`, `buscar_documentacao`), SQL guard, and a CLI with a `--verbose` mode that shows each step |
| `tests/`, `evals/` | pytest on CI (SQL guard, ingestion, tools) and 15 questions with known answers to measure the agent's accuracy |

Not in the MVP: raw sample-by-sample data in the database, a web interface, cloud hosting, writes by the agent, and any change to the converter.

## Milestones

| | Milestone | Status |
|---|---|---|
| M0 | Environment | not started |
| M1 | Database schema and read-only role | not started |
| M2 | Demo data and ingestion | not started |
| M3 | Agent tools with SQL guard | not started |
| M4 | Agent and CLI | not started |
| M5 | RAG over the KPI glossary | not started |
| M6 | Evaluation and CI | not started |
| M7 | Documentation | not started |

The status column is updated as each milestone meets its acceptance criteria from the contract.

## Tech

Python 3.10+, LangChain, Gemini (`langchain-google-genai`), PostgreSQL on Supabase, `psycopg` 3, a local vector index (FAISS or Chroma), pytest and GitHub Actions.

## License

MIT. The converter is GPL-3.0 and is imported at runtime, not copied; see the risks section of the contract.
