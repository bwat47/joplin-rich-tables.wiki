# Structural Commands

The plugin provides a suite of commands for modifying table structure (rows, columns, alignment). This page details the command flow from user action to Markdown serialization.

## Command Flow Overview

```
User Action (keyboard shortcut / toolbar)
         ↓
    tableCommands.ts          ← Command registration & dispatch
         ↓
  tableCommandSemantics.ts    ← Active-cell-aware operation logic
         ↓
 tableTransactionHelpers.ts   ← Parse, mutate, serialize, dispatch
         ↓
markdownTableManipulation.ts  ← Pure TableData transformations
```

## Layer Responsibilities

### 1. Command Entry Point (`tableCommands.ts`)

This file handles:

- **Joplin Command Registration**: Commands like `richTables.insertRowBelow` are registered with Joplin's command system.
- **Active Cell Validation**: Each command checks for an active cell before executing.
- **Target Cell Computation**: After mutation, determines which cell to re-activate (e.g., stay in current row, move to new row).

Key exports: `execInsertRowAbove`, `execDeleteRow`, `execMoveRowUp`, etc.

### 2. Semantic Layer (`tableCommandSemantics.ts`)

Provides active-cell-aware wrappers around raw table operations.

**Header-Row Semantics**:

- **Insert row before header**: Creates empty header; old header becomes first body row.
- **Insert row after header**: Inserts new body row at index 0.
- **Delete header**: Promotes first body row to header (blocked if only one body row exists).
- **Move header up**: No-op (can't move header above itself).

These rules ensure the table always has a valid structure.

### 3. Transaction Helpers (`tableTransactionHelpers.ts`)

Orchestrates the full mutation cycle via `runTableOperation()`:

1.  **Parse**: Slice table text from document, parse to `TableData`.
2.  **Mutate**: Call the `operation` function with table data and active cell.
3.  **Short-circuit**: If `operation` returns the same object (identity check), no changes are made.
4.  **Serialize**: Convert mutated `TableData` back to Markdown via `serializeTable()`.
5.  **Compute New Active Cell**: Determine the cell to re-activate using `computeActiveCellForTableText()`.
6.  **Dispatch**: Replace the table range in the document and update active cell state.

If `forceWidgetRebuild` is true, `rebuildTableWidgetsEffect` is dispatched to trigger a widget rebuild.

### 4. Table Manipulation (`markdownTableManipulation.ts`)

Pure functions that transform `TableData` structures:

| Function                                        | Purpose                                |
| ----------------------------------------------- | -------------------------------------- |
| `insertRow(table, rowIndex, where)`             | Insert empty row before/after index    |
| `deleteRow(table, rowIndex)`                    | Remove row (blocked if last body row)  |
| `insertColumn(table, colIndex, where)`          | Insert empty column before/after index |
| `deleteColumn(table, colIndex)`                 | Remove column (blocked if last column) |
| `swapRows(table, row1, row2)`                   | Swap two rows (for move up/down)       |
| `swapColumns(table, col1, col2)`                | Swap two columns (for move left/right) |
| `updateColumnAlignment(table, colIndex, align)` | Set column alignment                   |
| `serializeTable(table)`                         | Convert `TableData` to Markdown string |

## Serialization Details

`serializeTable()` produces minimal, consistent Markdown:

- **Padding**: One space after `|` and before `|` (e.g., `| cell |`).
- **No Pretty-Printing**: The serializer does not attempt pretty-printing or column width alignment—it produces compact, syntactically correct Markdown.
- **Alignment Syntax**: `:---` (left), `---:` (right), `:---:` (center), `---` (default).
- **Normalization**: Ragged tables are padded to consistent column counts before serialization.

## Rebuild Trigger

Structural edits dispatch `rebuildTableWidgetsEffect` with the table's `tableFrom` position. This triggers:

1.  `rebuildSingleTable()` in the decoration field.
2.  The affected table widget is destroyed and recreated.
3.  A new nested editor is opened at the computed target cell.

This is a **full table rebuild**—no row/column-level DOM diffing is performed.
