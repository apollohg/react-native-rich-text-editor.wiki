# Inline Content Nodes

An inline content node is a schema node that sits inside a text block and holds text as real document content. It renders as a styled box that wraps across lines the way inline code does, reports presses to JavaScript, and can be changed from the editor ref. Use it for tags, status labels, and similar chips whose text belongs in the document rather than in an attribute.

The stored shape is the one Tiptap produces, so the same JSON and Yjs documents work in Tiptap and other ProseMirror editors:

```json
{
  "type": "tag",
  "attrs": { "id": "atlas" },
  "content": [
    {
      "type": "text",
      "text": "Project Atlas"
    }
  ]
}
```

On mobile the node is one piece, like a [mention](Mentions): the caret sits before or after it, never inside, and its text is changed with `updateInlineNode()` rather than typed.

## Declare the node

Declare it with `defineSchema()` as an inline node with `text*` content. `role: 'inline'` is inferred from `group: 'inline'`, and it is shown here for clarity. Leave `isVoid` unset: a void inline node is a mention-style atom, not an inline content node.

```tsx
import {
  defineSchema,
  prosemirrorSchemaSpec,
  RichTextEditor,
  useRichTextEditor,
} from '@apollohg/react-native-rich-text-editor';

const schema = defineSchema({
  ...prosemirrorSchemaSpec,
  nodes: {
    ...prosemirrorSchemaSpec.nodes,
    tag: {
      group: 'inline',
      content: 'text*',
      role: 'inline',
      attrs: { id: { default: null } },
      html: {
        tag: 'span',
        staticAttrs: { 'data-type': 'tag' },
        attrMap: { id: 'data-id' },
      },
    },
  },
});

export function TagEditor() {
  const editor = useRichTextEditor({ schema, initialContent: '<p>Plan for </p>' });
  return <RichTextEditor editor={editor} />;
}
```

Give the same schema to `useRichTextEditor` and to every `RichTextViewer` that renders the content. The node name and attributes are part of the schema fingerprint, so every collaborator needs the same declaration. See [Schema Customization](Schema-Customization).

The Tiptap counterpart declares the same name, group, content, and attributes:

```ts
import { mergeAttributes, Node } from '@tiptap/core';

export const Tag = Node.create({
  name: 'tag',
  group: 'inline',
  inline: true,
  content: 'text*',
  addAttributes() {
    return { id: { default: null } };
  },
  parseHTML() {
    return [{ tag: 'span[data-type="tag"]' }];
  },
  renderHTML({ HTMLAttributes }) {
    return ['span', mergeAttributes({ 'data-type': 'tag' }, HTMLAttributes), 0];
  },
});
```

## Insert a node

The toolbar and `insertNode()` do not insert inline content nodes. Insert one with `insertContentJson()`:

```ts
editorRef.current?.insertContentJson({
  type: 'doc',
  content: [
    {
      type: 'paragraph',
      content: [
        {
          type: 'tag',
          attrs: { id: 'atlas' },
          content: [
            {
              type: 'text',
              text: 'Project Atlas',
            },
          ],
        },
      ],
    },
  ],
});
```

Use `resolveDocumentDescriptor()` and `buildDocumentFragmentJson()` when the document root has a custom name. See [Schema Customization](Schema-Customization#build-fragments-against-the-active-root).

Content inside the node other than text is flattened into the one box. Text keeps its marks, a nested void inline node shows its label as plain text, and a nested hard break is a line break inside the box. The documented form is `content: 'text*'`.

## Style a node

Style each node type through `theme.inlineNodes`, keyed by node name:

```ts
import { EditorStyleSheet } from '@apollohg/react-native-rich-text-editor';

const theme = EditorStyleSheet.create({
  inlineNodes: {
    tag: {
      color: '#124e78',
      backgroundColor: '#dcefff',
      borderRadius: 6,
      paddingHorizontal: 6,
    },
  },
});
```

An entry accepts the fields of `EditorMentionStyle`, exported as `EditorInlineNodeStyle`: inline typography, `backgroundColor`, borders, corner radii, and padding. It is a style prop, so arrays are accepted. `EditorStyleSheet.create()` validates each entry and throws with the failing path, for example `inlineNodes.tag.borderRadius`. The entry travels with the theme, so `RichTextViewer` measures and draws with it too.

A node type with no entry uses this default:

| Field | Default |
| --- | --- |
| `backgroundColor` | `#7878801f` |
| `borderRadius` | `6` |
| `paddingHorizontal` | `4` |
| Border | none |
| Vertical padding | none |

Text inherits the surrounding typography. Styling is per node type; there is no per-instance style.

Box geometry:

- The box follows the text across lines. The first piece has the start corners and start padding, the last has the end corners and end padding, and the edges where a line wraps are square and flush.
- Start and end padding follow the text direction.
- Vertical padding and borders grow each line the node occupies. With uneven vertical padding, `paddingTop` grows the line above the text and `paddingBottom` grows it below, so stacked pieces never overlap.
- The selection highlight draws over the box and under the text.
- Text typed beside a node does not inherit the node's styling.

See [Styling](Styling) and [EditorTheme Reference](EditorTheme-Reference#inline-content-nodes).

## Handle presses

Both components take `onPressInlineNode`:

```tsx
<RichTextEditor
  editor={editor}
  theme={theme}
  onPressInlineNode={(event) => {
    openTag(event.attrs.id, event.text);
  }}
/>

<RichTextViewer
  contentJSON={content}
  schema={schema}
  theme={theme}
  onPressInlineNode={(event) => {
    openTag(event.attrs.id, event.text);
  }}
/>
```

| Field | Type | Meaning |
| --- | --- | --- |
| `nodeType` | `string` | The schema node name. |
| `docPos` | `number` | The document position before the node. |
| `attrs` | `Record<string, unknown>` | The node attributes, parsed from the native payload. |
| `text` | `string` | The node's plain text. |

`RichTextEditorInlineNodePressEvent`, delivered by the editor, adds `documentVersion: string`, which `updateInlineNode()` uses. The viewer delivers `InlineNodePressEvent` and has no document version.

Editor behaviour:

- With a handler, a tap on the node fires the press and does not move the caret or open the keyboard.
- A double tap fires the press on the first tap and selects the whole node on the second.
- A long press selects the whole node.
- On iOS, selecting the node with a double tap or long press focuses the editor and shows the keyboard, as selecting any text does. QuickType suggestions then replace the whole selected node.
- Without a handler, a tap places the caret on the nearer side of the node.
- The press fires when `editable` is `false`.
- The press works in active and inactive table cells on iOS and Android. The exception is a nested table inside an inactive editor cell on Android: there a tap on the node activates the cell instead of pressing the node. TalkBack can still press it.

The hit area is the node's box on each line, padding included.

Viewer behaviour:

- Presses are enabled only when `onPressInlineNode` is supplied, as for mentions. Without it, the node reads as ordinary text.
- The native event carries `nodeType`, `docPos`, `attrsJson`, and `text`. The component parses `attrsJson` into `attrs`.

If the native attribute payload is not a JSON object, the handler is not called. The viewer calls `onError` with `domain: 'viewer'` and `code: 'INVALID_INLINE_NODE_ATTRIBUTES'`. To observe the corresponding `NativeEditorOperationError` in the editor, use an [explicit document handle](Advanced-Usage#observe-native-errors).

## Update a node

`updateInlineNode()` changes a node's attributes and text from the editor ref. Pass the press event, so the update targets the node that was pressed and is guarded by the document version at the press:

```ts
await editorRef.current?.updateInlineNode(event, {
  attrs: { id: 'apollo' },
  text: 'Project Apollo',
});
```

| Field | Behaviour |
| --- | --- |
| `attrs` | Merged over the node's current attributes. |
| `text` | Replaces the node's content with one unmarked text node. An empty string empties the node when its content rule allows. |

Both fields are optional. The method reads `docPos`, `nodeType`, and `documentVersion` from the event. Pass the event to the editor that emitted it: the event does not name its editor, so another editor applies it if its document has the same version and a node of the same type at the same position. The change is one transaction and one undo step, and it reaches collaborators. When the node already holds text, the engine lowers the change as character edits, so a concurrent edit by a Tiptap peer merges.

It returns a promise and rejects with `InlineNodeUpdateError`, which extends `EditorNodeUpdateError`, the base class of `AtomUpdateAttrsError`. The `code` is one of the codes atom updates use:

| Code | Meaning |
| --- | --- |
| `not-applicable` | The node is gone, has another type, or the editor is not editable. Also returned when the result is invalid for the schema or the update changes nothing (same attributes and text). |
| `stale-revision` | The document changed after the press. Read the next press event before retrying. |
| `not-ready` | The handle is unavailable, destroyed, or not ready. |
| `engine-error` | The engine rejected or could not complete the update. |

```ts
import { InlineNodeUpdateError } from '@apollohg/react-native-rich-text-editor';

try {
  await editorRef.current?.updateInlineNode(event, { text: 'Project Apollo' });
} catch (error) {
  if (error instanceof InlineNodeUpdateError) {
    console.warn(error.code);
  }
}
```

The viewer never mutates a document. Persist a viewer change in your own content and pass the new content to the viewer.

## Editing behaviour on mobile

The node is one piece:

- The caret sits before or after the node. A selection never ends inside it.
- Backspace with the caret directly after the node deletes it in one step. Forward delete before it does the same.
- Typing, paste, and inserted content next to the node land outside it.
- Enter next to the node splits the paragraph. The node is never split.
- Keyboard Shift+Arrow can extend a selection over the node and shrink it back across it.
- Mark commands over a range that includes the node leave its text unchanged. Active-mark state ignores its text, so the toolbar and the toggle agree.
- Keyboard composition, autocorrect, and native word selection do not reach into the node's text.

## Accessibility

- The editor reads the node's text in place. The characters the engine adds at the node's edges are never spoken.
- With `onPressInlineNode`, the editor offers a custom accessibility action named with the node's text when the selection touches or covers a node. Activating it fires the press. On Android, TalkBack gets at most 32 such actions per selection, for the first 32 nodes in document order.
- In the viewer, with a handler, the node is an actionable element labelled with its text, and activating it fires the press.

## Tiptap interoperability

- JSON and Yjs round-trip. In Yjs the node is an `XmlElement` named after the node that holds an `XmlText`, exactly as Tiptap stores it. A Tiptap peer and a mobile peer converge in both directions.
- Integer attributes round-trip to Tiptap as numbers.
- HTML round-tripping depends on the HTML rules on each side. Declare `html` on the mobile schema, and write matching `parseHTML` and `renderHTML` in Tiptap.
- Without `html` on the node spec, HTML export leaves the node out and HTML import does not recognise it.
- With `html` declared, attributes imported from HTML come back as strings (an `id` of `7` imports as `"7"`) unless the attribute declares `validate` or `type`, in which case they are typed. See [Typing attributes imported from HTML](Custom-Atom-Nodes#typing-attributes-imported-from-html). Tiptap's default attribute parsing returns strings, so parse non-string attributes in Tiptap's `parseHTML` if the HTML path must preserve their type.

## Not supported

- Typing inside the node on mobile, or placing the caret inside it.
- Inserting the node from the toolbar or `insertNode()`. Use `insertContentJson()`.
- Styling one instance differently from another of the same type.
- Nested boxes. Content other than text is flattened into one box.
- React components inside the text flow. Inline atoms are not supported; [Custom Atom Nodes](Custom-Atom-Nodes) are block-level.

## Related pages

- [Schema Customization](Schema-Customization)
- [Styling](Styling)
- [Mentions](Mentions)
- [Custom Atom Nodes](Custom-Atom-Nodes)
- [Viewer](Viewer)
- [RichTextEditor Reference](RichTextEditor-Reference)
- [Types and Events Reference](Types-and-Events-Reference)
