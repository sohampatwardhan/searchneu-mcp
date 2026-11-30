---
inclusion: always
---

# Structure

```
src/
  index.ts          # stdio entry
  server.ts         # tool registration and descriptions
  config.ts
  cache.ts          # TTL and in-flight dedupe
  http.ts           # User-Agent, limiter, errors
  terms.ts
  requisites.ts     # AND/OR render
  schedule.ts       # clock times, day filter, clashes
  searchneu.ts      # catalog client and dump search
  banner.ts         # session, fragments, HTML parse
test/
  fixtures/         # small captured JSON and HTML, no emails
  *.test.ts
.kiro/specs/searchneu-mcp/{requirements,design,tasks}.md
.kiro/steering/{product,tech,structure}.md
.github/workflows/ci.yml
.github/workflows/release.yml
README.md
RELEASING.md
```

Keep modules flat. Put a new helper next to its caller unless a second caller needs it. Tool handlers stay in `server.ts` and call `searchneu.ts` / `banner.ts`.

Name tools in snake_case. Do not add a tool the spec does not list. Do not request `/api/catalog/terms/:term`.

Fixtures are trimmed API responses, not upstream source. Prefer a fixture over a live call. A live call is only for refreshing a fixture by hand, and Banner faculty fixtures must have `emailAddress` removed before commit.
