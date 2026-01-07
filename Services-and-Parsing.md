# Services and Parsing

Behind the visual components lie the services responsible for parsing Markdown and rendering HTML.

## Markdown Rendering Service

The `MarkdownRenderService` (`contentScript/services/markdownRenderer.ts`) is responsible for converting cell content from Markdown syntax to renderable HTML.

### Architecture

- **Integration**: The service uses `postMessage` to send markdown content to the main plugin process, which then executes Joplin's `renderMarkup` command. This ensures full parity with Joplin's native rendering (plugins, themes, etc.).
- **Async Processing**: Rendering happens asynchronously to prevent UI freezing during bulk updates.
- **Caching**: To avoid re-rendering unchanged cells, a **FIFO Cache** (First-In-First-Out) with a capacity of 500 entries stores the HTML output for given Markdown strings.
- **Sanitization**: All output is passed through `DOMPurify`.
- **Footnotes**: Since `markdown-it-footnote`'s auto-numbering breaks in isolated cell rendering, footnotes are handled via regex post-processing. Literal `[^label]` markers are replaced with styled superscript links that mimic the native behavior.

## Parsing Logic

The plugin needs to understand the table structure intimately to perform operations like "Insert Column". This is handled by `markdownTableRowScanner.ts` and related models.

### Architecture

1. Lezer detects table blocks (Table/TableRow nodes)
2. Row Scanner detects cell boundaries (lezer doesn't provide TableCell nodes for empty cells, and this allows us to treat all cells uniformly vs having to infer empty cells).

#### Row Scanner

The scanner iterates through a line of text to identify cell boundaries.

- **Pipe Detection**: It looks for the pipe character `|`.
- **Escaping**: It respects backslashes, ignoring `\|` so that escaped pipes are treated as content, not delimiters.
- **Output**: Returns an array of cell objects, each containing the `content`, `start` (column index), and `end` (column index) positions.

## Context Injection

One of the challenge of isolated cell rendering is losing the document context. For example, reference-style links (`[text][id]`) depend on definitions found elsewhere in the document.

### Solution

The plugin uses a `StateField` in `documentDefinitions.ts` to scan the **entire document** for:

1.  **Reference Definitions**: `[id]: http://url`

### Injection

When a cell is rendered, this global definition map is "injected" or appended to the cell's markdown payload. This allows the Markdown renderer to resolve the references correctly, even though the cell is being rendered in isolation.

**Note**: To prevent recursion loops or rendering errors, referencing syntax inside the cell itself is carefully handled or ignored during this injection process.
