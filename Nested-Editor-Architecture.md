# Nested Editor Architecture

The "In-Cell Editing" feature is powered by the **Nested Editor Pattern**. This involves spawning a lightweight, transient CodeMirror instance _inside_ the table cell that the user is interacting with.

## Concept

Instead of trying to make the `TableWidget` itself editable (contenteditable), which is fraught with browser inconsistencies, we overlay a real editor.

- **Scope**: The nested editor contains the **full document** content but is configured to "clip" or "narrow" its view to _only_ show the range of the active cell.
- **Virtualization**: To the user, it looks like they are editing the cell. In reality, they are editing a tiny viewport of a second editor instance synced to the first.

## Lifecycle

The lifecycle is managed by `contentScript/tableWidget/nestedEditorLifecycle.ts`.

1.  **Activation**:

    - User clicks a cell.
    - `TableWidget` calculates the cell range.
    - `setActiveCellEffect` is dispatched to the main state.
    - The lifecycle plugin sees the state change and mounts the `NestedEditor` ViewPlugin.

2.  **Mounting**:

    - `ensureSyntaxTree` is called (with timeout) to prevent FOUC (Flash of Unstyled Content).
    - The editor is mounted into the target `<td>`.
    - Focus is immediately transferred.

3.  **Deactivation**:
    - Occurs on: Click outside table, switching notes, or Source Mode toggle.
    - `clearActiveCellEffect` is dispatched.
    - The view plugin destroys the nested editor instance.

## Synchronization Logic

Keeping two editors in sync is the most complex part of the system.

### The Cycle

1.  **User types in Nested Editor**.
2.  `forwardChangesToMain` listener captures the transaction.
3.  It creates a corresponding transaction for the Main Editor.
4.  **Crucial**: This transaction is tagged with a `syncAnnotation`.
5.  Main Editor applies the transaction.
6.  `nestedEditorLifecyclePlugin` on the Main Editor sees a transaction.
7.  It checks for `syncAnnotation`.
    - **If present**: It ignores it (this change came from the nested editor).
    - **If absent**: It assumes this is an external change (e.g., authoritative sync, other plugin) and calls `applyMainTransactionsToNestedEditor` to push the change _down_ to the nested editor.

### Selection Sync

Since Joplin's toolbar icons and native formatting shortcuts (`Ctrl+B`, `Ctrl+I`, etc.) read from the **main editor's selection**, the nested editor must mirror its selection upward.

1.  `forwardSelectionToMain` listener watches nested editor selection changes.
2.  It dispatches a matching selection to the main editor (with `syncAnnotation` + `addToHistory: false`).
3.  The main editor's `nestedEditorLifecyclePlugin` can also push selection changes _down_ (e.g., after a Joplin-native command modifies the selection).

This bidirectional sync ensures:

- **Toolbar buttons** apply formatting to the correct text range.
- **Context menus** see the correct cursor position.
- **Joplin-native shortcuts** work seamlessly inside table cells.

### Undo/Redo History

The **Main Editor owns the undo history**. The nested editor never records its own history.

- **`addToHistory: false`**: All nested editor transactions use this annotation, preventing local history accumulation.
- **Intercepted Shortcuts**: `Ctrl+Z`, `Ctrl+Y`, and `Ctrl+Shift+Z` are intercepted in the nested editor keymap and forwarded to the main editor via `undo()` / `redo()` commands.
- **Cursor Management**: The lifecycle plugin intelligently handles cursor movement during undo/redo:
  - **Cell Switching**: If an undo operation moves the cursor to a different cell, the current nested editor closes and a new one opens for the target cell.
  - **Table Exit**: If an undo moves the cursor outside of any table, the nested editor closes and the main editor gains focus.
- **Smart Scroll Handling**: For simple in-cell edits, scroll position is preserved. For structural changes or cross-cell undo, the lifecycle plugin handles scrolling.

### Full Document Replacement (Sync)

When Joplin synchronizes a note (e.g., from another device or a mobile client), the entire document is replaced with a single transaction. This is detected by `isFullDocumentReplace()` which checks for a single change spanning `[0, doc.length]`.

The system responds to a full document replacement with a **multi-layered cleanup**:

1.  **Active Cell Cleared**: The `mainEditorGuard` detects the full replacement and dispatches `clearActiveCellEffect` to close the nested editor immediately.
2.  **Decorations Temporarily Cleared**: The `tableDecorationField` returns `Decoration.none` during the replacement to avoid parsing a stale/invalid syntax tree.
3.  **Rebuild Scheduled**: The `nestedEditorLifecyclePlugin` schedules a full rebuild of all table widgets via `requestAnimationFrame`, dispatching `rebuildAllTableWidgetsEffect` after the DOM settles.

This prevents stale document ranges from corrupting table state when external changes arrive.

### Boundary Enforcement

Protection against breaking the table structure operates on **both sides** of the editor relationship.

#### Nested Editor Side (`transactionPolicy`)

The `transactionPolicy` extension ensures the user can't break the table structure from within the cell.

- **Range Filter**: Rejects any edits that attempt to touch positions outside `[cellFrom, cellTo]`.
- **Newline Conversion**: Automatically converts `\n` and `\r` to HTML `<br>` tags to preserve multiline text while keeping the Markdown table structure intact.
- **Pipe Escaping**: Automatically escapes `|` characters to `\|` to prevent splitting the cell.

#### Main Editor Side (`mainEditorGuard`)

On Android, focus can unexpectedly shift back to the main editor during cell editing, causing Backspace or Delete keypresses to target the main editor's selection—potentially deleting table delimiter pipes and breaking the structure.

The `mainEditorGuard` is a transaction filter on the main editor that:

- **Blocks Out-of-Cell Edits**: Rejects any document changes that touch the active table but fall outside the active cell range.
- **Allows External Updates**: Changes that don't overlap the active table (e.g., other plugins updating metadata elsewhere) pass through.
- **Whitelists Sync Transactions**: Changes tagged with `syncAnnotation` (from the nested editor) are allowed.
- **Whitelists Structural Operations**: Table operations that dispatch `rebuildTableWidgetsEffect` are allowed.
- **Sanitizes Paste**: Context-menu paste operations that bypass the nested editor are sanitized (newlines → `<br>`, pipes escaped).

## Styling & Decoration

Since the nested editor is its own full CodeMirror instance, we don't get access to the main editor's extensions. We have to add our own extensions to the nested editor for parity:

- **GFM**: GitHub Flavored Markdown is enabled.
- **Custom Decorators**:
  - **Inline Code**: A plugin wraps backticked code in a styled border.
  - **Mark**: Highlights `==text==` syntax.
  - **Insert**: Underlines the `++text++` syntax.
