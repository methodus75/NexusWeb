# NexusWeb

**Current version:** v1.07

NexusWeb is a mobile-friendly visual workspace for turning freeform ideas into clear plans. It brings brainstorming and lightweight task management together on an open canvas, so you can arrange thoughts spatially, show how they relate, and keep track of what needs to happen next. A compact toolbar keeps the core controls and NexusWeb mark visible while you work.

## What You Can Do

- **Shared link branches:** Tap a connection label and choose **Add branch** to connect more cards from that shared topic label without repeating its text. Click an individual branch to remove it, or click the label to unlink the whole relationship.
- **Capture and organize ideas:** Create cards for notes or tasks, arrange them on an infinite canvas, and use colors to group related items. Card widths account for title text and header controls, including on starter and walkthrough cards.
- **Dictate card notes:** Tap **Dictate** in a card's notes area to insert speech as text at the cursor. Tap it again to stop dictating. This uses browser speech recognition, so it requires microphone permission and a supported browser.
- **Show relationships:** Connect cards to map sequences, branches, and converging ideas. Use **⊕** to add an anchor in the most open spot along a card edge. Drag an anchor onto another card to connect; drop directly on an existing anchor to choose it, or drop elsewhere on the card to snap to the nearest anchor. Hold an anchor for about 200ms before dragging to reposition it, or use **Shift+drag**. Tap an anchor for **Move**, **Link**, and **Delete** actions; Move arms immediate sliding, Link lets you choose a target card, and Delete confirms before removing the anchor and any attached links. Drag a connection label pill to move it and reshape the curve between its cards.
- **Plan and track work:** Tap **✓** to grey cards on the canvas, then use **File** to move them into **☰ Menu → Completed**. Restore or delete filed cards from the drawer, and pin important cards in place.
- **Search the board:** Use **Search** or **Ctrl/Cmd+K** (`/` also opens search) to find card titles, notes, colors, or connection labels, then step through matches.
- **Grey before filing:** Tap **✓** to grey a card in place. Tap **✓** again to restore it, or use **File** to confirm moving it into **☰ Menu → Completed**.
- **Share and see what's new:** Copy a clean NexusWeb app link from Board Tools or open the in-app What's New / Changelog.
- **Shape your workspace:** Move and resize cards, zoom and pan around the board, center the view on all active cards, and declutter overlapping cards when needed.
- **Back up and transfer boards:** In **☰ Menu → Board Tools**, choose **Export Board** to save your board as a file for backup or to move it between your PC and phone. Choose **Import Board** to load a saved board file. NexusWeb asks before replacing your current board and keeps a safety copy in your browser.
- **Get started with guidance:** Follow a concise, step-by-step walkthrough to learn cards, connections, and task tools, then switch to a clean starter board. On typical desktop screens, the initial view frames all five walkthrough cards in a branching-and-converging layout. Replaying it from an existing board opens a reference copy that you can leave with **Back to My Board**. An in-app guide explains the controls.
- **Work across devices and input types:** Use mouse and keyboard on desktop or touch gestures on mobile.

## Getting Started

Open `index.html` in a modern desktop or mobile browser. No installation, build step, account, or backend service is required. You can also host the file on a static web host.

Use **New Card** to add an idea or task. Drag cards to arrange them, connect them to show relationships, and use the menu for completed items and board tools. The in-app guide covers the available controls and gestures.

## Your Board Data

NexusWeb saves the board in the browser's local storage on the device where you use it. The board does not automatically sync between browsers or devices. Clearing the browser's site data may remove the saved board.

Use **Export Board** to save a file for backup or to move your board to another PC or phone. Use **Import Board** to load a saved board file; NexusWeb checks the file, asks before replacing your current board, keeps a safety copy in your browser, exits walkthrough mode if needed, and lets you undo the import immediately.

See [CHANGELOG.md](./CHANGELOG.md) for the project's release history.
