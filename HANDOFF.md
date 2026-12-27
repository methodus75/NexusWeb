## Section 1 - Active Spec (Northstar -> Forge)

- **Target Version:** v1.07 (Shared Topic Link Branching)
- **Status:** Implemented and browser smoke-tested; ready for review
- **Goal:** Let one labeled connection represent a shared topic that branches to multiple cards, without repeating the label on each branch.

### Requirements

1. [x] **Branch from a Link Label:** Add a branch action to the existing connection-label editor. Selecting another card creates a new branch starting at the shared label; the original connection remains the first branch.
2. [x] **One Shared Label:** Keep one editable, movable label for the grouped relationship. The original link and added branches meet at the label's position.
3. [x] **Manage Branches:** Allow removing an individual branch from its line, or unlinking the label to remove the original connection and all of its branches.
4. [x] **Preserve Existing Behaviors:** Keep anchor targeting, link direction flipping, undo, label search, card/anchor cleanup, and rendering consistent with existing links.
5. [x] **Backward-Compatible Board Data:** Store added branches as connection records with an optional `branchOf` reference to the original connection. Preserve schema v1, existing boards, and JSON import/export compatibility.
6. [x] **File Sync (`v1.07`):** Update the app version, README, changelog, and this handoff.

### Out of Scope

- Cloud sync, accounts, backend APIs, or URL-encoded board sharing
- Breaking changes to the `.json` export/import schema or file format
- Replacing independent links (such as LinkB) with branch groups

---

## Section 2 - Build Report (Forge -> Northstar & Ryan)

- **Build Status & Version:** v1.07 implemented; browser smoke-tested
- **What Changed:**
  - Added **Add branch** to a link-label editor. Clicking a target card creates an outgoing path from the label while retaining the original connection as the first branch.
  - Kept a single label for the relationship; branch lines follow the label when it is moved.
  - Added individual branch removal and whole-group unlinking. Flipping the original connection keeps its branches attached.
  - Kept branch data optional in schema v1 and included it in existing save/export paths. Branch labels also match their added cards in Search.
  - Updated the app version, README, changelog, and in-app What's New content to v1.07.
- **Verification / Edge Cases Checked:**
  - Browser smoke test confirmed a branch can be added without creating another label, persists across reload, and is found by searching for the shared label.
  - Confirmed individual branch removal, whole-group unlinking, and undo restoration.
  - `git diff --check` passes.
  - The v1.06 search, share, completion, resizing, storage keys, and schema v1 behavior remain intact.
