# NexusWeb Project Recap for Gemini

## Project Context

NexusWeb is a mobile-friendly visual workspace for turning freeform ideas into plans and lightweight tasks. It combines an infinite canvas, editable cards, directional relationships, onboarding, and local task tracking.

The current version is **v1.05**. The repository is clean, and the application is currently a zero-dependency, single-page, static project. `index.html` is the complete application and serves successfully with a local static web server.

## Current Architecture

- Main application: `index.html`
- Documentation: `README.md`
- Release history: `CHANGELOG.md`
- Brand and interface assets: `Assets/`
- Framework/build system: None
- Backend: None
- Account/authentication: None
- Data service: Browser `localStorage`
- Primary runtime technologies: HTML, CSS, JavaScript, SVG, Pointer Events, Canvas 2D text measurement
- Supported content: Mobile and desktop browsers
- Deployment model: Open `index.html` directly or host it as a static site

NexusWeb uses a viewport/world transform for pan and zoom, absolute-positioned DOM cards, SVG Bezier connection paths, SVG connection-label pills, and browser local storage for persistence.

## Implemented Features

### Canvas

- Infinite-style pan and zoom workspace
- Mouse, wheel, and touch gestures
- Desktop and mobile pointer support
- Multi-finger pinch zoom
- Camera centering and zoom controls
- Grid background
- 30-step in-memory undo history
- Reset/restore confirmations

### Cards

- Add, edit, move, resize, pin, color-tag, delete, and restore cards
- Title and notes are separate editable fields
- Dynamic card widths based on measured title text
- Minimum and maximum initial card widths
- Custom resizing by drag handle or touch pinch
- Reset custom card size
- Overlap highlighting and optional declutter/auto-arrangement
- Pinned cards remain fixed during dragging and decluttering

### Relationships

- Perimeter anchor ports on card edges
- One-to-many and many-to-one connections
- Nearest-anchor snapping when a connection is dropped elsewhere on a card
- Exact-anchor targeting when dropped on a specific anchor
- Anchor creation, moving, linking, and confirmed deletion
- Long-press and Shift-drag anchor repositioning
- Cubic Bezier connection lines
- Editable connection labels
- Movable connection label pills that reshape the curve
- Flip connection direction
- Unlink/remove connections

### Task and Workspace Management

- Card completion checkoff
- Completed cards leave the main canvas and appear in a menu drawer
- Restore completed cards or permanently delete them
- Live completed-item count
- Slide-over workspace drawer for completed items and board tools
- Declutter overlapping cards
- Confirmed reset to a three-card starter board
- Replayable five-card walkthrough
- Non-destructive reference walkthrough mode
- Restore original board and camera after reference walkthrough
- Backward-compatible local-storage migration

### Dictation

- `Dictate` control on each card
- Inserts recognized speech at the notes textarea cursor
- Start/stop control
- Microphone permission and supported browser required
- Uses the browser Web Speech Recognition API

### Onboarding and Help

- Five-card interactive walkthrough
- Plain-language, branching-and-converging walkthrough layout
- Walkthrough camera fitting
- `Let's Begin` transition to a clean three-card starter board
- Quick icon/control popover
- Full interactive guide
- Guide access from both the toolbar and workspace drawer

## Persistence and Compatibility

The board is stored only in the current browser's local storage:

- Stable board key: `nexusweb_user_board`
- Stable reference-backup key: `nexusweb_user_board_backup`
- Pre-import safety key: `nexusweb_user_board_pre_import_backup`

Legacy board and reference-backup keys from v1.04.1, v1.04, and v1.03.3 are checked and migrated once. This was designed to preserve boards across patch upgrades.

Board saves now include NexusWeb metadata: `app`, `schemaVersion`, and `updatedAt`. Human-readable JSON exports also include `exportedAt`. Imports validate the board structure, require confirmation, create a pre-import safety backup, record an undo checkpoint, and exit walkthrough mode before activation.

Important limitation: data does not automatically sync across browsers or devices, and clearing site data removes the saved board.

## Most Recent Release: v1.05

The latest release adds portable board backup and transfer:

- Added JSON export from Board Tools
- Added JSON import with file validation and confirmation
- Added automatic pre-import safety backups
- Added immediate undo support after imports
- Added board metadata for app identity, schema version, export time, and update time
- Reference walkthrough export uses the stashed real board
- Existing v1.04.1 boards remain backward-compatible

## Current Product Position

NexusWeb is currently a feature-rich visual notebook/prototyping tool that works without infrastructure. The main implementation is cohesive and usable, but the project is a single large `index.html` file and has no formal test suite, build pipeline, or automated validation.

The current app provides a strong foundation for:

- Brainstorming
- Project planning
- Lightweight task tracking
- Teaching simple workflows through spatial relationships
- Mobile-first idea capture

## Known Constraints and Risks

- No cloud sync or collaboration
- No account, sharing, permissions, or team workspaces
- No database or server-side backup
- No formal automated tests
- No package/build configuration
- Single-file maintainability risk
- Speech recognition support varies by browser
- Browser storage can be cleared or unavailable
- Undo is memory-only and resets after reload
- Board migration logic is extensive and should be regression-tested
- Browser-only security and privacy behavior should be documented clearly

## Ideas for the Next Iteration

Please help evaluate and shape the next iteration. We have room to improve the product, but we need to prioritize, avoid feature bloat, and preserve the app's simple no-account/no-backend model.

Potential areas for discussion:

1. Expanded export and sharing:
   - JSON backup and import (implemented in v1.05)
   - Markdown outline
   - Board image/PDF export
   - Portable sharing format

2. Collaboration and sharing:
   - Read-only share links
   - Snapshot sharing
   - Optional cloud sync
   - Conflict resolution

3. Product information architecture:
   - Search across cards
   - Tags and filters
   - Board sections or grouping
   - Multiple boards/projects

4. Task workflow:
   - Due dates
   - Priorities
   - Checklists inside cards
   - Timeline/list views
   - Optional completed-history

5. Card and connection enhancements:
   - Rich text or Markdown
   - Card templates
   - Connection types
   - Relationship direction semantics
   - Bulk selection and multi-edit

6. Engineering modernization:
   - Split the monolithic HTML into maintainable modules
   - Add a small framework/build setup only if it improves maintainability
   - Introduce automated browser and unit tests
   - Add accessibility improvements
   - Add schema/version validation for saved boards

## Gemini Discussion Prompt

Please review this project recap and act as a senior product and software architect. I want to plan the next iteration of NexusWeb.

First, identify the strongest next features for the current stage of the product. Consider that NexusWeb is intentionally a simple, static, no-account, no-backend application. Avoid proposals that would force unnecessary infrastructure unless the benefit clearly outweighs the complexity.

Then produce:

1. A prioritized next-release roadmap
2. A recommended MVP scope for v1.05
3. A list of features that should wait
4. Engineering risks and technical debt
5. A suggested architecture for the next iteration
6. A migration and persistence strategy for existing v1.04.1 boards
7. A focused testing plan for the highest-risk interactions
8. A concise implementation sequence, with dependencies

Please challenge assumptions, point out missing product requirements, and ask only the questions that materially change the recommendation.
