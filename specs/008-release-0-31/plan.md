<!-- STE deviation: spec-kit template headings, product names, file names and paths stay verbatim. -->
# Implementation Plan: Site for Gantry 0.31.0

**Branch**: `feat/release-0-31` | **Date**: 2026-12-03 | **Spec**: [spec.md](./spec.md)

## Summary <!-- slop: spec-kit template heading -->

1. `build_pages.py`: `APP_VERSION` 0.31.0, `UPDATED` 2026-12-03, the guide `dev-containers-apple-container` in `GUIDES` and `GUIDE_CODE`, 8 screenshots in `SHOTS` (`assets/shots/0.31.0/`), new figures, the languages paragraph of `llms.txt`.
2. Strings: the block `home.r031` (h2, p and 16 items), `home.ia.volumes_h2` and `volumes_p`, 4 new home FAQ items, new `ld.features` items, the guide strings, and changes to the Docker Desktop guide and the comparison.
3. Templates: a release row, a Volumes area on the home page and on `/features/`, the new items, links to the new guide.
4. Translate the new and changed strings into 26 languages. Serbian Latin comes from Serbian Cyrillic.
5. Screenshots: Debug builds of the feature branches in `/Volumes/SanDisk2Tb/builds/gantry-031/gui-checks/<slug>/DerivedData`, test host list with one apple/container host, `screencapture -l<window>`, then `scripts/make_images.py`.
6. Run the generators, the key check, the link check, a local server and the browser.

## Constitution Check

| Principle | Result |
|---|---|
| I. Generated Pages, One Source | Pass: changes are in `build_pages.py`, `templates/`, `i18n/` and `llms.txt` |
| II. True Claims Only | Pass with a condition: the PR merges only after the 0.31.0 release. The text follows the app specs and the reports of their live checks |
| III. Every Page in Every Site Language | Pass: 26 language files, Serbian Latin is transliterated |
| IV. Search and AI Search | Pass: HowTo and FAQ JSON-LD, sitemap, `llms.txt`; IndexNow after the merge (coordinator) |
| V. Fast and Accessible | Pass: no new scripts; images have alt text, sizes and WebP copies |
