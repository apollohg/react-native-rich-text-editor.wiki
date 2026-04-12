## Overview

`NativeProseViewer` renders a ProseMirror document as read-only native content. Use it when you want the same document rendering stack as the editor without selection handling, text input, or toolbar state.

```tsx
import { NativeProseViewer } from '@apollohg/react-native-prose-editor';

<NativeProseViewer contentJSON={documentJson} />;
```

Unlike `NativeRichTextEditor`, the viewer accepts document JSON only. You can pass that JSON as an object or as a serialized JSON string.

## Props

```ts
interface NativeProseViewerProps {
  contentJSON: DocumentJSON | string;
  contentJSONRevision?: string | number;
  schema?: SchemaDefinition;
  theme?: EditorTheme;
  style?: StyleProp<ViewStyle>;
  allowBase64Images?: boolean;
  onPressMention?: (event: NativeProseViewerMentionPressEvent) => void;
}
```

## Prop Table

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `contentJSON` | `DocumentJSON \| string` | — | Document JSON to render. A string value must be serialized ProseMirror JSON, not HTML. |
| `contentJSONRevision` | `string \| number` | — | Optional revision hint paired with `contentJSON`. Use it when your app recreates equivalent documents on rerender and you can supply a stable version or change counter. |
| `schema` | `SchemaDefinition` | `tiptapSchema` | Schema used to normalize and render the document. |
| `theme` | `EditorTheme` | — | Theme object for text, lists, mentions, and other rendering tokens. See [EditorTheme Reference](EditorTheme-Reference). |
| `style` | `StyleProp<ViewStyle>` | — | Style applied to the native viewer surface. Useful for width, margin, border, and background styling. |
| `allowBase64Images` | `boolean` | `false` | Opt-in support for `data:image/...` sources in rendered document content. Mirrors the editor's image behavior. |
| `onPressMention` | `(event: NativeProseViewerMentionPressEvent) => void` | — | Called when the user taps a rendered mention node. |

## Input Behavior

- `contentJSON` accepts either a `DocumentJSON` object or a serialized JSON string.
- Whole-document inputs normalize `{ type: 'doc', content: [] }` to a schema-valid empty document for the active schema.
- If your app recreates equivalent document objects on rerender, pair `contentJSON` with `contentJSONRevision` so the viewer can skip redundant serialization work.
- The viewer merges mention support into the render schema so mention nodes still render and `onPressMention` can resolve mention attrs.
- Malformed JSON strings fall back to an empty render and log an error.

## Sizing Behavior

The viewer measures its rendered native content and grows to match that height. It does not expose an internal scrolling mode.

Use your screen's existing `ScrollView`, `FlatList`, or other container when the document should participate in a larger scrollable layout.

## `NativeProseViewerMentionPressEvent`

```ts
interface NativeProseViewerMentionPressEvent {
  docPos: number;
  label: string;
  attrs: Record<string, unknown>;
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `docPos` | `number` | Document position of the pressed mention node. |
| `label` | `string` | Mention label resolved for the pressed node. |
| `attrs` | `Record<string, unknown>` | Mention attrs resolved from the original document JSON. Useful for IDs, user metadata, or custom mention payloads. |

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

## Related Docs

- [NativeRichTextEditor Reference](NativeRichTextEditor-Reference)
- [Mentions Guide](Mentions)
- [EditorTheme Reference](EditorTheme-Reference)
- [Schema Reference](Schema-Reference)
