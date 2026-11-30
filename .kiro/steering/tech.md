---
inclusion: always
---

# Tech

- TypeScript, Node 20 and 22, ESM. Package `@sohampatwardhan/searchneu-mcp`.
- MCP via `@modelcontextprotocol/sdk` and `StdioServerTransport`. Validate tool arguments with `zod`.
- Search the cached dump with `minisearch`. Do not add a database or a web framework.
- HTTP via `fetch`. In-memory TTL cache, in-flight dedupe, and a small concurrency/interval limiter. No `setInterval` and no dump prefetch.
- User-Agent includes `https://github.com/sohampatwardhan/searchneu-mcp`.
- Banner: one cookie jar per six-digit term, serial requests, `POST term/search?mode=search` before search or section fragments. Parse HTML fragments in-repo. Do not print instructor emails unless `includeInstructorEmail` is true.
- Tests: Vitest, fixture `fetch` only. CI (`.github/workflows/ci.yml`) runs lint, typecheck, test, and build on Node 20 and 22.
- Release: `.github/workflows/release.yml` on a published GitHub Release whose tag is `v<version>`, using npm trusted publishing (`id-token: write`, `npm publish --access public --provenance`). Steps live in `RELEASING.md`.
