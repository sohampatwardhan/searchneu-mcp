# Design

## Overview

A small stdio MCP server. SearchNEU is the catalog: terms, keyword search over the per-term dump, course detail, and sections. Banner is optional and on demand: one cookie session per term, then the per-CRN fragment endpoints parsed into JSON.

Nothing refreshes the dump in the background. Cache is in memory, lazy on read. Tests inject a fixture fetch and never open a socket.

Observed SearchNEU shapes (Spring 2027, composite `2027301`):

- `GET /api/catalog/terms` → `{ neu, cps, law }`, each item `{ id, term, part, name }`. Parts are not always a single digit (`2A`, `2B`). The same name can exist in more than one college (`Fall 2025`).
- `GET /api/catalog/courses/all?term=` → array of summaries: `id`, `name`, `courseNumber`, `faculty[]`, `subjectCode`, `minCredits`, `maxCredits`, `nupaths[]` (short codes), `nupathNames[]`, `prereqs`, `coreqs`, `postreqs`, `totalSections`, `sectionsWithSeats` (string), `campus[]`, `classType[]`, `honors`, `score`. There are no meeting times in the dump. Online is a campus value, `Online`, not a class type.
- `GET /api/catalog/courses/:id` and `GET /api/catalog/courses?term&subject&courseNumber` → one course: the summary fields plus `subject` (numeric id), `register`, `description`, `updatedAt`. A miss is HTTP 404 `{ "error": "..." }`. Six-digit terms are rejected; the composite is required.
- `GET /api/catalog/courses/:id/sections` → `{ id, crn, faculty, campus, honors, classType, seatRemaining, seatCapacity, waitlistCapacity, waitlistRemaining, meetingTimes: [{ days, startTime, endTime, room }] }`. `days` is `Date#getDay` (0–6). `startTime` `950` means 09:50. An online section can have `meetingTimes: []`.
- `GET /api/catalog/subjects` → `{ id, code, name }[]`.
- `GET /api/catalog/campuses` → `{ id, name, code, group }[]`.
- `GET /api/catalog/nupaths` → `{ id, short, code, name }[]`.

`GET /api/catalog/terms/:term` is not called.

Observed Banner shapes (term `202730`, a handful of requests):

- `GET courseSearch/getTerms?searchTerm=&offset=1&max=` → `{ code, description }[]`.
- `POST term/search?mode=search` form `term=202730` → `{ fwdURL }`. This must happen on the cookie jar before search.
- `GET courseSearch/get_subject?searchTerm=&term=&offset=1&max=&uniqueSessionId=` → `{ code, description }[]`. `offset` is 1-based.
- `GET searchResults/searchResults` with `txt_subject`, `txt_courseNumber`, `txt_term`, empty date pickers, `uniqueSessionId`, `pageOffset` (0-based), `pageMaxSize`, `sortColumn=subjectDescription`, `sortDirection=asc` → `{ success, totalCount, data }`. A section includes CRN, seats, waitlist, meetings, instructional method, and attributes. Faculty on this payload can be empty even when the meeting-times call has a name.
- `POST searchResults/getEnrollmentInfo` form `term` + `courseReferenceNumber` → HTML. Seats are `<span class="status-bold">Label:</span>` values (`Enrollment Actual`, `Enrollment Maximum`, `Enrollment Seats Available`, `Waitlist Capacity`, `Waitlist Actual`, `Waitlist Seats Available`).
- `POST searchResults/getClassDetails` and `getCourseDescription` → the same label/value HTML, or a prose section.
- `POST searchResults/getSectionPrerequisites` → an HTML table (`And/Or`, `Subject`, `Course Number`, `Grade`, …).
- `POST searchResults/getFacultyMeetingTimes` → JSON `{ fmt: [{ faculty: [{ displayName, emailAddress, primaryIndicator }], meetingTime }] }`. Drop `emailAddress` unless the tool argument asks for it. Drop Banner `class` (Java class name) keys from anything returned.

The other listed fragment endpoints use the same POST body. The parser is generic: JSON passes through (with email and `class` handling); HTML becomes label/value fields and tables. `get_section_details` is the only caller, and it is serialized and cached.

## Architecture

```mermaid
flowchart LR
  agent[MCP client] --> tools[Tool handlers]
  tools --> terms[Term resolver]
  tools --> search[Dump search]
  tools --> schedule[Day, time, clashes]
  terms --> sneu[SearchNEU client]
  search --> sneu
  tools --> banner[Banner client]
  sneu --> http[Cached fetch]
  banner --> http
  http --> limiter[Concurrency and interval]
  limiter --> upstream[SearchNEU or Banner]
```

Startup builds a config, one cache, two limiters (SearchNEU concurrency default 2; Banner concurrency 1), and the MCP server, then connects `StdioServerTransport`. Logs, if any, go to stderr.

`courses/all` is fetched only when a tool needs that term and the cache missed. There is no `setInterval` and no startup prefetch.

## Components and Interfaces

### Config

Environment, with defaults:

| Variable | Default | Rule |
| --- | --- | --- |
| `SEARCHNEU_BASE_URL` | `https://searchneu.com` | No trailing slash required |
| `BANNER_BASE_URL` | `https://nubanner.neu.edu/StudentRegistrationSsb/ssb` | |
| `BANNER_ENABLED` | `true` | `false` / `0` disables Banner tools |
| `SEARCHNEU_DUMP_TTL_SECONDS` | `600` | Clamped to 300–900 |
| `SEARCHNEU_REFERENCE_TTL_SECONDS` | `21600` | Positive integer, hours-scale |
| `SEARCHNEU_SECTIONS_TTL_SECONDS` | `180` | Clamped to 120–180 |
| `SEARCHNEU_MAX_CONCURRENCY` | `2` | At least 1 |
| `SEARCHNEU_MIN_INTERVAL_MS` | `100` | |
| `BANNER_MIN_INTERVAL_MS` | `300` | Serial Banner calls wait this long between starts |
| `BANNER_SESSION_TTL_SECONDS` | `1800` | Then the next call POSTs the term again |
| `SEARCHNEU_SCHEDULE_FILTER_CAP` | `20` | Max courses whose sections a day/time filter may load |
| `SEARCHNEU_USER_AGENT` | `searchneu-mcp/<version> (+https://github.com/sohampatwardhan/searchneu-mcp; unofficial read-only client)` | Sent on every upstream request |

### Cache and HTTP

`cache.getOrLoad(key, ttlMs, loader)` stores `{ value, expiresAt }`. A second caller for the same key awaits the in-flight promise. Expired entries load again on the next read. The loader goes through the limiter. The User-Agent is set on every request. Non-2xx becomes an error carrying status and body text. Query strings are built by the clients, not by string-pasting user text into a path that could hit `/terms/:term`.

### Term resolver

`resolveTerm(input, college?)` returns `{ term, part, composite, name?, college? }` or `{ ambiguous: [{ college, term, part, composite, name }] }` or `{ error }`.

- `^(\d{6})(.*)$`: empty remainder means part `1`. Composite is `term + part`.
- Otherwise match `name` case-insensitively against the cached terms list. Optional `college` restricts the group.
- Banner calls use `term`. SearchNEU course calls use `composite`.

### Search

Index each dump row in MiniSearch. Store the combined text `CS 3000` and `CS3000` so both queries hit. Fields: name, subject code, course number, faculty, NUpath names, campus, class type.

Filter after search (or instead of search, when there is no keyword):

- subject and course number: case-insensitive exact
- nupath: short code or name
- campus: case-insensitive equality, so `online` matches campus `Online`
- honors: the dump boolean
- hasSeats: `Number(sectionsWithSeats) > 0`

`query` preprocessing: pull out one leading course code (`^[A-Za-z]{2,4}\s*\d{3,4}[A-Za-z]?$` or embedded), and the word `online`. Explicit arguments win over tokens parsed from `query`.

Pagination happens after filtering. Default `limit` 10, max 25. Compact row: id, subject, courseNumber, name, credits (`4` or `3-4`), nupaths (names), campus, honors, faculty, sectionsWithSeats, totalSections, prereqs (rendered), term composite. Include `matchingSections` only when a day or time filter ran.

Day/time path: if `days`, `startTime`, or `endTime` is set and the filtered count is above the cap, return a tool error with the count. Otherwise load sections (cached) for those course ids and keep courses with at least one matching section. A section matches days when any meeting lists one of those weekdays. It matches a time window when every meeting that has a clock time lies inside `[startTime, endTime]` (missing bound is open). Empty `meetingTimes` fails the filter.

### Schedule

Parse `950`, `0950`, `09:50`, `9:50am` to minutes from midnight. Weekday names accept `mon`, `monday`, `th`, `thu`, `thurs`, and the SearchNEU integers.

Two meetings clash when they share a weekday and `startA < endB && startB < endA`. Equal endpoints do not clash. No times means no clash.

### Banner session

Per six-digit term: a cookie jar and the time of the last successful `POST term/search?mode=search`. `get_section_details` checks `getTerms` (reference cache) first. It then ensures the session and posts the fourteen fragment endpoints in order, one at a time. `uniqueSessionId` is a stable per-process token, not a secret. The assembled JSON is cached under `banner-section:{term}:{crn}:{emails?}`.

`list_subjects` with `source:"banner"` pages `get_subject` (`offset` starts at 1, `max` 500) until a short page, using the same session.

### Tools

| Tool | Role | Typical next step |
| --- | --- | --- |
| `list_terms` | Semesters by college, with composite codes | `search_courses` |
| `list_subjects` | Subject codes. Banner source is opt-in and needs a term | Put `subject` on `search_courses` |
| `list_nupaths` | NUpath short codes and names | Put `nupath` on `search_courses` |
| `search_courses` | Default discovery over the SearchNEU dump | `get_course` or `get_sections` |
| `get_course` | Description and requisite tree | `get_sections` |
| `get_sections` | CRN, seats, waitlist, meetings, room. Optional `crn` | `compare_sections` or `get_section_details` |
| `compare_courses` | 2–6 courses, summaries plus sections | `compare_sections` for a chosen set of CRNs |
| `compare_sections` | 2–8 CRNs and pairwise clashes | `get_section_details` for a final CRN |
| `get_section_details` | Live Banner fragments for one CRN. Emails off unless asked | Stop, or compare another CRN |

Descriptions are written for an agent: what the argument means in student language (`Spring 2027`, `CS 3000`), which source answers it, and what not to call (do not use Banner to scan the catalog).

Results are JSON text content. Failures use `isError: true` and a short message.

### Prerequisite rendering

A leaf `{ subject, courseNumber }` becomes `CS 2100`. `{ type: "and"|"or", items }` joins children with `AND` / `OR` and parentheses when mixed. `{}` or a missing value becomes `None`.

## Data Models

```ts
type College = "neu" | "cps" | "law";

type TermInfo = {
  id: number;
  term: string;       // 6 digits
  part: string;
  composite: string;  // term + part
  name: string;
  college: College;
};

type DumpCourse = {
  id: number;
  name: string;
  courseNumber: string;
  faculty: string[];
  subjectCode: string;
  minCredits: string;
  maxCredits: string;
  nupaths: string[];
  nupathNames: string[];
  prereqs: Requisite;
  coreqs: Requisite;
  postreqs: Requisite;
  totalSections: number;
  sectionsWithSeats: string;
  campus: string[];
  classType: string[];
  honors: boolean;
};

type Requisite =
  | { type: "and" | "or"; items: Requisite[] }
  | { subject: string; courseNumber: string }
  | Record<string, never>;

type Section = {
  id: number;
  crn: string;
  faculty: string;
  campus: string;
  honors: boolean;
  classType: string;
  seatRemaining: number;
  seatCapacity: number;
  waitlistCapacity: number;
  waitlistRemaining: number;
  meetingTimes: Array<{
    days: number[];
    startTime: number;
    endTime: number;
    room: { number: string; building: { name: string } } | null;
  }>;
};
```

Banner detail JSON (stable keys, omitted when the fragment is empty):

```ts
type SectionDetails = {
  term: string;
  crn: string;
  classDetails: Record<string, string>;
  description: string;
  enrollment: {
    enrollmentActual: number;
    enrollmentMaximum: number;
    seatsAvailable: number;
    waitlistCapacity: number;
    waitlistActual: number;
    waitlistSeatsAvailable: number;
  };
  meetings: Array<{
    beginTime: string | null;
    endTime: string | null;
    days: string[];
    building: string | null;
    room: string | null;
    campus: string | null;
    faculty: Array<{ displayName: string; primary: boolean; emailAddress?: string }>;
  }>;
  attributes: unknown;
  restrictions: unknown;
  prerequisites: unknown;
  corequisites: unknown;
  mutuallyExclusive: unknown;
  crossList: unknown;
  linkedSections: unknown;
  fees: unknown;
  bookstore: unknown;
  catalogDetails: unknown;
};
```

## Error Handling

- Unknown or ambiguous term: name the input and, when ambiguous, list `college`, composite, and name.
- SearchNEU 404: pass through `error`.
- Schedule filter over the cap: `NARROW_RESULTS` with the candidate count and the cap.
- Banner disabled: say Banner is off. Do not pretend SearchNEU seats are the Banner payload.
- Banner non-2xx or HTML that is not the expected fragment: include the endpoint name and status.
- Upstream network failure: one line, no host stack.
- Tool argument validation (Zod): the MCP layer reports the missing field.

The process stays up after a tool failure.

## Testing Strategy

Vitest. A fixture router implements `fetch` for `searchneu.com` and `nubanner.neu.edu` and throws on any other URL. CI has no network access to those hosts beyond that throw.

Fixtures, trimmed from live responses and checked in:

- `terms.json`, a few `subjects`, `campuses`, `nupaths`
- a handful of dump rows (CS 3000, an honors course, an online course, a NUpath course), not the 1.6 MB dump
- `course-27354.json` and `sections-27354.json`
- Banner: `getTerms` sample, `term/search` body, one `searchResults` section with emails absent, `get_subject` page, and the captured HTML for class details, description, enrollment, and a short prerequisite table. Faculty JSON is stored with `emailAddress` removed. One synthetic label/value fragment covers an endpoint that was not fetched live (fees), using the same `status-bold` pattern.

Cases:

- Composite, 6-digit default part, name, college filter, ambiguous name
- Search filters, `CS 3000`, `online`, pagination, schedule cap, day/time match
- Clash and back-to-back non-clash
- Section CRN filter and weekday/time formatting
- Banner session posts the term before any fragment; detail JSON omits email unless asked; disabled Banner
- In-flight dedupe and TTL via fake timers
- User-Agent present; no request path matches `/api/catalog/terms/`
- Source has no `setInterval`

`npm test` must pass with the network disabled for upstream hosts (fixture fetch only).
