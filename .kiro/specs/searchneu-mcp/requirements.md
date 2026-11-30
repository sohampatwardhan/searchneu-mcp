# Requirements Document

## Introduction

`@sohampatwardhan/searchneu-mcp` is a read-only TypeScript MCP server on stdio. It helps a Northeastern student discover and compare courses by calling the public SearchNEU catalog API (`https://searchneu.com/api/catalog/*`). An optional Banner SSB source (`https://nubanner.neu.edu/StudentRegistrationSsb/ssb`) supplies live per-section detail. SearchNEU stays the default for search.

The upstream project sandboxnu/searchneu is AGPL. This server only calls the HTTP API. It does not copy upstream code, does not ship a Banner registration client, and does not crawl or poll. Tests run offline from saved fixtures.

## Requirements

### Requirement 1

**User Story:** As a student using an agent, I want a read-only catalog server, so that the agent can look up courses without writing to registration systems.

#### Acceptance Criteria

1. WHEN the package starts THEN the system SHALL expose an MCP server on stdio named `searchneu-mcp` and SHALL NOT open a network listener.
2. WHERE a tool is invoked the system SHALL only send HTTP GET or the Banner session POSTs described in these requirements, and SHALL NOT submit a registration, cart, or waitlist change.
3. WHERE the server is built the system SHALL depend on `@modelcontextprotocol/sdk` and SHALL NOT vendor or copy source from sandboxnu/searchneu.

### Requirement 2

**User Story:** As a student, I want to name a term the way I say it, so that I do not have to remember Banner codes.

#### Acceptance Criteria

1. WHEN a caller passes a composite term THEN the system SHALL treat the first six digits as the Banner term and the remainder as `partOfTerm` (for example `2027301` is term `202730`, part `1`, and `2026502A` is term `202650`, part `2A`).
2. WHEN a caller passes only six digits THEN the system SHALL default `partOfTerm` to `1` and SHALL use the composite form for SearchNEU.
3. WHEN a caller passes a term name such as `Spring 2027` THEN the system SHALL resolve it through `GET /api/catalog/terms`, whose body is grouped by `neu`, `cps`, and `law`.
4. IF a term name matches more than one college or part AND the caller did not set `college` THEN the system SHALL return the matches and SHALL NOT pick one.
5. IF `college` is set THEN the system SHALL resolve the name only inside that group.
6. WHEN the server calls SearchNEU for courses THEN the system SHALL send the composite term, and WHEN it calls Banner THEN the system SHALL send only the six-digit term.

### Requirement 3

**User Story:** As a maintainer, I want the server to call only the working catalog routes, so that lookups match the live API.

#### Acceptance Criteria

1. WHEN the server needs terms, the course dump, one course, sections, subjects, campuses, or NUpaths THEN the system SHALL call, respectively, `/api/catalog/terms`, `/api/catalog/courses/all?term=`, `/api/catalog/courses?term=&subject=&courseNumber=`, `/api/catalog/courses/:id`, `/api/catalog/courses/:id/sections`, `/api/catalog/subjects`, `/api/catalog/campuses`, and `/api/catalog/nupaths`.
2. WHEN the server runs THEN the system SHALL NOT request `/api/catalog/terms/:term`.
3. IF SearchNEU responds with a non-success status THEN the system SHALL surface the error text and SHALL NOT invent a course.

### Requirement 4

**User Story:** As a student, I want the list of terms, so that I can choose a semester.

#### Acceptance Criteria

1. WHEN `list_terms` is called THEN the system SHALL return each term's id, six-digit term, part, composite code, and name, still grouped by college.
2. IF `college` is `neu`, `cps`, or `law` THEN the system SHALL return only that group.

### Requirement 5

**User Story:** As a student, I want to search courses in plain language, so that I can find options by number, topic, campus, or requirement.

#### Acceptance Criteria

1. WHEN `search_courses` is called THEN the system SHALL search the cached `courses/all` dump for that term with MiniSearch or an equivalent local filter, and SHALL NOT send a fresh dump request for every filter change inside the cache window.
2. WHEN `subject`, `courseNumber`, `nupath`, `campus`, `honors`, or `hasSeats` is set THEN the system SHALL keep only dump rows that match.
3. WHEN `query` contains a course code such as `CS 3000` or `CS3000` THEN the system SHALL treat it as subject plus course number, and WHEN other words remain THEN the system SHALL use them as keywords over name, subject, number, faculty, NUpath names, and campus.
4. WHEN `query` or `online` asks for online THEN the system SHALL keep courses whose campus list includes `Online`.
5. WHEN a text query is present THEN the system SHALL order hits by relevance, and WHEN only filters are present THEN the system SHALL order by subject code and course number.
6. WHEN results are returned THEN the system SHALL paginate them (default 10, maximum 25) and each item SHALL be a compact summary with id, subject, number, name, credits, NUpaths, campus, honors, faculty, seat availability, and a short prerequisite string.
7. IF the term cannot be resolved THEN the system SHALL return the resolution error and SHALL NOT download a dump.

### Requirement 6

**User Story:** As a student, I want one course written out, so that I can read the description and prerequisites.

#### Acceptance Criteria

1. WHEN `get_course` is called with a course id, or with a term plus subject and course number THEN the system SHALL return the catalog course, including description, credit range, NUpaths, and prerequisite, corequisite, and postrequisite structure.
2. WHEN prerequisites are present THEN the system SHALL also return a short rendered string of the AND/OR tree.
3. IF the course does not exist THEN the system SHALL return a not-found error.

### Requirement 7

**User Story:** As a student, I want the sections of a course, so that I can see CRNs, seats, and meeting times.

#### Acceptance Criteria

1. WHEN `get_sections` is called with a course id or with subject and course number THEN the system SHALL return sections from `/api/catalog/courses/:id/sections`.
2. WHEN a section is returned THEN the system SHALL include CRN, faculty, campus, honors, class type, seats remaining and capacity, waitlist remaining and capacity, and meetings with days, start, end, and room.
3. IF `crn` is set THEN the system SHALL return only that section.
4. WHEN meeting days are returned THEN the system SHALL present weekday names. SearchNEU day numbers use JavaScript `Date#getDay` (0 Sunday through 6 Saturday). Times such as `950` and `1130` SHALL be shown as clock times.

### Requirement 8

**User Story:** As a student, I want the subject and NUpath lists, so that I can filter with real codes.

#### Acceptance Criteria

1. WHEN `list_subjects` is called without a source THEN the system SHALL return SearchNEU subjects (code and name).
2. WHEN `list_subjects` is called with `source` `banner` AND a term THEN the system SHALL return subjects from Banner `courseSearch/get_subject`, paging with `offset` and `max`.
3. WHEN `list_nupaths` is called THEN the system SHALL return each NUpath short code, code, and name.
4. IF `source` is `banner` AND `term` is missing THEN the system SHALL return an error and SHALL NOT call Banner.

### Requirement 9

**User Story:** As a SearchNEU operator, I want the client to be quiet, so that a conversation does not turn into a crawl.

#### Acceptance Criteria

1. WHEN a course dump is fetched THEN the system SHALL cache it per composite term for a configurable TTL that is clamped to 5–15 minutes (default 10) and SHALL NOT refresh it on a timer.
2. WHEN terms, subjects, campuses, or NUpaths are fetched THEN the system SHALL cache them for hours (default 6).
3. WHEN sections or a Banner section detail are fetched THEN the system SHALL cache them for a configurable TTL clamped to 2–3 minutes (default 3).
4. WHILE two callers request the same uncached resource the system SHALL perform one upstream request and share the result.
5. WHEN the server calls SearchNEU or Banner THEN the system SHALL send a descriptive User-Agent that includes `https://github.com/sohampatwardhan/searchneu-mcp`, SHALL limit concurrency, and SHALL keep a minimum interval between requests.
6. WHERE Banner is called the system SHALL run those requests one at a time with a polite delay.
7. WHEN the process is idle THEN the system SHALL NOT poll `courses/all`.

### Requirement 10

**User Story:** As a student, I want live section detail from Banner when I ask for it, so that I can see current seats, meetings, and catalog restrictions.

#### Acceptance Criteria

1. WHERE Banner is enabled the system SHALL keep one cookie session per six-digit term and SHALL `POST term/search?mode=search` with `term` before `GET searchResults/searchResults`.
2. IF `searchResults` is called before that POST THEN the caller would observe `totalCount` 0, so the system SHALL NOT issue `searchResults` on a session that has not selected the term.
3. WHEN `get_section_details` is called with a term and CRN THEN the system SHALL POST `term` and `courseReferenceNumber` to `getClassDetails`, `getSectionBookstoreDetails`, `getCourseDescription`, `getSectionAttributes`, `getRestrictions`, `getFacultyMeetingTimes`, `getEnrollmentInfo`, `getCorequisites`, `getSectionPrerequisites`, `getCourseMutuallyExclusions`, `getXlstSections`, `getLinkedSections`, `getFees`, and `getSectionCatalogDetails`, and SHALL parse the fragments into JSON.
4. WHEN enrollment is parsed THEN the system SHALL take seats, enrollment, and waitlist from `getEnrollmentInfo` (HTML label/value text).
5. WHEN `getFacultyMeetingTimes` returns JSON THEN the system SHALL keep faculty display names, meeting days, times, building, and room, and SHALL omit `emailAddress` unless `includeInstructorEmail` is true.
6. WHEN Banner `getTerms` is needed THEN the system SHALL call `courseSearch/getTerms` and SHALL use it to reject an unknown six-digit term before the section-detail posts.
7. IF `BANNER_ENABLED` is false THEN `get_section_details` and Banner `list_subjects` SHALL explain that Banner is off, and SearchNEU tools SHALL still work.
8. IF a Banner request fails THEN the system SHALL return that error and SHALL NOT fall back to a guessed section.

### Requirement 11

**User Story:** As a student comparing options, I want day and time filters and side-by-side comparisons, so that I can spot schedule clashes.

#### Acceptance Criteria

1. WHEN `search_courses` includes `days`, `startTime`, or `endTime` THEN the system SHALL load sections only for the courses that already match the other filters.
2. IF that candidate set is larger than the schedule-filter cap (default 20) THEN the system SHALL refuse the schedule filter, report the count, and tell the caller to narrow by subject, campus, or query. The system SHALL NOT fetch sections for the whole dump.
3. WHEN a day filter is set THEN the system SHALL keep a course only if a section meets on at least one of those days. A time window SHALL keep a section only when every timed meeting fits. A section with no meeting times SHALL NOT satisfy a day or time filter.
4. WHEN `compare_courses` is called with two to six courses THEN the system SHALL return compact summaries and each course's sections (CRN, faculty, seats, waitlist, days, times, campus, room).
5. WHEN `compare_sections` is called with two to eight CRNs THEN the system SHALL return those sections and every pair whose meetings overlap on the same weekday. Touching endpoints (one ends when the other starts) SHALL NOT count as a clash. Sections with no meeting times SHALL NOT clash.

### Requirement 12

**User Story:** As an agent, I want tool descriptions that say when to call each tool, so that I can chain discovery, detail, and comparison.

#### Acceptance Criteria

1. WHEN tools are registered THEN each description SHALL name what the tool returns, the difference between SearchNEU and Banner, and the usual next call (search, then course or sections, then compare, then Banner detail for one CRN).
2. WHEN a tool result is a failure THEN the system SHALL return an MCP tool error with a short reason, not a stack trace.

### Requirement 13

**User Story:** As a maintainer, I want CI to prove the server offline, so that merges do not depend on SearchNEU or Banner being up.

#### Acceptance Criteria

1. WHEN tests run THEN the system SHALL answer from saved fixtures and SHALL NOT call SearchNEU or Banner.
2. WHEN CI runs on Node 20 and Node 22 THEN the system SHALL lint, typecheck, test, and build.
3. WHERE a fixture was captured from Banner faculty JSON the committed file SHALL NOT contain an instructor email address.
