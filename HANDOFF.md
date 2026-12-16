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

- **Target Version:** v1.05.1 (Center Board View)
- **Status:** Browser verified; ready for NS review
- **Goal:** Make the Center button center all active cards in the viewport instead of returning to a fixed canvas position.

### Requirements

1. [x] Center the complete bounds of active (non-completed) cards as a group.
2. [x] Adjust zoom as needed to fit the group within the supported camera range.
3. [x] Preserve existing walkthrough framing and use a safe default when no active cards remain.
4. [x] Update the app version and release documentation for v1.05.1.

### Out of Scope

- Cloud sync, accounts, or backend changes
- Changes to the `.json` export/import schema or file format
- Major card redesigns or new task-management features

---

## Section 2 - Build Report (Forge -> Northstar & Ryan)

- **Build Status & Version:** v1.05.1 center-board behavior implemented; browser verified
- **What Changed:**
  - **`index.html`:** Center now calculates active-card bounds, centers them in the available viewport, and fits the zoom as needed.
  - **`README.md` and `CHANGELOG.md`:** Updated current version and documented the v1.05.1 behavior.
- **Verification / Edge Cases Checked:**
  - Browser test confirmed all five walkthrough cards are centered together and fit within the available viewport after using Center.
  - `git diff --check` passes; completed cards are excluded from the calculated bounds, with the existing default camera retained when no active cards remain.
  - No board schema, export/import behavior, or storage key changes.
- **Questions / Blockers / Watchouts for Ryan & Northstar:**
  - Ready for NS review.
