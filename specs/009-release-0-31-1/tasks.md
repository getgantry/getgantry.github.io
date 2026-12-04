---
description: "Task list for the Gantry 0.31.1 site update"
---

<!-- STE deviation: spec-kit template headings, task format and paths stay verbatim. -->
# Tasks: Site for Gantry 0.31.1

- [x] T001 Write spec.md, plan.md and tasks.md
- [x] T002 Set `APP_VERSION` 0.31.1 and `UPDATED` 2026-12-04 in `build_pages.py`
- [x] T003 Set the Gantry comparison cell to "0.31.1 (2026-12-03)" in the 27 `i18n/*.json` files
- [x] T004 Set "Current version: 0.31.1." in `llms.txt`
- [ ] T005 Run `build_docs.py`, `build_pages.py`, `build_pages.py --check` and `scripts/check_links.py`
- [x] T006 Merge, then send the changed URLs to IndexNow. Result: PR #13 merged, the live site shows 0.31.1, IndexNow returned 200 for 282 URLs
