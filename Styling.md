# Styling

The API uses named, typed document styles. React Native `style` and `containerStyle` lay out the outer view; `theme` controls content rendered by the native editor and viewer. Use `EditorStyleSheet.create()` and the element map below to define a theme.

## Create a document theme

```tsx
import { EditorStyleSheet, RichTextEditor, useRichTextEditor } from '@apollohg/react-native-rich-text-editor';

const theme = EditorStyleSheet.create({
    content: {
        backgroundColor: '#ffffff',
        padding: 16,
        borderWidth: 1,
        borderColor: '#d1d5db',
        borderRadius: 16,
    },
    text: { fontSize: 16, lineHeight: 24, color: '#111827' },
    paragraph: { marginBottom: 12 },
    h1: { fontSize: 30, fontWeight: 700, marginBottom: 14 },
    blockquote: {
        borderLeftWidth: 4,
        borderLeftColor: '#93c5fd',
        paddingLeft: 12,
        marginVertical: 12,
    },
    link: { color: '#0369a1', textDecorationLine: 'underline' },
    placeholder: { color: '#9ca3af', fontStyle: 'italic' },
});

export function StyledEditor() {
    const editor = useRichTextEditor();

    return (
        <RichTextEditor
            editor={editor}
            style={{ minHeight: 240 }}
            containerStyle={{ marginHorizontal: 16 }}
            theme={theme}
        />
    );
}
```

Pass the same theme to `RichTextViewer` for matching document presentation.

The style names are document elements, not arbitrary stylesheet names or schema node declarations. Styling an element does not add it to your schema. Use `content.padding` for the native content inset, and `text` for base typography. Block styles such as `paragraph`, `h1`, and `codeBlock` add typography, alignment, padding, margins, backgrounds, and borders.

## Compose styles

Each document element accepts a style object, nested readonly arrays, and conditional `false`, `null`, or `undefined` entries. Later objects overwrite earlier properties. `toolbar` remains a configuration object and does not accept style arrays.

```ts
const emphasized = true;
const theme = EditorStyleSheet.create({
    paragraph: [
        { fontSize: 16, marginBottom: 10 },
        emphasized && { color: '#7c3aed' },
        [{ paddingHorizontal: 8 }, null],
    ],
    taskCheckbox: {
        size: 18,
        borderWidth: 1,
        borderColor: '#94a3b8',
        checked: [
            { backgroundColor: '#2563eb', checkColor: '#ffffff' },
            { borderColor: '#2563eb' },
        ],
    },
});
```

Shorthands resolve after array merging. A specific edge wins over its axis shorthand, which wins over the all-edge shorthand. For example, `[{ paddingLeft: 4 }, { padding: 12 }]` retains a left padding of `4`. Borders and corner radii follow the same specific-property precedence.

`EditorStyleSheet.create()` validates and returns your map; it does not create numeric React Native style IDs. The accepted styles are a documented subset with editor-specific fields. Flexbox, percentage dimensions, transforms, shadows, arbitrary keys, and registered numeric style IDs are not document style inputs. Use React Native styles for outer layout. Invalid document properties or values throw a `TypeError` with the failing style path.

## Lists, borders, and images

```ts
const theme = EditorStyleSheet.create({
    bulletList: { indent: 22, baseIndentMultiplier: 0, marginBottom: 12 },
    orderedList: { indent: 22, baseIndentMultiplier: 0, marginBottom: 12 },
    taskList: { indent: 22, baseIndentMultiplier: 0, marginBottom: 12 },
    listItem: { marginBottom: 6 },
    taskItem: { marginBottom: 6 },
    listMarker: {
        color: '#64748b',
        scale: 1,
        gap: 8,
        ordered: { schemes: ['decimal', 'lowerAlpha', 'lowerRoman'], suffix: '.' },
    },
    image: {
        resizeMode: 'cover',
        marginVertical: 12,
        padding: 4,
        borderWidth: 1,
        borderColor: '#cbd5e1',
        borderTopLeftRadius: 16,
        borderBottomRightRadius: 16,
    },
});
```

List container styles apply independently to bullet, ordered, and task lists. Use `listItem` and `taskItem` for item spacing, `listMarker` for bullets and numbering, and `taskCheckbox` for checkbox appearance and gap. `baseIndentMultiplier: 0` aligns top-level lists with the content edge while nested levels still add `indent`. Ordered numbering schemes cycle by nesting depth, including unordered and task-list ancestors.

Surfaces and blocks support four border widths/colors, four corner radii, and `solid`, `dashed`, or `dotted` borders. Mention chips also accept full border styling and padding through `theme.mention` or the mentions addon’s `theme.node`. Use `paddingHorizontal` and `paddingVertical` or individual edge values to control the space around the label; `padding: 0` removes the default chip padding. See [Mentions](Mentions#theme-the-editor-flow) for an example and platform defaults. Images support box styling and `contain`, `cover`, or `stretch`; their document dimensions and resizing behavior belong to the image attributes and `allowImageResizing` prop. See [Links and Images](Links-and-Images).

Inline content nodes take the same inline typography, background, border, corner, and padding fields through `theme.inlineNodes`, keyed by node name. The box wraps with the text and grows the lines it occupies when it has vertical padding or borders. See [Inline Content Nodes](Inline-Content-Nodes#style-a-node).

Native font metrics can differ between iOS and Android. Font families must be available in the target app. Justified text is supported on iOS and Android API 26+; Android API 24–25 uses normal paragraph alignment without inter-word justification.

## Contextual rules by ancestry

Flat element styles apply everywhere that element appears. Add `rules` to layer a style onto an element only inside a specific ancestor chain, such as a code block nested in a blockquote, or list markers inside a particular list.

```ts
const theme = EditorStyleSheet.create({
    codeBlock: { fontFamily: 'monospace' },
    listMarker: { color: '#64748b' },
    rules: [
        { path: ['blockquote', 'codeBlock'], style: { fontFamily: 'Courier-Bold' } },
        { path: ['listItem', 'listMarker'], style: { color: '#2563eb' } },
    ],
});
```

`path` is an ordered, nonempty list of element names ending in the styled element, and it must match the element's ancestor chain contiguously — `['blockquote', 'paragraph']` will not reach a paragraph inside a list that is itself inside a blockquote; use `['blockquote', 'bulletList', 'listItem', 'paragraph']` for that. Rules apply in array order after the flat element style, so a later rule wins on shared properties. See [EditorTheme Reference](EditorTheme-Reference#contextual-rules-by-ancestry) for full matching and merge semantics.

## Table appearance and spacing

From 2.1.0, use `theme.table` for native grid appearance and outer table margins. Set `table.marginBottom` to separate the next paragraph from the bottom of a table. Margins add layout space rather than document content; include a real paragraph when users need to type after a table.

The `table` entry is a configuration object rather than a style array. It supports minimum column width, cell padding, border/header/selection/resize colors, and margin shorthands. Cell typography uses the ordinary document styles. See [Tables](Tables#style-tables-and-add-spacing) and [Tables Reference](Tables-Reference#table-appearance).

## Toolbar appearance

`theme.toolbar` styles both the React toolbar and native keyboard toolbar, with placement-specific behavior. Choose `custom` for caller-controlled chrome; `native` uses platform keyboard toolbar treatment. The React inline/standalone toolbar does not become a native keyboard accessory when you set `appearance`.

```ts
const theme = EditorStyleSheet.create({
    toolbar: {
        appearance: 'custom',
        backgroundColor: '#f8fafc',
        borderColor: '#cbd5e1',
        borderWidth: 1,
        borderRadius: 14,
        keyboardOffset: 8,
        horizontalInset: 12,
        buttonIconSize: 20,
        buttonColor: '#334155',
        buttonActiveColor: '#0f172a',
        buttonActiveBackgroundColor: '#e2e8f0',
        buttonBorderRadius: 10,
    },
});
```

`keyboardOffset` and `horizontalInset` position the keyboard-hosted toolbar. `marginTop` and `showTopBorder` concern the React toolbar. Native appearance may override supplied border widths, radii, and paint; use the [EditorTheme Reference](EditorTheme-Reference#toolbar) for platform differences. Each toolbar leaf or group can override its button with `buttonStyle`; see [Toolbar Setup](Toolbar-Setup).

Mention suggestion controls use `createMentionsAddon({ theme: { suggestions: … } })`. Container styling applies to the React toolbar; native keyboard toolbars style suggestion rows. See [Mentions](Mentions). For optional token colors inside code blocks, see [Code Syntax Highlighting](Code-Syntax-Highlighting).

## Default heading typography

Headings receive default typography even when no theme is supplied: h1–h6 use sizes 32, 28, 24, 21, 19, and 17 respectively, with weight 700. Explicit heading theme overrides remain supported. This applies to native editor and viewer rendering.

## Text colour

Both built-in schemas include the `textStyle` mark with a nullable `color` attribute. Use the editor ref to apply or remove it at the current selection:

```ts
editorRef.current?.setTextColor('#2563eb');
editorRef.current?.setTextColor(null);
```

From 2.5.0, `setTextColor` changes only the colour and preserves other `textStyle` attributes. It accepts React Native colour strings and ignores unparseable strings. With a caret, it changes the colour for subsequent typing. Use `activeState.markAttrs.textStyle?.color` to read the active colour and `activeState.commands.setTextColor` to check availability. The generic `setMark` and `unsetMark` methods replace or remove the entire mark.

See [Toolbar Setup](Toolbar-Setup#text-colour-item) for the built-in palette and custom picker, or [external controls](Toolbar-Setup#external-focus-preserving-controls) to preserve the selection when using your own buttons.

For direct document mutations, accepted colour strings include CSS named colours, `transparent`, 3/4/6/8-digit hex, and numeric-channel `rgb()`/`rgba()` forms. Values are canonicalised to lowercase `#rrggbbaa`, including alpha. Percentage RGB channels, HSL, CSS variables, and `currentColor` are not supported. Invalid colour values in document mutations are rejected.

```json
{
  "type": "text",
  "text": "Blue text",
  "marks": [{ "type": "textStyle", "attrs": { "color": "#2563ebff" } }]
}
```

HTML imports recognise supported inline `color` declarations and exports preserve colour with styled spans. JSON, undo/redo, clipboard, and Yjs updates retain the mark. A document colour overrides the inherited text colour; removing the mark restores theme styling. Markdown export preserves unsupported presentation through HTML fallback.

For a keyed custom schema, add this entry to `marks` before calling `defineSchema()`:

```ts
textStyle: {
    attrs: { color: { default: null } },
    parseDOM: [{ tag: 'span' }],
    toDOM: ['span', 0],
},
```

## Paragraph and heading alignment

```ts
editorRef.current?.setTextAlign('center');
editorRef.current?.unsetTextAlign();
```

The exported `TextAlign` type is `'left' | 'center' | 'right' | 'justify'`; `justify` is available from 2.5.0. Commands apply to eligible paragraphs and headings at the caret or across the selection, including those inside lists, blockquotes, and table cells. They do not align a table itself, change its direction, or apply to code blocks and atoms. Changes participate in undo/redo and collaboration.

Paragraph and heading JSON stores `attrs.textAlign`; its default is `null`. Explicit document alignment overrides the theme. `unsetTextAlign()` resets the attribute to `null` so the theme takes effect again. HTML uses `text-align`, or classes when the schema declares an `htmlClassMap` (see [Attribute classes](Schema-Customization#attribute-classes)); Markdown uses HTML fallback for explicitly aligned blocks, while inherited alignment retains ordinary paragraph/heading Markdown.

`activeState.textAlign` reports an explicit alignment, `null` for inherited/no eligible alignment, or `'mixed'` when eligible selected blocks differ. This is stored document state, not the final visual alignment after theme resolution. `activeState.commands.setTextAlign` indicates whether alignment is available, and `activeState.commands.setTextAlignJustify` whether the selection accepts `justify`.

The default toolbar has a button for each alignment, with Justify from 2.5.0. A custom toolbar adds them explicitly:

```ts
import { type EditorToolbarItem } from '@apollohg/react-native-rich-text-editor';

const alignmentItems: readonly EditorToolbarItem[] = [
    { type: 'textAlign', align: 'left', label: 'Align left', icon: { type: 'default', id: 'alignLeft' } },
    { type: 'textAlign', align: 'center', label: 'Align centre', icon: { type: 'default', id: 'alignCenter' } },
    { type: 'textAlign', align: 'right', label: 'Align right', icon: { type: 'default', id: 'alignRight' } },
    { type: 'textAlign', align: 'justify', label: 'Justify', icon: { type: 'default', id: 'alignJustify' } },
    { type: 'textAlign', align: null, label: 'Reset alignment', icon: { type: 'default', id: 'alignReset' } },
];
```

Pass these as `toolbarItems`, or combine them with your existing items. `RichTextEditor` wires the commands for both keyboard and inline placement. A standalone `EditorToolbar` also needs `onSetTextAlign`:

```tsx
onSetTextAlign={(align) => {
    if (align === null) editorRef.current?.unsetTextAlign();
    else editorRef.current?.setTextAlign(align);
}}
```

Custom paragraph/heading declarations must include `textAlign: { default: null, enum: [null, 'left', 'center', 'right', 'justify'] }` in their attributes and retain paragraph/heading semantics and HTML mapping. For projected headings, keep `level` as well. A generic block attribute with the same name does not make arbitrary nodes alignable. From 2.5.0, `justify` is optional there: a schema that lists only `left`, `center` and `right` keeps those three, disables Justify toolbar items, ignores justified alignment in imported HTML, and rejects JSON that contains it. Adding `justify` to the list changes that schema's fingerprint. Saved and theme justification both need Android API 26+; on API 24–25 the text keeps its normal alignment.
