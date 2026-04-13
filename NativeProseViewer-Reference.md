## Overview

`NativeProseViewer` renders a ProseMirror document as read-only native content. It uses the same rendering stack as the editor, minus selection, text input, and toolbar state.

```tsx
import { NativeProseViewer } from '@apollohg/react-native-prose-editor';

<NativeProseViewer contentJSON={documentJson} />;
```

Unlike `NativeRichTextEditor`, the viewer accepts document JSON only — either as an object or as a serialized string.

## Props

```ts
interface NativeProseViewerProps {
  contentJSON: DocumentJSON | string;
  contentJSONRevision?: string | number;
  schema?: SchemaDefinition;
  theme?: EditorTheme;
  style?: StyleProp<ViewStyle>;
  allowBase64Images?: boolean;
  mentionPrefix?:
    | string
    | ((mention: NativeProseViewerMentionRenderContext) => string | null | undefined);
  resolveMentionTheme?: (
    mention: NativeProseViewerMentionRenderContext
  ) => EditorMentionTheme | null | undefined;
  onPressMention?: (event: NativeProseViewerMentionPressEvent) => void;
}
```

## Prop Table

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `contentJSON` | `DocumentJSON \| string` | — | Document JSON to render. A string value must be serialized ProseMirror JSON, not HTML. |
| `contentJSONRevision` | `string \| number` | — | Revision hint paired with `contentJSON`. Pass a stable version or change counter so the viewer can skip re-serialization when equivalent documents are recreated on rerender. |
| `schema` | `SchemaDefinition` | `tiptapSchema` | Schema used to normalize and render the document. |
| `theme` | `EditorTheme` | — | Theme object for text, lists, mentions, and other rendering tokens. See [EditorTheme Reference](EditorTheme-Reference). |
| `style` | `StyleProp<ViewStyle>` | — | Style applied to the native viewer surface (width, margin, border, background, etc.). |
| `allowBase64Images` | `boolean` | `false` | Opt-in support for `data:image/...` sources. Mirrors the editor's image behavior. |
| `mentionPrefix` | `string \| ((mention) => string \| null \| undefined)` | — | Prefix prepended to the rendered mention label. Skipped when the label already starts with it. |
| `resolveMentionTheme` | `(mention) => EditorMentionTheme \| null \| undefined` | — | Per-mention theme override, resolved from the mention node's attrs and document position. |
| `onPressMention` | `(event: NativeProseViewerMentionPressEvent) => void` | — | Called when the user taps a rendered mention node. |

## Input Behavior

- `contentJSON` accepts a `DocumentJSON` object or a serialized JSON string.
- Whole-document inputs normalize `{ type: 'doc', content: [] }` to a schema-valid empty document for the active schema.
- Pair `contentJSON` with `contentJSONRevision` to skip redundant serialization when the parent recreates equivalent documents on rerender.
- Mention support is merged into the render schema, so mention nodes render and `onPressMention` resolves their attrs.
- `mentionPrefix` and `resolveMentionTheme` receive the original document mention attrs, before native rendering.
- `onPressMention` receives the label after any `mentionPrefix` has been applied.
- Malformed JSON strings fall back to an empty render and log an error.

## Sizing Behavior

The viewer measures its rendered native content and grows to match that height. There is no internal scrolling mode.

If the viewer mounts before its final width is known, it discards the stale measurement and remeasures once the layout width changes. This matters for message previews, modals, and other containers that settle their width late.

Wrap the viewer in your screen's `ScrollView`, `FlatList`, or other container when the document should scroll as part of a larger layout.

## `NativeProseViewerMentionPressEvent`

```ts
interface NativeProseViewerMentionPressEvent {
  docPos: number;
  label: string;
  attrs: Record<string, unknown>;
}
```

```ts
interface NativeProseViewerMentionRenderContext {
  docPos: number;
  label: string;
  attrs: Record<string, unknown>;
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `docPos` | `number` | Document position of the pressed mention node. |
| `label` | `string` | Mention label resolved for the pressed node. |
| `attrs` | `Record<string, unknown>` | Mention attrs from the original document JSON — IDs, user metadata, or any custom payload you stored on the node. |

## Mention Press Example

```tsx
<NativeProseViewer
  contentJSON={documentJson}
  onPressMention={({ attrs, label }) => {
    openProfile({
      id: String(attrs.id ?? ''),
      label,
    });
  }}
/>;
```

## Mention Rendering Overrides

```tsx
<NativeProseViewer
  contentJSON={documentJson}
  mentionPrefix={({ attrs }) => (attrs.kind === 'user' ? '@' : '#')}
  resolveMentionTheme={({ attrs }) =>
    attrs.id === 'vip-1'
      ? {
          textColor: '#fff7ed',
          backgroundColor: '#c2410c',
          fontWeight: '700',
        }
      : undefined
  }
/>
```

Per-mention overrides merge over the base `theme.mentions` tokens, so you can style specific nodes without duplicating the shared tokens.

## Related Docs

- [NativeRichTextEditor Reference](NativeRichTextEditor-Reference)
- [Mentions Guide](Mentions)
- [EditorTheme Reference](EditorTheme-Reference)
- [Schema Reference](Schema-Reference)
