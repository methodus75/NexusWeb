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
- **Status:** Ready for Forge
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

- **Build Status & Version:** v1.05 mobile card-drag polish implemented; Ready for Review
- **What Changed:**
  - **`index.html`:** Touch-dragging from notes now moves an unpinned card after a 10px movement within 400ms. Taps still focus notes, while long-press text selection and other interactive controls retain their behavior.
  - **`CHANGELOG.md`:** Added the v1.05 mobile card-drag polish note without changing the version.
- **Verification / Edge Cases Checked:**
  - Browser loaded the v1.05 page; touch-pointer simulation confirmed notes drag moves a card, while selected text, delayed gestures, buttons, and pinned cards do not move it.
  - A normal click still focuses the notes field, and Undo restores the card's previous position; `git diff --check` passes.
  - No board schema, export/import behavior, storage keys, or version changes.
- **Questions / Blockers / Watchouts for Ryan & Northstar:**
  - Confirm notes dragging feels right on a physical mobile device; the current checks used simulated touch pointer events in the browser.
