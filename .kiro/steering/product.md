---
inclusion: always
---

# Product

`@sohampatwardhan/searchneu-mcp` is an unofficial, read-only catalog assistant for Northeastern students. An agent uses it to turn questions like "CS 3000 in Spring 2027, online, with seats" into a short list, then into sections, then into a comparison that shows clashes.

SearchNEU (https://searchneu.com), by Sandbox at Northeastern (https://github.com/sandboxnu/searchneu), is the default source for terms, search, courses, and sections. Banner SSB is optional and only for one CRN at a time. This project is not affiliated with SearchNEU, Sandbox, or Northeastern University.

The upstream application is AGPL. This package calls the public HTTP API and does not copy that code. It does not register students, does not crawl, and does not poll the course dump.

Do not publish to npm, create a git tag, or open a GitHub Release from a normal change. Publishing is described only in `RELEASING.md`. Do not email SearchNEU or Northeastern as part of development.
