# Architecture Overview

The Rich Tables plugin is built on the **CodeMirror 6 (CM6)** architecture standard in Joplin. It operates by replacing Markdown table syntax with an interactive `TableWidget` decoration, which hosts its own state and sub-editors.

## High-Level Design

The system can be visualized as a hierarchy of editors:

1.  **Main Editor (CodeMirror)**: The host environment. It parses the document and identifies table ranges.
2.  **Table Widget**: A "Block Decoration" that replaces the raw Markdown text of a table. It renders the HTML table grid.
3.  **Nested Editor (In-Cell)**: A transient, lightweight CodeMirror instance that is spawned inside a `<td>` when editing is triggered.

## Core Components

The following table outlines the key files and their responsibilities within the codebase.

| Component     | File Path                                             | Purpose                                                                                 |
| :------------ | :---------------------------------------------------- | :-------------------------------------------------------------------------------------- |
| **Wiring**    | `contentScript/tableWidget/tableWidgetExtension.ts`   | Main entry point; connects plugins, styles, and commands.                               |
| **Rendering** | `contentScript/tableWidget/TableWidget.ts`            | Handles the HTML rendering of the table and maps click events to cell coordinates.      |
| **Lifecycle** | `contentScript/tableWidget/nestedEditorLifecycle.ts`  | Manages the open/close state of nested editors and synchronization triggers.            |
| **Styles**    | `contentScript/tableWidget/tableStyles.ts`            | CSS-in-JS styles for the widget to ensure theme consistency.                            |
| **Editor**    | `contentScript/nestedEditor/nestedCellEditor.ts`      | The ViewPlugin that actualizes the nested editor lifecycle.                             |
| **Parsing**   | `contentScript/tableModel/markdownTableRowScanner.ts` | Shared logic for detecting pipe delimiters and handling escaped characters.             |
| **Toolbar**   | `contentScript/toolbar/tableToolbarPlugin.ts`         | Floating UI toolbar for quick actions (add/remove rows, add/remove columns, alignment). |

## Data Flow

### 1. Detection Phase

The main editor uses a `ViewPlugin` to scan the document syntax tree. When a table block is detected (via Lezer), it's replaced by a `TableWidget`.

### 2. Interaction Phase

When a user clicks a cell:

1.  `TableWidget` calculates the exact row/column.
2.  It dispatches an effect to the main editor state to set the `ActiveCell`.
3.  The `nestedEditorLifecycle` plugin observes this state change and mounts a `NestedEditor` inside the target cell.

### 3. Synchronization Phase

As the user types in the nested editor:

- **Local Updates**: The nested editor updates its own DOM immediately.
- **Sync to Main**: Changes are forwarded to the main editor's document via a transaction.
- **Loop Prevention**: A special reference-equal annotation marks these transactions to prevent them from triggering a re-render/re-sync cycle.

See [[Nested-Editor-Architecture]] for a deep dive into the synchronization logic.
