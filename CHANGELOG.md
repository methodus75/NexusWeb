# Changelog

All notable changes to **NexusWeb** are documented in this file.

## [v1.07] - 2026-12-27
### Added
- **Shared Link Branches:** Add branches from a connection label to more cards, keeping one shared topic label. Remove individual branches or unlink the whole relationship.
- **Backward-Compatible Branch Data:** Saved and exported boards keep using schema v1; existing single-card connections need no migration.

## [v1.06] - 2026-12-26
### Added
- **Board Search:** Added toolbar search with title, note, color, and connection-label matching, Previous/Next navigation, keyboard shortcuts, and Clear/Escape handling.
- **Share App Link:** Added Board Tools → Share App Link, which copies only the clean NexusWeb URL with browser clipboard fallback and status feedback.
- **In-App Changelog:** Added a readable What's New modal for v1.06, v1.05.1, and v1.05, with a local-storage-backed new indicator.

### Changed
- **Two-Stage Completion:** **✓** now greys a card in place and preserves its layout and connections; **File** separately confirms moving it to the Completed drawer. **✓** again un-greys the card.
- **Easier Card Resizing:** Expanded the bottom-right resize grip's transparent pointer hit area while preserving the 175 px default card height and existing drag/pinch behavior.
- **Completion Compatibility:** Added optional `completionStage` normalization for `active`, `canvasComplete`, and `filed` while retaining `completed` and schema v1 compatibility.

## [v1.05.1] - 2026-12-16
### Changed
- **Center Board View:** The **Center** button now frames all active cards together instead of resetting to a fixed canvas position. It adjusts zoom as needed within the supported range and ignores completed cards.

## [v1.05] - 2026-12-13
### Added
- **Portable Board Export:** Added **☰ Menu → Board Tools → Export Board**, which downloads the complete active board as a human-readable `nexusweb-board-YYYY-MM-DD.json` file. Exports preserve cards and notes, completed cards, anchors, connections, custom connection-label positions, pinned states, and camera position.
- **Safe Board Import:** Added **Import Board** with a standard mobile/desktop JSON file picker. Imports validate the NexusWeb board structure, ask before replacement, automatically save the replaced board under `nexusweb_user_board_pre_import_backup`, create an immediate undo checkpoint, and exit walkthrough/reference mode before activating the imported board.
- **Exported Board Metadata:** Saved and exported boards now include `app: "NexusWeb"`, `schemaVersion: 1`, `exportedAt` (exports), and `updatedAt` while retaining compatibility with existing v1.04.1 board data.

### Changed
- **Reference Walkthrough Export:** Exporting while viewing a reference walkthrough exports the stashed active board rather than the tutorial, preventing accidental export of walkthrough data.
- **Stable Persistence:** Board and reference backups continue to use `nexusweb_user_board` and `nexusweb_user_board_backup`; only the pre-import safety backup adds a new storage key.
- **Board Tools Discoverability:** Moved Board Tools to the top of the menu drawer, above the Completed cards section, with the board save/load actions shown first.
- **Plain-Speak Board Transfer:** Replaced technical export/import wording with everyday language explaining how to save, back up, move, or load a board file.
- **Collapsible Board Tools:** Made the Board Tools section collapsible and expanded it by default to keep its actions immediately visible.
- **Mobile Card Dragging:** Enabled quick touch-dragging from card notes while preserving tap-to-edit and long-press text selection; card controls retain their existing actions.

---

## [v1.04.1] - 2026-12-09
### Fixed
- **Starter Board Reset:** Resetting a board or Reference Walkthrough now replaces the canvas with the three-card starter template instead of stopping or showing no populated board.
- **Reference Backup Compatibility:** Restoring **Back to My Board** now checks v1.04.1, v1.04, and v1.03.3 backup keys so existing boards remain recoverable after upgrades.
- **Completed Card Filing:** Marking a card complete now confirms the action, removes the card from the main canvas, and files it in **☰ Menu → Completed**. Completed cards can be restored or deleted from the drawer.
- **User-Friendly Introduction Board:** Simplified the five-card walkthrough with plain-language steps for adding cards, dictating notes, connecting ideas, naming links, filing completed cards, resizing, undo, and starting a personal board.

### Changed
- **Reset Confirmation:** Both **Reset** toolbar control and **Reset Starter Board** menu action now require confirmation. The prompt explains that cards and connections will be replaced and confirms the reset can be reversed immediately with **Undo**.
- **Backward-Compatible Persistence:** Added stable `nexusweb_user_board` and `nexusweb_user_board_backup` storage keys. Valid boards found under v1.04.1, v1.04, or v1.03.3 keys are migrated once to the stable keys, so future patch releases do not need to change the board storage location.

---

## [v1.04] - 2026-12-09
### Added
- **Card Dictation:** Added a clearly labelled **Dictate** microphone button to every card's notes area. Uses browser speech recognition to insert spoken text at the cursor and supports continuous dictation until stopped. Browser support and microphone permission are required.
- **Toolbar Banner Branding:** Updated the toolbar brand to use `Assets/NexusWeb_Banner_NoGlow.png`, with proportional `contain` scaling to preserve the banner artwork.
- **Anchor Gesture & Targeting Refinements:** Reduced hold-to-move to about 200ms. Dragging onto a specific existing anchor now targets that anchor; dropping elsewhere on the card retains nearest-anchor snapping. **Move**, **Link**, and **Delete** actions remain available.
- **Friendlier Walkthrough:** Simplified the introduction board's titles and tips, especially the anchor instructions, and updated existing default walkthrough boards without replacing user-edited text.
- **Title-Fit Cards:** Match title measurement to the rendered font and reserve space for all header buttons so new, starter, and walkthrough cards fit their topics.
- **Movable Connection Labels:** Drag a connection pill to move its description; the Bezier curve reshapes to follow the new label position between its cards.
- **Walkthrough Overview Layout:** Repositioned the five introduction cards into a spaced branching-and-converging diagram and calculate the initial camera to fit the full board on typical desktop screens. Known default walkthrough layouts migrate without resetting customized boards.
- **Dictate Walkthrough & Help:** Added dictation guidance to the complete guide, quick-icon guide, and the first walkthrough card.

### Changed
- **Versioned Persistence:** Updated the page title and toolbar badge to v1.04 and moved board storage to `nexusweb_user_board_v1_04`, with compatibility for the v1.03.3 board storage key.

---

## [v1.03.3] - 2026-12-07
### Added
- **Dual-Gesture Anchor Repositioning:** Tap an anchor port to select it, then drag to slide it around the card perimeter. Unselected ports still drag to connect; holding for about 300ms before dragging and `Shift+Drag` remain direct slide gestures.
- **Anchor Port Removal:** Select an anchor and use the larger, labelled **Delete anchor** button. Deletion always requires confirmation; attached connections are removed with the anchor.
- **Non-Destructive Walkthrough Reference Mode:** Replaying the walkthrough from an active board saves a deep copy in memory and under a separate local-storage backup key. **Back to My Board** restores the original cards, connections, and camera position; starter-board reset is blocked while viewing the reference.
- **Pixel-Based Title Widths:** Measure title text using an offscreen canvas and size cards up to `540px`, preserving room for header controls. Existing non-resized cards recalculate their width on load, and the walkthrough layout keeps at least `160px` between columns.

### Changed
- **Versioned Persistence:** Updated the page title and version badge to v1.03.3 and moved board storage to `nexusweb_user_board_v1_03_3`, while retaining compatibility with v1.03.2 boards.

---

## [v1.03.2] - 2026-12-07
### Added
- **Two-Stage Progressive Onboarding:** Implemented a 5-card interactive walkthrough board demonstrating sequential flow (`Next Step`) and multi-link idea branching (`Branch Idea A` / `Branch Idea B` converging into `Wrap Up`) from shared anchor ports.
- **"Let's Begin →" Transition Bar:** Added a floating action banner during the walkthrough that transitions users directly into a clean 3-card starter workspace template when ready.
- **Dynamic Title-Aware Card Widths:** Added `computeInitialCardWidth(title)` (`285px–440px`) so card widths adapt automatically to title length on creation and load without clipping inside the inset pill box.
- **Walkthrough Replay:** Added a **Load Walkthrough Board** option inside `☰ Menu → Board Tools` so users can revisit the guided tour anytime.

### Changed
- **Walkthrough & Starter Spacing:** Widened horizontal and vertical spacing (`190px–230px` gaps) between starter cards so cubic Bezier connection lines and midpoint label pills remain completely unobstructed.
- **Bezier Control Offset:** Increased default edge normal offsets for smoother, wider curves on multi-branching connections.

---

## [v1.03.1] - 2026-12-07
### Added
- **Top-Bar Quick Help (`?`):** Added a dedicated `?` button to the top toolbar that opens a compact **Quick Icon & Control Guide** popover with direct routing to the full interactive guide.
- **Prominent Menu Guide Access:** Placed a `? Guide & Icons` banner at the top of the `☰ Menu` slide-over drawer so help is immediately accessible.
- **Visual Guide Base Board:** Replaced the blocking first-launch modal with an interactive 4-card starter guide layout directly on the canvas.

### Changed
- **Uniform Card Proportions:** Standardized default card dimensions to `310px × 175px` so card titles remain readable alongside header controls at first glance.
- **Add Anchor Port Icon:** Upgraded the card header add-anchor control from `+•` text to a crisp SVG `⊕` target-plus icon for better legibility on mobile screens.

---

## [v1.03] - 2026-12-07
### Added
- **Movable Multi-Use Anchor Ports:** Replaced tap-only linking with perimeter anchor ports (`top`, `right`, `bottom`, `left`) supporting one-to-many branching and many-to-one convergence.
- **Smart Nearest-Anchor Snapping:** Dropping a dragged wire anywhere onto a target card automatically snaps to the closest pre-existing anchor via Euclidean distance (or creates one on the nearest edge if none exist).
- **Perimeter Anchor Sliding & Creation:** Enabled sliding anchors smoothly around a card's perimeter via long-press (`350ms`) or `Shift+Drag`, and adding extra ports via the card header button or double-tapping a card edge.
- **Interactive Connection Lines:** Added clickable midpoint pills (`•••` or custom labels) and an inline editor (`#conn-popover`) to name relationships, flip arrow direction (`⇄ Flip`), or unlink connections (`Unlink ✕`).
- **Slide-Over Workspace Drawer (`☰ Menu`):** Consolidated secondary controls into a slide-over drawer featuring a live **Completed** checklist tab (with `↩ Restore Active` and `Delete` actions) and a **Board Tools** tab (`Declutter`, `Guide`, `Reset`).
- **Top-Bar Undo & Reset:** Added a 30-step in-memory undo stack (`↶ Undo`) and `Reset` control to the streamlined top bar.

---

## [v1.02] - 2026-12-06
### Added
- **Option A Inset Pill Title Box:** Integrated a recessed dark pill input (`rgba(15, 23, 42, 0.65)`) with an accent-blue focus ring into the card header to visually separate titles from notes.
- **To-Do Checkoff (`✓`):** Added a completion toggle to card headers that dims finished cards, strikes through titles, and applies an emerald completion tint.
- **Pin / Lock Toggle (`📌`):** Added position locking on cards to prevent accidental drags on mobile and anchor cards during **Declutter** auto-arrangement.
- **Custom Card Resizing & Default Reset (`↺`):** Added bottom-right corner drag resizing (desktop/touch) and two-finger pinch-to-resize directly on cards, paired with a dynamic `↺` header button to restore default dimensions.
- **Quick-Start Guide Modal:** Added a built-in tutorial modal explaining canvas gestures, pinning, resizing, and to-do mode.

### Changed
- **Mobile Drag Ergonomics:** Expanded card drag targets across the header and outer padding without interfering with text editing.

---

## [v1.01] & Pre-v1 Prototypes
### Added
- **Infinite Pan & Zoom Workspace:** Built the single-file (`index.html`) zero-dependency canvas (`#viewport` + `#world`) with desktop mouse/wheel and mobile single-finger pan / two-finger pinch-zoom.
- **Isolated Browser Persistence:** Implemented per-user `localStorage` state saving so each visitor gets an independent workspace.
- **Core Card & Overlap Mechanics:** Established card creation, color tag cycling, overlap detection, and initial **Declutter** auto-arrangement.
