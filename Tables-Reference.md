# Tables Reference

Public table APIs are available from **2.1.0** and are exported by `@apollohg/react-native-rich-text-editor`. Start with the [Tables guide](Tables) for setup, native menus, persistence, and viewer examples.

## Schema helpers

| Export | Contract |
| --- | --- |
| `withTablesSchema(schema, options?)` | Returns a compiled schema containing all four table roles. Does not mutate the input. Reuses an already matching complete set; rejects incomplete/conflicting declarations. |
| `TABLE_NODE_NAMES` | Named maps for the `prosemirror` and `tiptap` presets. |
| `TablesSchemaOptions` | Optional `preset?: TableNamingPreset` or `names?: TableNodeNames`. Explicit `names` take precedence over `preset`. |
| `TableNamingPreset` | `prosemirror` or `tiptap`; the helper defaults to `prosemirror` independently of the base schema. |
| `TableNodeNames` | Required `table`, `row`, `cell`, and `headerCell` string fields. |
| `TableRole` | `table`, `row`, `cell`, or `header_cell`. Declared with `SchemaNodeSpec.tableRole` / `NodeSpec.tableRole`. |

| Preset | Table | Row | Cell | Header cell |
| --- | --- | --- | --- | --- |
| `prosemirror` | `table` | `table_row` | `table_cell` | `table_header` |
| `tiptap` | `table` | `tableRow` | `tableCell` | `tableHeader` |

Table content is one or more rows; row content is ordinary/header cells; each cell contains one or more schema-valid block nodes. Cell attributes are `colspan`, `rowspan`, and `colwidth`. Span defaults are `1`; `colwidth` defaults to `null`. For interoperability, author width arrays aligned to `colspan`, with nonnegative integer or `null` entries. `0`, `null`, and missing width slots mean unspecified width. Editor/viewer HTML content imports discard malformed `data-colwidth` lists; table document admission separately validates projected shape and attributes. See [Tables](Tables#html-json-and-clipboard).

## Editor props and method

| API | Type / behavior |
| --- | --- |
| `RichTextEditorRef.runTableCommand(command)` | `Promise<void>`. Runs a public `TableCommand` against the mounted editor's current document and selection. Rejects malformed, stale, refused, or unavailable requests. |
| `RichTextEditor.tableToolbar` | `false` or `(state: TableToolbarState) => ReactNode`. Unset uses native table edit menus on iOS/Android. `false` disables table-action UI; a renderer opts into the positioned React overlay. |
| `RichTextEditor.tableDirection` | Optional `TableDirection`: `ltr` or `rtl`. Overrides the editor's native table layout direction. |
| `RichTextEditor.onTableSelectionGeometryChange` | Optional `(geometry: TableSelectionGeometry \| null) => void`. Reports current native window-coordinate selection geometry, or `null` when cleared. |
| `RichTextEditor.onSelectionChange` | Receives `Selection`, including `type: 'cell'` with `anchorCell` and `headCell`. |
| `RichTextEditor.onActiveStateChange` | Receives command applicability in `ReadonlyActiveState.commands`. |

The handle must already use a table-enabled schema. These props do not change an existing handle's schema or editing policy.

## Commands

Every request has a `type` discriminant. Fields below are required unless marked optional. `TableCommand` is the exported union of these requests.

| `type` | Additional fields | Behavior |
| --- | --- | --- |
| `insertTable` | `rows?: number`, `columns?: number`, `withHeaderRow?: boolean` | Insert at a supported collapsed text selection outside an existing table. Defaults to 3 rows, 3 columns, and a header row. Supplied dimensions are integers from 1 through 1,000 and must fit resource budgets. |
| `deleteTable` | None | Delete the current target table. |
| `addTableRow` | `side: 'before' \| 'after'` | Add a row before/after the selected row range. |
| `deleteTableRows` | None | Delete the selected rows. Requires at least one surviving row; use `deleteTable` to remove the whole table. |
| `addTableColumn` | `side: 'before' \| 'after'` | Add a column before/after the selected column range. |
| `deleteTableColumns` | None | Delete the selected columns. Requires at least one surviving column; use `deleteTable` to remove the whole table. |
| `toggleTableHeader` | `target: 'row' \| 'column' \| 'cell'` | Toggle header roles over the selected rows, columns, or cells, preserving content. |
| `mergeTableCells` | None | Merge multiple complete cells in the selected rectangle, preserving their block content. A selection cutting an existing span is refused. |
| `splitTableCell` | None | Split one selected spanned cell into unit cells. |
| `resizeTableColumn` | `tablePos: number`, `column: number`, `width: number` | Resize the explicitly targeted table column. `column` is zero-based; `width` is an integer from 1 through 10,000. |
| `selectTableCells` | `anchorCell: number`, `headCell: number` | Select a rectangle using cell document positions. |
| `selectTableRows` | None | Expand the current selection to whole rows. |
| `selectTableColumns` | None | Expand the current selection to whole columns. |
| `clearTableCells` | None | Clear selected cell contents while retaining table structure. |
| `goToTableCell` | `direction: -1 \| 1`, `appendRow: boolean` | Move one cell backward/forward. Forward navigation at the last cell may append a row when requested and applicable. |

`TableEdge`, `TableHeaderTarget`, and `TableCellStep` export the field unions used above. `TableDirection` is `ltr | rtl`.

`tablePos`, `anchorCell`, and `headCell` are current engine document positions, represented as unsigned 32-bit integers. They are not Unicode scalar offsets. Use actual current positions rather than constants inferred from a table's row/column indexes.

Use the public request names above. Internal engine wire discriminants such as `setTableColumnWidth` and `moveToAdjacentCell` are not `TableCommand` values. Callers do not supply transaction origins or revision fields; the mounted editor supplies them.

## Command availability

`ReadonlyActiveState.commands` includes these table action keys:

| Keys | Meaning |
| --- | --- |
| `insertTable`, `deleteTable` | Table insertion/removal. |
| `addTableRowBefore`, `addTableRowAfter`, `deleteTableRows` | Row mutations. |
| `addTableColumnBefore`, `addTableColumnAfter`, `deleteTableColumns` | Column mutations. |
| `selectTableRows`, `selectTableColumns`, `clearTableCells` | Selection expansion and content clearing. |
| `toggleTableHeaderRow`, `toggleTableHeaderColumn`, `toggleTableHeaderCell` | Header-role toggles. |
| `mergeTableCells`, `splitTableCell` | Span operations. |
| `resizeTableColumn` | Whether a column resize is currently applicable. |

Applicability depends on schema, selection, table shape, and policy. It can change between rendering a control and executing its action. Unsupported nested-table targets and invalid/cross-table selections are refused rather than redirected to another table.

## Selection geometry

`TableCellSelection` is `{ type: 'cell'; anchorCell: number; headCell: number }` and is assignable to `Selection`.

`TableSelectionGeometry` contains:

| Field | Meaning |
| --- | --- |
| `editorId` | Document/editor identity. |
| `ownerId` | Mounted native-view owner identity. |
| `documentRevision` | Document frame revision string. |
| `layoutEpoch` | Native layout-frame revision string. |
| `tablePos` | Target table document position. |
| `coordinateSpace` | Always `window`. |
| `rects` | Array of `{ x, y, width, height }` selection rectangles. |
| `viewport` | Visible `{ x, y, width, height }` region in the same coordinate space. |

Geometry is presentation data, not a persistent document position map. Refresh it after content/layout/scroll changes and clear an overlay when the callback supplies `null`. Identity and frame checks prevent stale geometry from acting on a newer document or another mounted editor.

## Table toolbar

`TableToolbar` is the supplied React component. `TableToolbarProps` extends `TableToolbarState` and adds `theme?: EditorToolbarTheme` for its chrome.

| `TableToolbarState` field | Contract |
| --- | --- |
| `visible` | Whether valid current geometry and measured placement permit display. |
| `frame` | `TableToolbarRect \| null`, in window coordinates. |
| `compact` | Whether the toolbar uses a compact horizontally scrolling layout. |
| `commands` | Readonly boolean record keyed by `TableToolbarAction`. |
| `run(command)` | `Promise<void>`. Checks selection identity and invokes the mounted editor's table command. |
| `reportError(error)` | Reports a failure through the supplied error callback. |

`TABLE_TOOLBAR_ACTIONS` maps each action to `{ applicability, command }`. Action keys differ from some engine applicability keys:

| Toolbar action keys | Corresponding action |
| --- | --- |
| `addRowBefore`, `addRowAfter`, `deleteRows`, `selectRows` | Row commands. |
| `addColumnBefore`, `addColumnAfter`, `deleteColumns`, `selectColumns` | Column commands. |
| `toggleHeaderRow`, `toggleHeaderColumn`, `toggleHeaderCell` | Header toggles. |
| `mergeCells`, `splitCell`, `clearCells`, `deleteTable` | Cell/table commands. |

`TableToolbarActionSpec` contains `applicability: string` and `command: TableCommand`; `TableToolbarAction` is the action-key union.

### Headless integration

`useTableToolbar(options)` returns `TableToolbarState`. Ordinary custom renderers receive this state from `RichTextEditor.tableToolbar` and do not need to call the hook themselves.

| `TableToolbarOptions` field | Type / contract |
| --- | --- |
| `editor` | `RefObject<RichTextEditorRef \| null>`. |
| `geometry` | `TableSelectionGeometry \| null`. |
| `identity` | `TableToolbarIdentity \| null`; current `editorId`, `ownerId`, `documentRevision`, and `layoutEpoch`. |
| `activeState` | `ReadonlyActiveState`. |
| `safeViewport` | `TableToolbarRect \| null`; caller-computed visible region excluding keyboard/other obstructions. |
| `size` | `TableToolbarSize \| null`; measured `{ width, height }`. |
| `enabled` | Boolean interaction gate. |
| `onError` | `(error: unknown) => void`. |

`placeTableToolbar(anchor, safeViewport, size, gap?)` returns `TableToolbarRect | null`; its default gap is 8 layout units. The caller supplies window-coordinate rectangles and a measured size. `TableToolbarRect` is `{ x, y, width, height }`, and `TableToolbarSize` is `{ width, height }`. This helper positions a toolbar; it does not calculate native selection positions or manage focus.

## Table appearance

`EditorTheme['table']` accepts a plain configuration object. Unlike ordinary element styles, it does not accept style arrays and is not an `EditorStyleMap` ancestry-rule target.

| Property | Default | Validation / purpose |
| --- | --- | --- |
| `minColumnWidth` | 80 | Finite positive number; native minimum column width. |
| `cellPadding` | 8 | Finite nonnegative number; padding inside each cell. |
| `borderWidth` | 1 | Finite nonnegative number; grid border width. |
| `borderColor` | `#D1D5DB` | React Native color string. |
| `headerBackgroundColor` | `#F3F4F6` in the normalized configuration | React Native color string; native omitted-theme defaults may adapt to platform appearance. |
| `selectionColor` | `#3B82F633` | React Native color string for selected cells. |
| `resizeHandleColor` | `#3B82F6` | React Native color string for resize handles. |
| `margin`, `marginHorizontal`, `marginVertical` | No configured margin | Finite numbers; outer table spacing shorthands. |
| `marginTop`, `marginRight`, `marginBottom`, `marginLeft` | No configured margin | Finite numbers; specific edges override shorthands. |

Use `marginBottom` for spacing before the next block. Margins are not editable content; use a following paragraph for a text insertion point. Table configuration does not accept arbitrary React Native view styles such as `height`, `flex`, or `backgroundColor`. Style cell typography through the corresponding document block/inline styles.

## Collaboration awareness

| API | Contract |
| --- | --- |
| `createNativeEditorLocalAwarenessCellSelection(anchorCell, headCell)` | Creates an opaque, runtime-verified `NativeEditorLocalAwarenessSelection` for direct bridge awareness publication. |
| `NativeEditorLocalAwarenessIntent.selection` | Accepts the cell factory result or text factory result, `null`, or omission. Omission retains the existing sticky selection; `null` removes it. |
| `RemoteSelectionDecoration.cellRectangle` | Optional `{ anchorCell, headCell }` identifying a remote cell rectangle. Other required decoration fields (`clientId`, `anchor`, `head`, `color`) remain present. |

Normal applications use `useYjsCollaboration` and its `editorBindings` for awareness. Literal local-awareness selection objects are rejected by the bridge; use the appropriate factory. Table-enabled peers and room snapshots must share the same schema fingerprint and node naming.

## Resource limits and errors

`EditorResourceLimits.maxTableGridSlots` bounds projected grid slots across the document, including nested tables. Its default/hard ceiling are exported as `DEFAULT_MAX_TABLE_GRID_SLOTS` (**25,000**) and `HARD_MAX_TABLE_GRID_SLOTS` (**4,000,000**).

Set this field on handle creation at `limits.resource`, or on a viewer's `resourceLimits`. Supplied values must be positive safe integers within the ceiling. Other document, editing, and collaboration budgets continue to apply.

| Failure | Response |
| --- | --- |
| Malformed public command fields | Correct the request. JavaScript boundary validation can reject with `NativeEditorEngineBoundaryError`, code `CONFIG_INVALID`. |
| `COMMAND_NOT_APPLICABLE` | `NativeEditorOperationError`; inspect the current selection, schema, shape, and policy before issuing another action. |
| `REVISION_MISMATCH` | `NativeEditorOperationError`; obtain current document/selection state before choosing a new action. |
| `ENGINE_NOT_READY` | Wait for a ready, mounted document/editor. |
| `INVALID_RESOURCE_LIMIT` | Correct creation-time limits. |
| `DOCUMENT_LIMIT_EXCEEDED` | Imported/admitted document exceeded a resource budget. A table-grid admission error supplies `details.phase: 'tableGrid'` and decimal-string `limit`/`actual` fields. |
| Destroyed/invariant-failed engine | Follow lifecycle recovery; do not retry against the same failed handle. |

Some structural requests are refused before document admission and therefore report `COMMAND_NOT_APPLICABLE` rather than a document-limit error. Use the actual typed error and domain; do not infer a failure solely from the number of rows or cells. See [Production Limits and Errors](Production-Limits-and-Errors).
