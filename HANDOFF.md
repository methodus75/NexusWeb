# HANDOFF.md - NexusWeb Working Bridge

## Purpose & Workflow Rules

### Roles

- **Ryan:** Executive Director / final sign-off.
- **Northstar (NS):** Strategy, scoping, and plain-English specifications.
- **Forge:** Implementation, testing, and repository documentation.

### Operating Rules

- **Single Active Mission:** This file tracks only the current active task or release. Keep scope focused.
- **Release Completion:** When a release is signed off, overwrite `Active Spec` with the next task and move completed details into `CHANGELOG.md` and `Exec_Summary.md`.
- **File Sync:** Every version bump must keep `index.html`, `README.md`, and `CHANGELOG.md` aligned.
- **Clean Handoff:** Northstar writes or updates the Active Spec; Forge updates the Build Report; Ryan provides final scope and sign-off decisions.

---

## Section 1 - Active Spec (Northstar -> Forge)

- **Target Version:** v1.05 (UI Polish Pass)
- **Status:** Ready for Review
- **Goal:** Improve menu discoverability and replace technical JSON jargon with friendly, plain-speak copy so everyday users can easily find and understand board backup and transfer tools.

### Requirements

1. [x] Move the Board Tools section to the top of the menu drawer, above Completed cards.
2. [x] Place save/load board actions first so they are visible immediately when opening the menu.
3. [x] Change the tool heading to **Move or Back Up Your Board**.
4. [x] Use plain-speak helper text: “Save your board as a file to back it up or move it between your PC and phone, or load a saved board file here.”
5. [x] Keep all v1.05 export/import logic, validation, pre-import backup key, and download naming unchanged.
6. [x] Align the README wording with the friendlier UI copy.
7. [x] Keep the version at v1.05; do not bump to v1.06.
8. [x] Make Board Tools collapsible while leaving it expanded by default.

### Out of Scope

- Cloud sync or account/authentication services
- Backend APIs or database storage
- Direct cross-device sharing without a downloaded JSON file
- Automated merge of separate boards
- Rich-text editing, dates, priorities, or other future task-management features
- Framework migration or build-system introduction
- Changes to the existing card or relationship data model beyond schema metadata and import normalization

---

## Section 2 - Build Report (Forge -> Northstar & Ryan)

- **Build Status & Version:** v1.05 implemented; Ready for Review
- **What Changed:**
  - **`index.html`:** Moved Board Tools above Completed in one scrollable drawer; placed export/import first; made Board Tools collapsible and expanded by default; replaced technical transfer wording with plain-speak. Existing v1.05 transfer behavior and version are unchanged.
  - **`README.md`:** Matched the UI's friendly explanation of saving, backing up, moving, and loading board files.
  - **`CHANGELOG.md`:** Documented the v1.05 discoverability and copy polish without creating a new version.
- **Verification / Edge Cases Checked:**
  - Board Tools is structurally rendered before Completed and export/import actions are first within Board Tools.
  - Board Tools uses native `<details>` disclosure behavior and starts expanded.
  - Existing export/import handlers, local-storage keys, safety backup, and file naming remain unchanged.
  - Version remains v1.05.
  - Diff whitespace checks pass; the v1.05 page loaded in a browser and the drawer was opened to verify the Board Tools-first ordering and visible save/load controls.
- **Questions / Blockers / Watchouts for Ryan & Northstar:**
  - Confirm the menu's continuous Board Tools-first layout is preferred over the former tabbed layout.
  - Browser-level file download/upload behavior should receive a real desktop/mobile interaction test.
