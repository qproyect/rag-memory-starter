# AGENTS.md — rag-memory-starter

Context for AI coding agents (Claude, Antigravity, Codex, Jules) and for humans.
Keep it short and current: update it whenever a command or convention changes.

## What this is

A small RAG memory microservice: Node.js 20, TypeScript (strict), Fastify, PostgreSQL 16
with pgvector. It stores notes, retrieves them with hybrid search (full-text plus vector,
fused with Reciprocal Rank Fusion) and answers with schema-validated JSON and citations.
It runs with no API keys by default, using a deterministic mock provider.

## Layout

- `src/providers/` — `LLMProvider` interface, `MockProvider`, `OllamaProvider`,
  `OpenAIProvider` (OpenAI-compatible HTTP) and `FailoverProvider` (ordered fallback
  with timeouts).
- `src/services/` — `memory.ts` (storage and hybrid retrieval), `rrf.ts` (rank fusion),
  `answer.ts` (prompt, Zod validation, one error-feedback retry).
- `src/routes/api.ts`, `src/app.ts`, `src/index.ts` — HTTP layer.
- `src/db/` — client, migrations, seed.
- `src/evals/` and `evals/` — evaluation suite, golden datasets, committed baseline and
  CI thresholds. See `evals/README.md`.
- `test/` — Vitest tests.

## Commands

```bash
npm ci
npm run lint
npm run format          # Prettier check
npm run build           # tsc typecheck
npm test                # Vitest; no database needed (the pool is mocked)
npm run eval            # evaluation suite; needs Postgres via DATABASE_URL (see Evals)
npm run eval -- --ci    # same, but exits 1 if a metric drops below evals/thresholds.json
docker compose up --build
```

CI runs lint, format check, build, tests and `eval --ci` against a pgvector service.

## Conventions

- TypeScript strict, ESM with NodeNext: relative imports need the `.js` extension.
- Tests and evals must not call the network. Use `MockProvider` or test doubles.
- Model output is untrusted: it is parsed and validated with Zod before use, and cited
  ids are checked against the retrieved context.

## Evals: rules

- The eval runner truncates the `memories` table. It refuses to run unless the database
  name ends in `_eval` or `_test`, or `--allow-truncate` is passed. Never point it at real
  data.
- `evals/thresholds.json` holds regression guards (baseline minus a margin), not quality
  claims. If a change moves a metric on purpose, rerun the suite and update
  `evals/BASELINE.md` and the thresholds in the same commit, explaining why.
- Baseline numbers come from the mock embedder (a lexical approximation), so paraphrase
  retrieval is understated. Report real-embedding results separately (Ollama or OpenAI).

## Known gaps

- No LLM-as-judge faithfulness metric, tracing or latency metrics yet (listed as future
  work in `evals/README.md`).
- Text search uses `plainto_tsquery`, which ANDs all terms.
