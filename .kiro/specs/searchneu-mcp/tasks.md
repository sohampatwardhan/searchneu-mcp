# Implementation Plan

- [ ] 1. Scaffold the TypeScript package
  - Add `package.json` (`@sohampatwardhan/searchneu-mcp`, ESM, bin), `tsconfig.json`, ESLint, Vitest, and a `.gitignore` for `node_modules` and `dist`
  - Depend on `@modelcontextprotocol/sdk`, `zod`, and `minisearch`
  - Scripts: `lint`, `typecheck`, `test`, `build`
  - _Requirements: 1.1, 1.3, 13.2_

- [ ] 2. Config, cache, and polite HTTP
  - Read the environment table from the design, including TTL clamps
  - Implement TTL cache with in-flight dedupe and separate SearchNEU and Banner limiters
  - Send the descriptive User-Agent on every request and map non-2xx to errors
  - _Requirements: 3.3, 9.1, 9.2, 9.3, 9.4, 9.5, 9.6, 9.7, 12.2_

- [ ] 3. Term resolver
  - Parse composite and 6-digit terms, default part `1`, and resolve names from grouped `/api/catalog/terms`
  - Return every match when a name is ambiguous unless `college` narrows it
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 4.1, 4.2_

- [ ] 4. SearchNEU client
  - Call only the routes in Requirement 3, using the composite term for course routes
  - Save the small fixtures described in the design and cover them with the fixture fetch
  - _Requirements: 3.1, 3.2, 3.3, 6.1, 6.3, 7.1, 8.1, 8.3, 13.1_

- [ ] 5. Dump search and compact summaries
  - Index the cached dump and apply subject, number, NUpath, campus, honors, has-seats, and online filters
  - Accept `CS 3000` / `CS3000` and keyword text; paginate compact rows; render prerequisites
  - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7, 6.2_

- [ ] 6. Sections, day and time filters, and clashes
  - Normalize SearchNEU meetings to weekday names and clock times
  - Apply day and time filters under the schedule cap
  - Detect weekday overlaps in `compare_sections`, ignoring back-to-back meetings and empty meeting lists
  - _Requirements: 7.2, 7.3, 7.4, 11.1, 11.2, 11.3, 11.4, 11.5_

- [ ] 7. Banner session and section details
  - One cookie session per term; POST `term/search?mode=search` before `searchResults` or fragment calls
  - Validate the six-digit term with `getTerms`; page `get_subject` when `list_subjects` asks for Banner
  - Parse the fourteen fragment endpoints into the `SectionDetails` shape; omit instructor email unless requested
  - Store scrubbed fixtures only
  - _Requirements: 8.2, 8.4, 10.1, 10.2, 10.3, 10.4, 10.5, 10.6, 10.7, 10.8, 13.1, 13.3_

- [ ] 8. Register MCP tools
  - Register `list_terms`, `list_subjects`, `list_nupaths`, `search_courses`, `get_course`, `get_sections`, `compare_courses`, `compare_sections`, and `get_section_details` on stdio
  - Write descriptions that tell an agent the source, the natural inputs, and the next tool
  - Return tool failures as MCP errors
  - _Requirements: 1.1, 1.2, 12.1, 12.2_

- [ ] 9. Docs and release workflow
  - README: npx config, environment, tool reference, SearchNEU/Sandbox credit, unofficial notice, and the AGPL note that no upstream code is used
  - `RELEASING.md` and `.github/workflows/release.yml`: publish with npm trusted publishing when a GitHub Release is tagged `v<version>`
  - Keep release steps out of the README
  - _Requirements: 1.3, 13.2_
