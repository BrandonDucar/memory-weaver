# Architecture

Memory Weaver turns user-owned documents, repositories, conversations, and
exports into a portable knowledge weave with source provenance, relationship
threads, maintenance findings, and deterministic receipts. It is local-first:
no account, hosted database, or backend is required for the browser release.

```mermaid
flowchart LR
  A[User-owned sources] --> B[Ingestion + extraction]
  B --> C[Topic / relationship weave]
  C --> D[Maintenance checks: duplicate, stale, orphan, contradiction]
  D --> E[Portable exports + receipt ledger]
```

## Components

- `app/` — the web application (Next.js/React): ingestion, searchable
  source vault with provenance, weave views, and exports
  (`.weave.json`, `capsule.md`, `trapper.json`).
- `desktop/` — permissioned local companion with AES-256-GCM encrypted
  PGLite storage, a loopback-free local MCP server over stdio, the Memory
  Cartographer source catalog with approval cards, and deterministic
  Steward briefs.
- `worker/` — Cloudflare Worker surface for the hosted shell.
- `packages/fast-glob-compat/` — workspace compatibility package.
- `tests/` and `desktop/tests/` — app, engine, rendered-HTML, and desktop
  companion test suites.

## Verification

`npm test` builds and runs the app tests; `npm test --prefix desktop` runs
the companion tests. CI (`.github/workflows/ci.yml`) checks clean installs,
types, lint, both test suites, and dependency audits on push and pull
request.

## Privacy boundary

The browser release processes files in the browser and stores workspaces in
browser storage; credentials live in tab memory and go only to the endpoint
the user chooses. The desktop companion exposes only explicitly MCP-enabled
sources, represents secret-bearing files by metadata rather than content,
and cannot grant itself permission to ingest a source. It does not claim
zero-knowledge processing or hosted OAuth.
