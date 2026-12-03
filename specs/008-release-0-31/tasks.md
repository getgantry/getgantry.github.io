---

description: "Task list for the Gantry 0.31.0 site update"
---

<!-- STE deviation: spec-kit template headings, task format and paths stay verbatim. -->
# Tasks: Site for Gantry 0.31.0

- [x] T001 Write spec.md, plan.md and tasks.md
- [x] T002 Set `APP_VERSION` 0.31.0 and `UPDATED` 2026-12-03 in `build_pages.py`. Result: `softwareVersion` is 0.31.0 in the JSON-LD of all 27 home pages
- [x] T003 Add the guide `dev-containers-apple-container` to `GUIDES`, `GUIDE_CODE` and `SHOTS` in `build_pages.py`
- [x] T004 Add the English strings: `home.r031`, the Volumes area, 4 home FAQ items and `ld.features`. Add the guide strings, the assistant section of the Docker Desktop guide and the comparison cell
- [x] T005 Change `templates/home.html` and `templates/features.html`: release row, Volumes area, new items, links to the new guide
- [x] T006 Add the new guide and the 0.31 features to `llms.txt`. `llms-full.txt` and `sitemap.xml` come from the generator
- [x] T007 Make 8 screenshots from Debug builds in `assets/shots/0.31.0/` with neutral names and WebP copies (`scripts/make_images.py`)
- [ ] T008 Screenshots of Model Runner, checkpoints, network packets and the diagnostics sheet. Not done: see spec.md, Out of scope. The items have text only
- [x] T009 Translate the new and changed strings (149 per language) into 26 languages with the glossaries and the app UI terms. Serbian Latin is transliterated
- [x] T010 Run `build_docs.py`, `build_pages.py`, `build_pages.py --check` and `scripts/check_links.py`. Result: 27 languages ok, 282 pages, 26369 links, 0 problems, 0 pages with `<ul id=`. The 2 TODO-SCREENSHOT markers are from 0.29.0 guides and are not part of this change
- [x] T011 Local HTTP server: home, features, the new guide, the Docker Desktop guide and the comparison in 27 languages. Also the 0.31.0 WebP files, `llms.txt`, `llms-full.txt`, `sitemap.xml`. Result: 154 URLs. All return HTTP 200
- [x] T012 Orca browser: home, features and the new guide in 27 languages (81 pages). Result: all images load and each page links to the new guide. The pages have no template markers and the console has no errors
- [x] T013 Open the PR. Do not merge before the 0.31.0 release. Result: PR #12 is open
- [ ] T014 After the merge, send the changed URLs to IndexNow (coordinator)
