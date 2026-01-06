# Table Display

The core visual component of the Rich Tables plugin is the **Table Widget**. This page details how tables are detected, rendered, and optimized for performance.

## Rendering Strategy

### Detection

The plugin uses a **Lezer syntax tree** scanner to detect Markdown tables.

- **Replacement**: Identified table ranges are replaced with a `Decoration.replace({ widget, block: true })` via a CodeMirror `StateField`.

### Widget Structure

Tables are rendered as widgets. Editing is handled by overlaying a nested editor on top of the cell.

- **Lookup**: The system uses `posAtDOM()` to locate table widgets.
- **Container**: Wide tables automatically scroll horizontally within the widget container.

## Optimizations

Rendering large tables can be expensive, so the plugin employs several optimization strategies:

### 1. Selective Rebuilding

- **Structural Edits**: Adding/deleting rows or columns triggers `rebuildSingleTable()`, which re-renders the affected table widget. The rebuild is a **full table rebuild**—no row or column-level DOM diffing is performed. The entire table HTML is regenerated and replaced.
- **In-Cell Edits**: These **do not** trigger a widget rebuild. Instead, decorations are mapped to preserve the existing nested editor DOM.
- **Sync Transactions**: Updates coming from the nested editor (syncing content to the main doc) explicitly skip rebuilds.

### 2. DOM Reuse

Edits occurring outside the active table trigger a rebuild of all table decorations to keep positions in sync. However, the underlying DOM nodes are reused if the table content hash matches, preventing unnecessary reflows.

### 3. Height Estimation Pipeline

To prevent scroll jumping (layout shift), the widget uses a multi-layered approach to provide accurate heights to CodeMirror.

#### Heuristic Estimation

Before a table is rendered, a heuristic estimator (`estimateTableHeight`) calculates an approximate height based on:

- Number of rows
- Text length per cell (estimating line wrapping)
- Presence of images

#### ResizeObserver

After the table renders (especially after async markdown-to-HTML conversion), a `ResizeObserver` watches the widget's actual dimensions. When the height changes:

1. It triggers `view.requestMeasure()` to notify CodeMirror.
2. It updates the **LRU Cache** (200 entries) with the measured height.

This eliminates race conditions between async rendering and CodeMirror's coordinate system.

#### Height Cache

- **Hybrid Lookup**: The cache stores heights under two keys—table position and content hash. This allows lookups to succeed whether the table moved (position changed but content same) or the content changed (hash changed but position same).
- **Lifecycle**: Heights are measured on mount, after async rendering, and on destroy.

#### Cell-Level Scrolling (`coordsAt`)

The widget implements CodeMirror's `coordsAt()` method to return the bounding rectangle of the cell containing a given document position. This enables precise scrolling to specific cells during keyboard navigation, rather than just scrolling to the table bounds.

## Display Modes

### Source Mode

- **Trigger**: `Ctrl+Shift+/` or the toggle button in the toolbar.
- **Behavior**: Disables the decoration field, revealing the raw Markdown for all tables in the document.
- **Safeguards**: Automatically closes any active nested editor to prevent state corruption.

### Search Override

- **Trigger**: Opening the Joplin search panel (`Ctrl+F`).
- **Behavior**: Forces all tables into raw Markdown mode.
- **Purpose**: Allows native search highlighting to work correctly on the underlying Markdown text, which would otherwise be hidden by the widget.

## Cell Rendering

Content within cells is rendered as HTML using Joplin's `renderMarkup` service.

- **Async Rendering**: Rendering is asynchronous to avoid blocking the main thread.
- **Caching**: Rendered HTML is cached with a FIFO eviction policy (500 entries).
- **Sanitization**: `DOMPurify` is used to sanitize output.

## Structural Change Serialization

When structural commands modify the table (insert/delete row, insert/delete column, move row, swap columns, alignment changes), the changes are serialized back to Markdown.

### Process

1.  **Parse**: The current table Markdown is parsed into a `TableData` structure (headers, alignments, rows).
2.  **Mutate**: Pure functions in `markdownTableManipulation.ts` transform the `TableData` (e.g., `insertRow()`, `deleteColumn()`, `swapRows()`).
3.  **Serialize**: `serializeTable()` converts the modified `TableData` back to a Markdown string with minimal formatting (one space padding around cell content).
4.  **Dispatch**: The new Markdown replaces the original table range in the main editor document.

### Design Notes

- **Normalization**: Before mutation, `normalizeTableColumns()` pads ragged tables to consistent column counts.
- **Minimal Formatting**: The serializer does not attempt pretty-printing or column width alignment—it produces compact, syntactically correct Markdown.
- **Alignment Preservation**: Column alignments (`:---`, `---:`, `:---:`) are preserved through the round-trip.
