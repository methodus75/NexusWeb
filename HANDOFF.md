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

- **Target Version:** v1.05
- **Status:** Ready for Review
- **Goal:** Provide portable JSON export and import for NexusWeb boards so users can back up their workspace and transfer it between PC and mobile devices without changing the project's static, zero-dependency, no-backend architecture.

### Requirements

1. [x] Add NexusWeb board metadata:
   - `app`: `"NexusWeb"`
   - `schemaVersion`: `1`
   - `exportedAt`: ISO timestamp for exports
   - `updatedAt`: ISO timestamp whenever the board is saved
2. [x] Keep the stable board key `nexusweb_user_board` compatible with existing v1.04.1 boards without data loss.
3. [x] Keep the stable reference backup key `nexusweb_user_board_backup` unchanged.
4. [x] Add an **Export Board** button under `☰ Menu -> Board Tools`.
5. [x] Export cards, notes, completed cards, anchors, connections, custom connection-label positions, pinned states, and camera position.
6. [x] Name downloads `nexusweb-board-YYYY-MM-DD.json` and format the JSON as human-readable.
7. [x] When exporting from reference walkthrough mode, export the stashed real board rather than the tutorial.
8. [x] Add an **Import Board** file picker under `☰ Menu -> Board Tools` with `.json` / JSON support.
9. [x] Validate JSON structure and leave the current board untouched when validation fails.
10. [x] Ask for confirmation before replacing the current board.
11. [x] Save the replaced board under `nexusweb_user_board_pre_import_backup` before applying a valid import.
12. [x] Push an undo checkpoint before replacing state so Undo works immediately after import.
13. [x] Exit walkthrough and reference-walkthrough modes cleanly before activating an imported board.
14. [x] Bump the visible badge and page title to v1.05.
15. [x] Update `README.md` and `CHANGELOG.md` for v1.05.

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
  - **`index.html`:** Added board metadata, JSON export/import controls, reference walkthrough export handling, import validation and confirmation, a pre-import safety backup, and post-import undo checkpointing. Updated visible version text to v1.05.
  - **`README.md`:** Documented board export/import, cross-device transfer, safety backup behavior, and the stable local-storage model.
  - **`CHANGELOG.md`:** Added `[v1.05] - 2026-12-13` with export/import and metadata details.
- **Verification / Edge Cases Checked:**
  - Repository is clean before the v1.05 changes apart from the expected source/documentation updates.
  - Existing stable and legacy local-storage keys remain in place.
  - Reference-walkthrough export resolves the stashed active board.
  - Invalid imports are blocked before state replacement.
  - Valid imports require confirmation and create a pre-import safety backup.
  - Imported boards are normalized to NexusWeb schema 1 and exit walkthrough mode.
  - The updated page served successfully over a local static server and both export/import controls were present.
- **Questions / Blockers / Watchouts for Ryan & Northstar:**
  - Browser-level file download/upload behavior should receive a real desktop/mobile interaction test.
  - Local browser storage, file-picker behavior, and Web Speech support vary by browser.
  - Pre-import safety recovery has not yet been exercised in an automated test environment.
