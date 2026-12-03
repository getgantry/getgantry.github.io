<!-- STE deviation: spec-kit template headings, product names, menu names, file names and paths stay verbatim. -->
# Feature Specification: Site for Gantry 0.31.0

**Feature Branch**: `feat/release-0-31`

**Created**: 2026-12-03

**Status**: Implemented, waiting for the 0.31.0 release (the coordinator merges the PR after the release)

**Input**: User description: "Update the Gantry landing site for release 0.31.0." The site still shows 0.29.0. Gantry 0.30.0 is released, and 0.31.0 adds the app specs 019 to 032 (getgantry/gantry #87 to #99).

## Context

- New in 0.31.0: volume backups on a schedule (#87); clone, export, import and copy volumes between hosts (#91); an assistant to move from Docker Desktop, OrbStack, Colima or Rancher Desktop (#93); Undo after a remove (#89); a diagnostics report (#90); containers at `name.gantry.localhost` (#92); dev containers (#94); network packet and drop counters (#95); Ask Gantry with the on-device model (#96); Docker Model Runner models (#97); experimental checkpoints (#98); Liquid Glass on the macOS 27 SDK (#99).
- New in 0.30.0, also not on the site: Edit Resources (#83), image updates (#84), container file changes (#85) and image search (#86).
- The guide "Move from Docker Desktop to Apple container" says that dev containers do not see apple/container. Gantry 0.31.0 opens `devcontainer.json` on apple/container.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - See what 0.30.0 and 0.31.0 add (Priority: P1)

A visitor reads the release row on the home page and the feature items on `/features/`.

**Independent Test**: The home page shows "0.31.0 · 0.30.0" in Releases and "Gantry 0.31.0" in the title block. `/features/` has an item for each feature of the two releases and a Volumes area.

### User Story 2 - Move from Docker Desktop with the assistant (Priority: P1)

A visitor who leaves Docker Desktop or OrbStack reads the guide and the comparison and finds the assistant `File ▸ Move from Docker Desktop or OrbStack…`.

**Independent Test**: The guide `docker-desktop-to-apple-container` has the section `#assistant` with the steps and a screenshot. The comparison and the home FAQ name the assistant.

### User Story 3 - Run a dev container on apple/container (Priority: P1)

A developer with a `devcontainer.json` reads `/dev-containers-apple-container/` and runs the project on apple/container, with Gantry or with the `container` CLI.

**Independent Test**: The commands of the guide run on apple/container 1.7.1 and the Flask example answers on `localhost:8000`.

### Edge Cases

- Features that need a Docker host (Model Runner, checkpoints) say so.
- Network packet counters: apple/container 1.7.1 gives bytes only. The text says so.

## Requirements *(mandatory)*

- **FR-001**: `APP_VERSION` MUST be 0.31.0, and the JSON-LD `softwareVersion`, the title block, `llms.txt` and the comparison MUST show it.
- **FR-002**: `/features/` MUST describe each feature of 0.30.0 and 0.31.0 in plain English, with the menu names of the app.
- **FR-003**: The new guide `dev-containers-apple-container` MUST exist in 27 languages with HowTo and FAQ JSON-LD, hreflang links and a sitemap entry.
- **FR-004**: The Docker Desktop guide, the comparison and the FAQ MUST point to the migrate assistant.
- **FR-005**: Each new or changed string MUST be in all 26 language files, with the menu names from the app catalogs and the terms of the glossaries.
- **FR-006**: Screenshots MUST come from Debug builds of the app with a test host list and the test containers `web`, `db`, `api`, with no private host names or user names.
- **FR-007**: `llms.txt` and `llms-full.txt` MUST list the new features and the new guide.

## Success Criteria *(mandatory)*

- **SC-001**: `build_pages.py --check` shows `27 languages ok`.
- **SC-002**: `scripts/check_links.py` shows 0 problems.
- **SC-003**: Each of the 27 home, features and new guide pages returns HTTP 200 from a local server.

## Assumptions

- The release date of 0.31.0 is 2026-12-03 (release PR getgantry/gantry #100). If the release ships on another day, change `UPDATED` and the comparison cell before the merge.
- The site goes live only after the 0.31.0 release. The PR stays open until then.
- Screenshots of Model Runner, checkpoints, network packets and the diagnostics sheet are not on the site: these need a Docker host with private names, or show nothing new in a small image.
