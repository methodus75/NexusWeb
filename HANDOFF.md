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

- **Target Version:** v1.05 (Mobile Card Drag Tweak)
- **Status:** Refinement in progress; awaiting physical-device retest
- **Goal:** Make grabbing and dragging cards feel easier and more forgiving on mobile touchscreens without needing to zoom in, while keeping text editing, buttons, anchors, resizing, and board panning working smoothly.

### Requirements

1. [x] **Forgiving Mobile Drag Target:** Quick touch-dragging on card notes moves an unpinned card without needing a narrow handle.
2. [x] **Protect Interactive Controls:** Note taps still focus the field; long-press text selection, buttons, anchors, resize controls, title editing, and pinned card positions are protected.
3. [x] **Smooth Touch Behavior:** Existing touch-action handling prevents browser gestures; intentional note drags capture the pointer and prevent the default move behavior.
4. [x] **Keep Core State & Storage Intact:** Preserved `v1.05` export/import, board metadata, undo history, and `localStorage` keys (`nexusweb_user_board`, `nexusweb_user_board_backup`, `nexusweb_user_board_pre_import_backup`).
5. [x] Updated the v1.05 polish note in `CHANGELOG.md`; the version and README remain unchanged.

### Out of Scope

- Cloud sync, accounts, or backend changes
- Changes to the `.json` export/import schema or file format
- Major card redesigns or new task-management features

---

## Section 2 - Build Report (Forge -> Northstar & Ryan)

- **Build Status & Version:** v1.05 mobile card-drag refinement implemented; physical retest pending
- **What Changed:**
  - **`index.html`:** Touch-dragging from notes now moves an unpinned card after 6px of movement, with no arbitrary 400ms cutoff. The notes field disables native touch panning so the browser does not take over a drag mid-gesture. Taps still focus notes, while selected text and other interactive controls retain their behavior.
  - **`CHANGELOG.md`:** Added the v1.05 mobile card-drag polish note without changing the version.
- **Verification / Edge Cases Checked:**
  - The v1.05 page loads in the browser, and `git diff --check` passes.
  - Earlier touch-pointer simulation verified notes dragging, text selection, delayed gestures, buttons, pinned cards, note taps, and Undo before the threshold and timing changes; rerun physical-device checks with the 6px threshold, no timeout, and notes-field touch-action change.
  - No board schema, export/import behavior, storage keys, or version changes.
- **Questions / Blockers / Watchouts for Ryan & Northstar:**
  - Phone testing found that dragging starts and tracks smoothly but may stop before release. Retest after the notes-field touch-action change; browser touch-pointer simulation does not establish how it behaves on a physical device.
