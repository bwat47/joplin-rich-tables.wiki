# Welcome to the Rich Tables Wiki

**Rich Tables** is a Joplin plugin that transforms Markdown tables into interactive, editable HTML tables within the editor. It leverages CodeMirror 6 to provide a seamless editing experience while maintaining the underlying Markdown source.

## Key Goal

**Interactive HTML tables in Markdown with in-cell editing.**
The plugin aims to bridge the gap between raw Markdown table editing and the ease of use found in rich text editors, without sacrificing the portability and control of Markdown.

## Core Features

- **WYSIWYG-like Editing**: Tables are rendered as interactive widgets.
- **In-Cell Editing**: Click a cell to edit its content in an isolated, nested editor.
- **Structural Controls**: Add/Delete rows and columns via keyboard shortcuts, context menus, or a floating toolbar.
- **Performance**: Optimized for large documents using selective rebuilding, DOM reuse, and height caching.
- **Source Mode**: Toggle between the interactive table view and raw Markdown for fine-grained control.

## Documentation Navigation

- **[[Architecture]]**: High-level system design, core components, and data flow.
- **[[Table-Display]]**: How tables are detected, rendered, and optimized.
- **[[Nested-Editor-Architecture]]**: Deep dive into the "Nested Editor" pattern used for in-cell editing.
- **[[Interaction-and-Navigation]]**: Keyboard shortcuts, selection logic, and navigation behavior.
- **[[Structural-Commands-and-Serialization]]**: Row/column operations, command flow, and Markdown serialization.
- **[[Services-and-Parsing]]**: Markdown rendering, parsing logic, and context injection.
