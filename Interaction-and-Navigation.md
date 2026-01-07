# Interaction and Navigation

The user experience of the Rich Tables plugin is designed to feel like a native rich text table editor. This page details the logic behind navigation, selection, and structural commands.

## Keyboard Navigation

Since the "cells" are actually separate editor instances (or just HTML `<td>` elements when inactive), standard cursor movement doesn't work out of the box. We intercept key events to simulate natural navigation.

| Key                 | Action        | Logic                                                                                                                               |
| :------------------ | :------------ | :---------------------------------------------------------------------------------------------------------------------------------- |
| **Tab**             | Next Cell     | Moves focus to the next cell. If at the end of a row/column, it creates a new row.                                                  |
| **Shift+Tab**       | Previous Cell | Moves focus to the previous cell.                                                                                                   |
| **Enter**           | Cell Below    | Moves focus to the cell directly below. Creates a new row if on the last row.                                                       |
| **ArrowLeft/Right** | Navigate Cell | Moves caret within the cell. At the boundary (start/end of text), it jumps to the prev/next cell.                                   |
| **ArrowUp/Down**    | Navigate Line | Moves caret vertically within the cell (active line wrapping). At the visual top/bottom boundary, it jumps to the cell above/below. |

### Scrolling

When navigating via keyboard, the plugin ensures the target cell is visible. If the cell is outside the viewport, `scrollIntoView` is called automatically.

### Navigation Lock

Rapid keyboard navigation (holding Tab/Enter/Arrows) can cause race conditions: a new navigation request may fire before the previous cell has finished mounting its nested editor and receiving focus.

The **`navigationLock`** module prevents this:

1.  **Acquire Lock**: Before navigating, `acquireNavigationLock()` is called. If already locked, the navigation is rejected.
2.  **Complete Navigation**: The lock is held while state is dispatched, the nested editor mounts, and focus transfers.
3.  **Release Lock**: `releaseNavigationLock()` is called (via `onFocused` callback) after focus completes.
4.  **Safety Timeout**: If the lock isn't released within 1 second (e.g., view disconnects, error thrown), it auto-releases to prevent deadlock.

The lock also supports a **pending callback** mechanism for cases like row creation, where the navigation initiator can't directly pass the `onFocused` callback.

## Selection Logic

Handling selection is tricky because there are two active "selections" at any given time: the hidden main editor selection and the visible nested editor selection.

### Bubbling

- **Nested -> Main**: When you select text in the cell, the plugin maps that selection range to the corresponding range in the main document. This allows Joplin's native toolbar buttons (Bold, Italic, Link) to work on the selected text.
- **Mobile Note**: On Android, toolbar actions can steal focus. A defensive "focus guard" watches for this and reclaims focus for the nested editor to prevent the keyboard from closing.

## Structural Commands

The plugin provides a suite of commands for modifying the table structure. These are accessible via keyboard shortcuts or the floating toolbar.

### Shortcuts

- **Insert Row Above/Below**: `Alt + Shift + Up` / `Down`
- **Insert Column Left/Right**: `Alt + Shift + Left` / `Right`
- **Delete Row**: `Alt + Shift + D`
- **Delete Column**: `Ctrl + Alt + Shift + D`
- **Move Row Up/Down**: `Alt + Up` / `Down`
- **Move Column Left/Right**: `Alt + Left` / `Right`
- **Align**: `Ctrl + Alt + Arrow Keys` (Left/Right/Up for Center)

### Floating Toolbar

A contextual toolbar appears near the top or bottom of the table widget (positioned by `@floating-ui/dom`). It offers click access to table actions such as Insert/Delete Row/Column, Move Row/Column and Align Left/Center/Right.

## Mouse Interaction

- **Links**: Clicking a Markdown link (`[text](url)`) inside a cell executes `joplin.commands.execute('openItem', url)`.
- **Anchors and Footnotes**: Clicking an anchor link (`#heading`) or footnotes intercepts the navigation and scrolls the main editor to the target section using `scrollToAnchor`.
