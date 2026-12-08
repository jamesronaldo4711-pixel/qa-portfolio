# QA portfolio — test documentation for a live site and an API

Independent project. Not client work: the systems under test are a site and an API I built and maintain myself, so every finding here can be reproduced against the live URLs.

## What the pack covers

**Al-Khabar Al-Yaqeen** — a static Arabic news portal at https://jamesronaldo4711-pixel.github.io/
13 sourced articles, tools pages, app demos, five Android packages for download, 10 URLs in `sitemap.xml`. Build under test: live production, last modified 6 December 2026 18:42 GMT.

**Caption compliance API** — a service that reads SRT/VTT subtitle files and scores every cue on line length, reading speed and mixed-direction runs (Latin words or digits inside an Arabic line).

The pack documents, produced for this project:

- A test plan: scope, approach, environment, entry and exit criteria, risk areas.
- 38 test cases across nine areas, with steps, expected result, actual result and status (XLSX, plus a CSV copy).
- A defect report: 12 findings — 0 critical, 0 high, 3 medium, 7 low, 2 informational — each with steps, expected versus actual and evidence.
- A test summary: per-area pass and fail table, verdict, what is left open.
- An API test report for the caption engine: requests, responses, status codes, payload validation.

The documents are not in this repository yet. Until they are added, ask for them at jamesronaldo4711@gmail.com and they go out as a pack.

## Results

38 planned cases, 38 executed: **20 passed, 18 failed**. The failures resolve to **12 findings** — 3 medium, 7 low, 2 informational. Every failure was reproduced twice before it was filed.

The three medium findings:

- Secondary and meta text fails WCAG 2.1 AA contrast (1.94:1 and 3.72:1 against a 4.5:1 threshold).
- No visible keyboard focus indicator anywhere in the stylesheet.
- Five sub-pages carry no site navigation, so a reader who lands on one has no way back into the site.

Verdict recorded in the summary: fit for reading, not yet fit for release to a wide audience — no blocking defect, but the three medium findings hit accessibility and navigation.

## Method

Manual functional, regression and exploratory passes, plus scripted checks:

- HTTP status, TTFB and response header review with `curl`
- Full link crawl, and a sitemap-versus-actual-links diff
- Stylesheet and markup inspection (focus rules, media queries, ARIA, landmarks, heading structure)
- WCAG 2.1 contrast computation on the measured foreground and background pairs
- Android package integrity: ZIP structure validation and SHA-256 checksums
- API requests with Python `requests`, checking status codes and JSON payloads

Tools used: Python 3, `curl`, browser developer tools (console and network), manual exploratory testing. No automation framework was used on this project; the repeatable checks are Python scripts.

## Scope note

Everything here was produced by me on my own products. No client system, client data, customer record or third-party confidential material is included, and no client or employer is claimed anywhere in these documents.

Contact: jamesronaldo4711@gmail.com · portfolio: https://jamesronaldo4711-pixel.github.io/portfolio/
