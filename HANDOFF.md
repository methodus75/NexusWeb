## Section 1 - Active Spec (Northstar -> Forge)

- **Target Version:** v1.06 (Board Search, Share Link, Changelog & Two-Stage Completion)
- **Status:** Browser verified; ready for NS review
- **Goal:** Add card/topic search and highlight, a one-click Share Link action, a visible in-app Changelog, and a two-stage completion flow so cards can be greyed out in place before filing them away to the completed drawer.

### Requirements

1. [x] **Search & Highlight:** Add a search input (accessible from the toolbar/menu with safe keyboard shortcut support like `/` or `Ctrl/Cmd+K`) that highlights active cards matching title, content, color, or connection labels.
2. [x] **Cycle & Jump to Match:** Support stepping through matches (`Next`/`Prev` or `Enter`) and panning/centering on the active match without mutating card positions, schema, or undo history.
3. [x] **Clear / Escape State:** Provide a clear button and `Esc` handling to remove highlights cleanly.
4. [x] **Share App Link:** Add a Share action that copies the clean NexusWeb URL (`navigator.clipboard` with a manual-copy fallback and status feedback), without embedding user board data.
5. [x] **Visible In-App Changelog:** Add a readable What's New / Changelog modal or drawer accessible from the menu, populated with recent release highlights (starting with `v1.06`, `v1.05.1`, and `v1.05`), plus an optional non-blocking "new" indicator tracked via `localStorage` when a newer version is released.
6. [x] **Two-Stage Completion (Greyed vs. Filed):** Allow users to toggle a card into a greyed/completed-on-canvas state (preserving layout and connection chains) with a separate action to file/move it into the completed drawer (plus an easy way to un-grey if checked by mistake).
7. [x] **Keep Core State & Storage Intact:** Preserve `schemaVersion: 1` backwards-compatible imports, `.json` export/import, `v1.05.1` center/fit, mobile drag stability, and existing board storage keys (`nexusweb_user_board`, `nexusweb_user_board_backup`, `nexusweb_user_board_pre_import_backup`).
8. [x] **File Sync (`v1.06`):** Update version and release notes across `index.html`, `README.md`, and `CHANGELOG.md`.
9. [x] **Easier Card Resizing:** Increase the transparent pointer hit area for the bottom-right resize grip without increasing every card's default height. Keep the existing small visible resize corner and preserve the same desktop/touch resize behavior.

### Out of Scope

- Cloud sync, accounts, backend APIs, or URL-encoded board sharing
- Breaking changes to the `.json` export/import schema or file format
- In-card checklists/outlines (keep for a future QOL pass)

---

## Section 2 - Build Report (Forge -> Northstar & Ryan)

- **Build Status & Version:** v1.06 implemented; browser smoke-tested
- **What Changed:**
  - **Search:** Toolbar popover, title/content/color/connection-label matching, match stepping, pan-to-match, Clear, Escape, `/`, and Ctrl/Cmd+K.
  - **Sharing & Changelog:** Clean app-link copy action with fallback feedback and an in-app recent-release modal with a local-storage NEW indicator.
  - **Completion:** Cards grey in place with ✓, regain active state with ✓ again, and use a separate confirmed File action for the Completed drawer.
  - **Resize Grip:** Bottom-right pointer hit area expanded to 36 px without changing default card height.
- **Verification / Edge Cases Checked:**
  - Browser smoke test confirmed search matching and match count, grey-on-canvas behavior, separate confirmed filing, undo restoration, un-grey behavior, and the changelog modal.
  - `git diff --check` passes.
  - Existing storage keys, schema v1 exports/imports, center/fit behavior, and connection rendering remain on their existing code paths.
