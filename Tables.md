# Tables

Tables are available from **2.1.0** in the native iOS and Android editor and viewer. They support rich cell content, header cells, merged cells, row and column commands, column widths, rectangular selections, clipboard operations, and Yjs collaboration.

Table support is opt-in: add table nodes to the schema **before creating the document handle**, and give the same schema to viewers and collaboration peers. The built-in schemas remain table-free until extended.

## Enable tables

This complete editor starts with a two-column table and a paragraph after it. Long-press inside the table to access native table actions.

```tsx
import { useEffect, useMemo } from 'react';
import {
    createNativeEditorDocumentHandle,
    defaultSchema,
    EditorStyleSheet,
    RichTextEditor,
    withTablesSchema,
} from '@apollohg/react-native-rich-text-editor';

const tableSchema = withTablesSchema(defaultSchema);
const TABLE_BOTTOM_MARGIN = 16;
const EDITOR_HEIGHT = 320;
const initialHtml = `
    <table>
        <tr><th><p>Item</p></th><th><p>Quantity</p></th></tr>
        <tr><td><p>Apples</p></td><td><p>3</p></td></tr>
    </table>
    <p>Notes after the table.</p>
`;

const theme = EditorStyleSheet.create({
    table: { marginBottom: TABLE_BOTTOM_MARGIN },
});

export function TableEditor() {
    const documentHandle = useMemo(
        () => createNativeEditorDocumentHandle({
            schema: tableSchema,
            initialization: { type: 'localHtml', html: initialHtml },
        }),
        [],
    );

    useEffect(() => () => documentHandle.destroy(), [documentHandle]);

    return (
        <RichTextEditor
            documentHandle={documentHandle}
            heightBehavior="fixed"
            style={{ height: EDITOR_HEIGHT }}
            theme={theme}
        />
    );
}
```

Schema configuration belongs to the handle, not to a `RichTextEditor` prop. See [Getting Started](Getting-Started) for document ownership and [Installation](Installation) for native builds.

### ProseMirror, Tiptap, and custom names

`withTablesSchema(schema, options?)` appends the four table node roles without mutating the input. The default naming preset is `prosemirror`; it is not inferred from the base schema.

| Role | ProseMirror preset | Tiptap preset |
| --- | --- | --- |
| Table | `table` | `table` |
| Row | `table_row` | `tableRow` |
| Cell | `table_cell` | `tableCell` |
| Header cell | `table_header` | `tableHeader` |

For stored Tiptap content, choose both the compatible base schema and the table naming preset explicitly:

```ts
import {
    tiptapCompatibleSchema,
    withTablesSchema,
} from '@apollohg/react-native-rich-text-editor';

const tableSchema = withTablesSchema(tiptapCompatibleSchema, { preset: 'tiptap' });
```

Custom names use `options.names: { table, row, cell, headerCell }`. All four names must be nonempty and unique. A matching complete set is reused; conflicting names or an incomplete set throw. The schema uses `tableRole` to identify each node's table behavior, so commands do not depend on a particular spelling.

You can compose table support with the image, mention, and atom schema helpers. Keep the resulting schema stable for the document lifetime. See [Schema Customization](Schema-Customization).

## Insert and change a table

Use the mounted editor ref's asynchronous `runTableCommand()` method. Commands act on the current document and selection; await completion before issuing a dependent command.

```ts
import type { RichTextEditorRef } from '@apollohg/react-native-rich-text-editor';

const TABLE_ROWS = 3;
const TABLE_COLUMNS = 3;

export async function insertTable(editor: RichTextEditorRef): Promise<void> {
    await editor.runTableCommand({
        type: 'insertTable',
        rows: TABLE_ROWS,
        columns: TABLE_COLUMNS,
        withHeaderRow: true,
    });
}

export async function addRowBelow(editor: RichTextEditorRef): Promise<void> {
    await editor.runTableCommand({ type: 'addTableRow', side: 'after' });
}
```

Omitting insertion options creates a **3 × 3 table with a header row**. Insertion requires a supported collapsed text selection outside an existing table. Place the caret where the table should be inserted; an existing cell rectangle is a different selection kind.

Available actions include inserting/deleting rows and columns, selecting whole rows or columns, toggling headers, merging/splitting cells, clearing cell contents, deleting the table, and moving to an adjacent cell. See [Tables Reference](Tables-Reference#commands) for every command and its fields.

Cell contents can contain schema-valid paragraphs, headings, lists, blockquotes, code blocks, images, mentions, and registered custom atoms. Supply the corresponding schema extensions and view registrations as for content outside a table. Imported nested tables are preserved and rendered, but native editing inside a nested table is read-only.

### Selection and availability

A caret inside cell text is a `text` selection. A rectangular cell selection has the shape `{ type: 'cell', anchorCell, headCell }`; its anchors are **engine document positions of cells**, not row/column indexes or text offsets.

Selection commands are also available through `runTableCommand()`:

```ts
import type { RichTextEditorRef } from '@apollohg/react-native-rich-text-editor';

export async function selectCellRectangle(
    editor: RichTextEditorRef,
    anchorCell: number,
    headCell: number,
): Promise<void> {
    await editor.runTableCommand({ type: 'selectTableCells', anchorCell, headCell });
}
```

Use the latest engine selection and document positions. Positions captured before another edit or remote update can become stale.

`onActiveStateChange` exposes command availability in `state.commands`. For example, `mergeTableCells` requires a rectangle containing multiple complete cells; a rectangle that cuts through an existing span is refused. `splitTableCell` requires one spanned cell. The built-in table menus use this availability to enable actions.

Availability is a snapshot, so a command may still be refused if the selection or document changes before it executes. `runTableCommand()` rejects with typed errors, including `NativeEditorOperationError` with `COMMAND_NOT_APPLICABLE` or `REVISION_MISMATCH`. Handle these at the call site; obtain current state before deciding whether to issue a new command. See [Production Limits and Errors](Production-Limits-and-Errors).

## Native menus and custom toolbars

On iOS and Android, leaving `tableToolbar` unset uses native long-press edit menus for table actions. `showToolbar` configures the ordinary formatting toolbar separately.

- `tableToolbar={false}` disables the table-action UI; programmatic commands remain available.
- A `tableToolbar` render function replaces the default table-action presentation with a React overlay. The host measures and positions it around the current cell selection and visible keyboard-safe region.
- `tableToolbar={true}` is not a supported value.

To opt into the supplied React table toolbar:

```tsx
import {
    RichTextEditor,
    TableToolbar,
    type NativeEditorDocumentHandle,
} from '@apollohg/react-native-rich-text-editor';

export function EditorWithReactTableToolbar({
    documentHandle,
}: { documentHandle: NativeEditorDocumentHandle }) {
    return (
        <RichTextEditor
            documentHandle={documentHandle}
            tableToolbar={(state) => <TableToolbar {...state} />}
        />
    );
}
```

The editor host handles visibility and placement. Return the toolbar content during the initial hidden measuring render so the host can measure its actual size.

For custom controls, use `state.commands` for enabled states, `state.run(command)` for execution, and `state.reportError(error)` for failures you want sent to the document's error channel. The state checks the current selection identity before running an action. See [Tables Reference](Tables-Reference#table-toolbar).

## Style tables and add spacing

`theme.table` configures native grid appearance and outer margins. It is a configuration object rather than an element-style array. Typography inside cells still uses the ordinary `text`, `paragraph`, heading, list, and other document styles.

```ts
import { EditorStyleSheet } from '@apollohg/react-native-rich-text-editor';

const TABLE_MIN_COLUMN_WIDTH = 96;
const TABLE_CELL_PADDING = 10;
const TABLE_BORDER_WIDTH = 1;
const TABLE_BOTTOM_MARGIN = 20;

const theme = EditorStyleSheet.create({
    table: {
        minColumnWidth: TABLE_MIN_COLUMN_WIDTH,
        cellPadding: TABLE_CELL_PADDING,
        borderWidth: TABLE_BORDER_WIDTH,
        borderColor: '#cbd5e1',
        headerBackgroundColor: '#f1f5f9',
        selectionColor: 'rgba(59, 130, 246, 0.2)',
        resizeHandleColor: '#2563eb',
        marginBottom: TABLE_BOTTOM_MARGIN,
    },
});
```

**Use `marginBottom` to separate the next paragraph from the bottom of a table.** It adds layout spacing; it does not create editable content. Include an actual paragraph after the table when users need a place to type there, as in the first example.

All standard margin shorthands are supported: `margin`, `marginHorizontal`, `marginVertical`, and the four `margin*` edges. Explicit edges override axis/all-edge shorthands. Table appearance and margins are local presentation and do not alter exported HTML/JSON or collaboration schema identity.

Tables wider than the available view have native horizontal scrolling. The editor's `tableDirection="ltr"` or `"rtl"` prop overrides its table layout direction; leaving it unset uses the native direction. This prop controls presentation and is not a node-name or schema option.

See [Tables Reference](Tables-Reference#table-appearance) for defaults and validation, and [EditorTheme Reference](EditorTheme-Reference) for the rest of the theme.

## HTML, JSON, and clipboard

Tables use the normal content APIs: initialize with `localHtml`/`localJson`, read `getContent()`/`getContentJson()`, or persist `onContentChange`/`onContentChangeJSON` results. No separate table document store is needed.

Markdown export is also available through `getContentMarkdown()`. With `{ flavor: 'gfm' }`, a table uses pipe syntax only when it has a header row and simple, unmerged cells. Other table shapes use HTML fallback; CommonMark exports tables as HTML. See [Markdown export](Content-and-State#markdown-export).

JSON follows the selected node names. A cell has block content and the attributes `colspan` (default `1`), `rowspan` (default `1`), and `colwidth` (default `null`). For interoperability, author width arrays with one slot per spanned column: a nonnegative integer width or `null`. Both `0` and `null` represent an unspecified width. HTML `data-colwidth="0,140"` imports as `[null, 140]`, so preserve null slots when persisting JSON. A minimal ProseMirror-named document is:

```json
{
    "type": "doc",
    "content": [
        {
            "type": "table",
            "content": [
                {
                    "type": "table_row",
                    "content": [
                        {
                            "type": "table_cell",
                            "attrs": { "colspan": 1, "rowspan": 1, "colwidth": null },
                            "content": [
                                { "type": "paragraph", "content": [{ "type": "text", "text": "Cell" }] }
                            ]
                        }
                    ]
                }
            ]
        },
        { "type": "paragraph" }
    ]
}
```

HTML imports support `table`, `tr`, `td`, and `th`, including rows inside `thead`, `tbody`, and `tfoot`. Spans use `colspan`/`rowspan`; widths use the comma-separated `data-colwidth` attribute. Editor/viewer HTML content imports are permissive: a malformed `data-colwidth` list is discarded, leaving widths unspecified. Native theme colors and spacing are not serialized as table data.

Native copy/cut/paste supports cell rectangles and tab/newline-delimited text grids, plus rich table fragments. `pasteMode` is `rich` by default; `plainText` chooses the text path, and `disabled` prevents paste. Paste and cut are separate undo boundaries, while copy does not change history. See [Content and State](Content-and-State#clipboard-history).

Irregular but admitted imported grids are projected for display without silently rewriting the stored document. A supported local structural action may normalize the affected table as part of that action. Reading, viewing, and receiving remote content are not global repair passes. Document admission still enforces table-shape and resource constraints; permissive HTML attribute handling does not remove those limits.

## Render tables in the viewer

Pass the same table-enabled schema used to produce the content:

```tsx
import {
    defaultSchema,
    RichTextViewer,
    withTablesSchema,
    type DocumentJSON,
} from '@apollohg/react-native-rich-text-editor';

const tableSchema = withTablesSchema(defaultSchema);

export function TablePreview({ content }: { content: DocumentJSON }) {
    return <RichTextViewer contentJSON={content} schema={tableSchema} />;
}
```

The viewer accepts the same `theme.table` configuration and `resourceLimits.maxTableGridSlots`. It renders tables read-only and has no table-command ref or table toolbar. See [Viewer](Viewer).

## Collaboration and upgrades

Table structure, cell contents, headers, spans, and column widths live in the shared Rust/Yjs document. Continue using the normal room handle and `useYjsCollaboration(...).editorBindings`; use those bindings for remote selections rather than maintaining a separate JavaScript table model.

Adding tables changes the schema fingerprint. Upgrade participating clients together and migrate stored room snapshots deliberately. A table-free schema remains unchanged when you do not call `withTablesSchema()`; a table-enabled schema is a different document contract even when the current content contains no tables. ProseMirror and Tiptap naming presets must match the room's actual document names.

Remote cell selections use `RemoteSelectionDecoration.cellRectangle`. For direct document-bridge awareness publication, create the opaque selection with `createNativeEditorLocalAwarenessCellSelection(anchorCell, headCell)`; do not pass a literal selection object. See [Tables Reference](Tables-Reference#collaboration-awareness) and [Collaboration](Collaboration).

## Bound table size

Configure `limits.resource.maxTableGridSlots` when creating the handle, or `resourceLimits.maxTableGridSlots` on the viewer. The default is **25,000 grid slots** and the hard ceiling is **4,000,000**. The budget covers projected slots across tables in the document, including spans, gaps, and nested tables; it is not just a count of cell nodes.

The package exports `DEFAULT_MAX_TABLE_GRID_SLOTS` and `HARD_MAX_TABLE_GRID_SLOTS`. Keep document node, byte, depth, and collaboration limits appropriate for the same content. These budgets also constrain imported and remote documents; raising the grid budget alone does not remove other limits.

See [Production Limits and Errors](Production-Limits-and-Errors) for configuration and typed failures.
