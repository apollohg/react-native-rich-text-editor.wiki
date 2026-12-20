# EditorToolbar Reference

EditorToolbar is the React Native toolbar component for a layout outside RichTextEditor. For the integrated native keyboard toolbar or inline placement, configure RichTextEditor instead. See [Toolbar Setup](Toolbar-Setup) for the recommended wiring.

## EditorToolbarProps

| Prop | Status | Behavior |
| --- | --- | --- |
| activeState: ReadonlyActiveState | **Required** | Current marks, nodes, commands, allowed marks, and insertable nodes. |
| historyState: HistoryState | **Required** | Current canUndo and canRedo values. |
| onToggleBold, onToggleItalic, onToggleUnderline, onToggleStrike | **Required** | Fallback handlers for their four standard mark buttons. |
| onUndo, onRedo | **Required** | History handlers. |
| onToggleBulletList, onToggleBlockquote, onToggleOrderedList | Optional | Fallback handlers for the matching standard items. |
| onIndentList, onOutdentList | Optional | Fallback list-indent handlers. |
| onInsertHorizontalRule, onInsertLineBreak | Optional | Fallback node-insertion handlers. |
| onToggleMark(mark) | Optional | Generic mark handler. It takes precedence over the standard mark fallbacks. |
| onToggleListType(listType) | Optional | Generic list handler. It takes precedence over list fallbacks. |
| onToggleHeading(level) | Optional | Required for heading items to be actionable. |
| onSetParagraph() | Optional | Required for paragraph items to be actionable. |
| onSetTextAlign(align) | Optional; 2.2.0+ | Handler for textAlign items; accepts TextAlign or null to restore theme inheritance. |
| renderToolbarIcon | Optional; 2.2.0+ | EditorToolbarIconRenderer for React icons; undefined keeps the default, null hides the icon. |
| onInsertNodeType(nodeType) | Optional | Generic node handler. It takes precedence over standard node fallbacks. |
| onRunCommand(command) | Optional | Generic command handler. It takes precedence over command fallbacks. |
| onToolbarAction(key) | Optional | Handler for application action items. |
| onRequestLink, onRequestImage | Optional | Handlers needed for first-class link and image items. |
| onSetTextColor(color) | Optional; 2.5.0+ | Required for a textColor item's palette. Receives the chosen colour as `#rrggbbaa`, or null from the default swatch. |
| onRequestTextColor() | Optional; 2.5.0+ | Replaces the textColor palette: the button calls this handler and the host presents its own picker. |
| toolbarItems | Optional; DEFAULT_EDITOR_TOOLBAR_ITEMS | Ordered controls to display. |
| theme | Optional | EditorToolbarTheme chrome overrides. |
| showTopBorder | Optional; theme value, otherwise true | Controls the standalone toolbar's top separator. |
| preserveEditorFocus | Optional; true | Publishes toolbar/menu frames so an associated editor can preserve focus during interaction. Set false only for unrelated or fully app-managed focus. |

Buttons are omitted if they have no resolvable handler. A resolved button can still be disabled by activeState: marks need allowedMarks, nodes need insertableNodes, structural controls need commands, and history controls need historyState.

## Item union

EditorToolbarItem is a leaf item, a group, or a separator. A leaf and a group can set placement to start, scroll, or end; omitted means scroll. Separators can also set placement and an optional key.

| EditorToolbarLeafItem variant | Required fields | Effect |
| --- | --- | --- |
| mark | mark, label, icon | Toggle an arbitrary schema mark. |
| link | label, icon | Opens onRequestLink and reflects the link mark state. |
| image | label, icon | Opens onRequestImage when image insertion is allowed. |
| textColor | label, icon | 2.5.0+. Opens a swatch palette built from optional `colors` and `defaultLabel`, or calls onRequestTextColor when that handler is set. Active while the selection has a colour. Requires `activeState.commands.setTextColor`. Top-level only. |
| textAlign | align, label, icon | Set left/center/right, justify (2.5.0+), or null to restore inherited alignment. Justify is enabled by `activeState.commands.setTextAlignJustify`. |
| heading | level, label, icon | Toggle h1 through h6. |
| paragraph | label, icon | Turn the selected blocks into paragraphs. Active while the selection starts in a paragraph, and enabled when active or when `activeState.commands.setParagraph` is true. |
| blockquote | label, icon | Toggle blockquote. |
| list | listType, label, icon | Toggle a snake_case or legacy camelCase bullet/ordered list. |
| command | command, label, icon | Run indentList, outdentList, undo, or redo. |
| node | nodeType, label, icon | Insert a schema node. |
| action | key, label, icon | Invoke application onToolbarAction. Optional `isActive` and `isDisabled` control presentation. From 2.5.0, [`activeWhen`](Toolbar-Setup#follow-the-selection-in-a-custom-action) binds the active state to a mark attribute and overrides `isActive`. |

Every leaf may also have `key`, `placement`, and `buttonStyle`. `EditorToolbarGroupChildItem` is every `EditorToolbarLeafItem` except `textColor`: groups cannot nest groups, separators, or a text colour item.

`EditorToolbarTextColorSwatch` is `{ color: string; label: string }`. `color` takes any colour string React Native accepts, and `label` is the swatch's accessibility name. On a textColor item, `colors` is a readonly array of swatches and `defaultLabel` adds a final swatch that removes the colour. Swatches with an unparseable colour are dropped. The swatch whose colour equals the selection's colour is selected; the default swatch is never selected, and a selection that mixes colours selects none.

`EditorToolbarGroupItem` has type `group`, a required key, label, icon, items, and optional presentation, disclosure, iconSource, placement, and `buttonStyle` for the group button.

| EditorToolbarGroupPresentation | Behavior |
| --- | --- |
| expand | Default. Pressing the group expands its action-resolvable child buttons into the toolbar. |
| menu | Opens a menu containing its action-resolvable child buttons. |

From 2.2.1, `EditorToolbarGroupDisclosure` is `"up" | "down" | "none"`. The default `"down"` draws a downward chevron on the group button; `"up"` reverses it, and `"none"` hides it. `EditorToolbarGroupIconSource` is `"static" | "activeChild"` and defaults to `"static"`. With `"activeChild"`, exactly one active child supplies the group icon; zero or multiple active children retain the group's own `icon`. Both options work on the React toolbar and native iOS/Android keyboard toolbars.

The group is active if any child is active or it is open; it is disabled only when every child is disabled. A child placement overrides the group placement when an expand group renders that child.

On iOS, menu groups use a vertical menu anchored to the group button. Pressing the same group closes it, while pressing another group switches menus.

## Built-in values and default items

| Export | Values |
| --- | --- |
| EditorToolbarListType | bullet_list, ordered_list, bulletList, orderedList |
| EditorToolbarHeadingLevel | 1, 2, 3, 4, 5, 6 |
| EditorToolbarCommand | indentList, outdentList, undo, redo |
| DEFAULT_EDITOR_TOOLBAR_ITEMS | bold, italic, underline, strike, align left, align center, align right, justify (2.5.0+), blockquote; separator; bullet_list, ordered_list, indentList, outdentList, hard_break, horizontal_rule; separator; undo, redo |

`DEFAULT_EDITOR_TOOLBAR_ITEMS` is readonly, targets `defaultSchema`'s snake_case node names, and contains no link, image, or heading items. The camelCase list union values remain available with `tiptapCompatibleSchema`; custom node items always use the exact schema node name.

## Per-button style

`EditorToolbarButtonStyle` can be set on every leaf and group. Its fields override `EditorToolbarTheme` for that button on the standalone React toolbar and native iOS/Android keyboard toolbars.

| Field | State / use |
| --- | --- |
| `width` | Requested button width in layout units; positive finite values. |
| `minWidth` | Minimum button width; increases width when larger. Positive finite values. |
| `iconSize` | Icon size in layout units. |
| `color` | Idle icon color. |
| `backgroundColor` | Idle fill. |
| `activeColor` | Active icon color. |
| `disabledColor` | Disabled icon color. |
| `activeBackgroundColor` | Active fill. |
| `disabledBackgroundColor` | Disabled fill. |
| `borderRadius` | Button corner radius. |

Omitted per-button fields fall back independently to `theme`, then to the platform or React toolbar defaults. If no disabled background is supplied, a disabled active button retains its active fill and a disabled idle button retains its idle fill; the disabled icon color still applies.

## Icons

EditorToolbarIcon is serializable so it can cross to the native keyboard toolbar.

| Variant | Shape | Behavior |
| --- | --- | --- |
| default | type: default; id: EditorToolbarDefaultIconId | Package-supplied cross-platform icon. |
| image | type: image; source; tintable?; fallbackText? | Bundled require asset or URI with optional width/height/scale; React and native toolbars. Tint defaults to true. |
| glyph | type: glyph; text: string | Literal glyph fallback. |
| platform | type: platform; ios?, android?, fallbackText? | iOS uses EditorToolbarSFSymbolIcon (type sfSymbol; name); Android uses EditorToolbarMaterialIcon (type material; name); fallbackText is used when no matching mapping resolves. |

EditorToolbarDefaultIconId values are alignLeft, alignCenter, alignRight, alignJustify (2.5.0+), alignReset, bold, italic, underline, strike, link, image, textColor, h1, h2, h3, h4, h5, h6, paragraph, blockquote, bulletList, orderedList, indentList, outdentList, lineBreak, horizontalRule, undo, and redo.

## Native editor integration

For RichTextEditor, use toolbarItems plus its request callbacks. keyboard placement renders the native toolbar on iOS and Android; inline placement uses this React component. The inline editor supplies preserveEditorFocus false because it owns the focus-frame relationship itself.

## Related pages

- [Toolbar Setup](Toolbar-Setup)
- [RichTextEditor Reference](RichTextEditor-Reference)
- [EditorTheme Reference](EditorTheme-Reference)
- [Links and Images](Links-and-Images)

## Custom icon renderer contract

`EditorToolbarIconRenderer` receives `EditorToolbarIconRenderProps`: `icon`, resolved `key`, `size`, `color`, `isActive`, and `isDisabled`. Group child keys use `groupKey:childKey`. Return a React node to replace the icon, `undefined` for built-in rendering, or `null` for no icon. This applies to React inline/standalone toolbars only. Use `EditorToolbarImageIcon` for native keyboard toolbars; see [Toolbar Setup](Toolbar-Setup#custom-icons).
