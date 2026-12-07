# NexusWeb (v1.03.2)

NexusWeb is a mobile-first, infinite visual workspace designed to bridge freeform brainstorming and structured to-do workflows. It combines movable multi-use anchor ports, interactive connection labeling, card pinning, custom/pinch resizing, and a progressive two-stage onboarding experience—all backed by isolated per-user `localStorage`.

---

## Core Features & Mechanics

### 1. Card Design & Editing (Option A Inset Pill Title)
* **Inset Pill Title Box:** Card titles live inside a recessed dark pill field in the card header with a glowing blue focus ring while editing, keeping titles distinct from the body notes area below.
* **New Card Prompt:** Newly created cards display a temporary topic prompt placeholder until edited.
* **Dynamic Title-Aware Initial Width:** Cards calculate their initial width based on title length (clamped cleanly between `285px` and `440px`) so titles and header action buttons remain legible without clipping on load.
* **Color Coding:** Each card includes a clickable color indicator dot to cycle through semantic tags.

### 2. Movable Multi-Use Anchor Ports & Smart Snapping
* **Multi-Connection Branching:** A single anchor port can support multiple outgoing or incoming connections, making it easy to build branching idea maps or multi-input convergence flows.
* **Smart Target Snapping:** Dragging from an anchor port and dropping *anywhere* onto a target card automatically snaps to the **nearest pre-existing anchor** on that card (calculated via Euclidean distance from the source anchor). If the target card has no anchors yet, one is created on the nearest perimeter edge.
* **Adding & Sliding Anchors:**
  * Add extra anchor ports using the **⊕** button in a card's header or by double-clicking/tapping a card's perimeter.
  * Slide an existing anchor port smoothly around a card's border by **holding/long-pressing** (or **Shift+dragging**) the port.

### 3. Interactive Connection Lines
* **Midpoint Pill Badges:** Every connection renders a cubic Bezier curve with an interactive midpoint badge (`•••` or custom label).
* **Inline Editing:** Tapping a line or its midpoint pill opens a quick editor to **label the relationship** (e.g., *Next Step*, *Branch Idea A*, *Converge*), **flip arrow direction** (`⇄ Flip`), or **unlink** (`Unlink ✕`).

### 4. To-Do Mode & Slide-Over Workspace Drawer (`☰ Menu`)
* **Completed Task Toggle (`✓`):** Marking a card complete dims its card styling, strikes through its title, and files it into the **Completed** checklist without deleting your notes.
* **Slide-Over Menu Drawer:** Houses:
  * **Quick Guide Entry (`? Guide & Icons`)** right near the top so help is never buried.
  * **Completed Checklist Tab:** Review finished items, restore them back to active status (`↩ Restore Active`), or delete them.
  * **Board Tools Tab:** Replay the walkthrough, **Declutter** overlapping unpinned cards, or reset to the starter template.

### 5. Pinning, Custom Resizing & History Controls
* **Pin / Lock (`📌`):** Locks a card in place on the canvas and excludes it from **Declutter** auto-arrangement.
* **Mobile-Friendly Dragging & Pinch-to-Resize:** Drag unlocked cards smoothly from their header or border edge; resize width and height via **two-finger pinch** directly on a card or by dragging the **bottom-right corner handle**.
* **Default Size Minimize (`↺`):** Whenever a card's dimensions differ from its default size, a `↺` button appears in the card header to snap it back with one tap.
* **Top Control Bar:** Keeps everyday actions front and center—`☰ Menu`, `+ New Card`, `↶ Undo`, zoom controls (`-` / `100%` / `+`), `Center`, `?` quick-help icon legend, and `Reset`.
* **Isolated Browser Storage:** State persists per user in `localStorage` (`nexusweb_user_board_v1_03_2`) with an in-memory undo stack (`↶ Undo`).

---

## Evolution from Early Prototypes to v1.03.2

* **Pre-v1 & v1.01–v1.02 Foundations:** Established the dark infinite pan/zoom canvas, core card CRUD, completed task concept, pinning, and custom/pinch resizing with a default-size reset option.
* **v1.03 Architecture Shift:** Moved away from basic keyword/tap-only linking toward **movable multi-use anchor ports** with **nearest-anchor smart snapping**, clickable line pills for **labeling/flipping/unlinking**, a **slide-over drawer** for completed tasks and tools, and **Undo / Reset** in the top bar.
* **v1.03.1 Usability & Clarity Polish:** Turned the initial board into a visual guide, added a top-bar `?` quick-help popover and prominent menu guide access, standardized card proportions, and introduced a clearer **⊕** add-anchor icon.
* **v1.03.2 Onboarding & Spacing Refinements:**
  * Widened spacing between starter cards so connection curves and midpoint label pills remain clear and unobscured.
  * Added title-length-aware initial card widths.
  * Expanded the walkthrough into a **5-card progressive flow with multi-link idea branching** from a shared anchor.
  * Added a **"Let's Begin →"** transition bar that moves users from the interactive walkthrough into a clean **3-card starter workspace template** when they are ready to start building.

---

## Running & Testing Locally

Because NexusWeb is a self-contained single-file web application (`index.html`), no build step or backend server is required:

1. Open `index.html` directly in a desktop or mobile browser (or serve it via any static web host / GitHub Pages).
2. Pan by dragging empty canvas space; zoom with mouse wheel or two-finger pinch.
3. Click **"Let's Begin →"** on the walkthrough bar to switch to the clean starter board, or use **Reset** / **Menu → Board Tools** anytime to switch templates.
