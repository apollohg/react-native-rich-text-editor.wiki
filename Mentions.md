# Mentions

The mentions addon provides a native, fixed-list `@` flow. It detects a trigger while the user types, filters the configured suggestions, and shows them in the native toolbar area. A selected suggestion becomes a void `mention` node in the shared document handle.

For v1, build a schema that contains the mention node before creating the handle. The addon configures the UI; it does not change a handle's schema after creation.

## Set up a fixed suggestion list

```tsx
import { useEffect, useMemo, useRef } from 'react';
import { Button } from 'react-native';
import {
  buildMentionFragmentJson,
  createNativeEditorDocumentHandle,
  NativeRichTextEditor,
  resolveDocumentDescriptor,
  tiptapSchema,
  withMentionsSchema,
  type MentionSuggestion,
  type NativeRichTextEditorRef,
} from '@apollohg/react-native-prose-editor';

const schema = withMentionsSchema(tiptapSchema);
const descriptor = resolveDocumentDescriptor(schema);

const suggestions: readonly MentionSuggestion[] = [
  {
    key: 'ada',
    title: 'Ada Lovelace',
    label: '@ada',
    attrs: { userId: 'user_42', kind: 'person' },
  },
  {
    key: 'support',
    title: 'Support team',
    subtitle: 'Routes to the on-call queue',
    attrs: { teamId: 'support', kind: 'team' },
  },
];

export function MentionEditor() {
  const editorRef = useRef<NativeRichTextEditorRef>(null);
  const documentHandle = useMemo(
    () =>
      createNativeEditorDocumentHandle({
        initialization: { type: 'localEmpty' },
        schema,
      }),
    []
  );

  useEffect(() => () => documentHandle.destroy(), [documentHandle]);

  function insertAda() {
    editorRef.current?.insertContentJson(
      buildMentionFragmentJson(
        {
          label: '@ada',
          mentionSuggestionChar: '@',
          userId: 'user_42',
          kind: 'person',
        },
        descriptor
      )
    );
  }

  return (
    <>
      <NativeRichTextEditor
        ref={editorRef}
        documentHandle={documentHandle}
        addons={{
          mentions: {
            trigger: '@',
            suggestions,
          },
        }}
      />
      <Button title="Mention Ada" onPress={insertAda} />
    </>
  );
}
```

`trigger` is trimmed and defaults to `"@"`. Each suggestion needs a stable `key` and a non-empty `title`; `subtitle` is secondary native UI text. A missing or blank `label` becomes the suggestion's `title`.

The addon first supplies `label` and `mentionSuggestionChar: trigger`, then merges `suggestion.attrs`. That means `attrs` deliberately wins if it supplies either key. Use `attrs` for durable application metadata such as an ID, entity kind, or tenant; those values are written into the mention node.

## How insertion and rendering fit together

`withMentionsSchema()` appends the standard `mention` node unless a node of that name already exists. Its `allowUndeclaredAttrs: true` setting is intentional: it preserves application-defined metadata and mention fields such as `mentionSuggestionChar` and `mentionTheme` through JSON ingestion.

Use `mentionNodeSpec()` only when you need to inspect or extend the standard node definition. If you declare a `mention` node yourself, preserve its inline, void semantics and its undeclared-attribute policy; a narrow `attrs` map otherwise drops metadata that your app expects to round-trip. [Schema Customization](Schema-Customization) explains the common schema constraints.

`buildMentionFragmentJson(attrs, descriptor)` is the matching helper for an editor ref's `insertContentJson()`. Pass the descriptor resolved from the same schema as the handle when the document-role node is not named `doc`; this keeps the fragment root compatible with the active schema.

## Theme the editor flow

Use `theme.mentions` for the inline chip and native suggestion controls. The addon-level `theme` is a fallback; a value in `theme.mentions` takes precedence on both native implementations.

```tsx
<NativeRichTextEditor
  documentHandle={documentHandle}
  theme={{
    mentions: {
      textColor: '#124e78',
      backgroundColor: '#dcefff',
      borderColor: '#9bc8e8',
      borderWidth: 1,
      borderRadius: 8,
      fontWeight: '700',
      optionTextColor: '#152536',
      optionHighlightedBackgroundColor: '#c8e5fa',
      optionHighlightedTextColor: '#124e78',
    },
  }}
  addons={{ mentions: { suggestions } }}
/>
```

`mentionTheme` stored on an individual mention is also understood by the viewer. In v1, create that per-mention attribute in persisted JSON or a programmatic fragment; do not rely on `resolveTheme` for it (see the limitation below).

## v1 callback and query limitation

`MentionsAddonConfig` still exposes `onQueryChange`, `onSelect`, `resolveSelectionAttrs`, and `resolveTheme`, and `EditorAddonEvent` still describes the native payloads. The v1 `NativeRichTextEditor` document-handle binding does **not** forward `onAddonEvent` into those callbacks. Do not use these fields for server search, analytics, selection-time attributes, or dynamic per-mention themes in v1; keep suggestions and attributes fixed in the rendered config, or update the entire `addons` value from ordinary React state.

The exported event shapes are useful for understanding the native lifecycle, but they are not a delivered editor-prop callback in v1:

| Native event | Fields |
| --- | --- |
| `mentionsQueryChange` | `query`, `trigger`, `range: { anchor, head }`, `isActive`, optional `documentVersion` |
| `mentionsSelectRequest` | `trigger`, `suggestionKey`, `attrs`, `range`, optional `documentVersion` and `updateJson` |
| `mentionsSelect` | `trigger`, `suggestionKey`, `attrs`, optional `documentVersion` |

The corresponding public callback types would receive the full `MentionSuggestion`; `MentionSelectionAttrsEvent` additionally contains `range`. This distinction is why those types must not be treated as a working asynchronous-query API for the v1 handle binding.

## Render mentions in a viewer

`NativeProseViewer` automatically composes its schema with the standard mention node. Give its mention addon a display prefix and an `onPress` handler for application navigation.

```tsx
import { NativeProseViewer } from '@apollohg/react-native-prose-editor';

<NativeProseViewer
  contentJSON={savedDocument}
  addons={{
    mentions: {
      prefix: '@',
      theme: { textColor: '#124e78', backgroundColor: '#dcefff' },
      onPress: ({ docPos, label, attrs }) => {
        openProfile({ docPos, label, userId: String(attrs.userId) });
      },
    },
  }}
/>;
```

The press event contains the document position, the displayed label, and parsed node attributes. If the native attribute payload is not a JSON object, the viewer calls `onError` with `code: "INVALID_MENTION_ATTRIBUTES"` and does not call `onPress`. See [Viewer](Viewer) for sizing and viewer error handling.

## Configuration checklist

| Field | Use in v1 |
| --- | --- |
| `trigger?: string` | Trigger character or token; defaults to `"@"` after trimming. |
| `suggestions?: readonly MentionSuggestion[]` | Fixed list rendered and filtered natively. |
| `theme?: EditorMentionTheme` | Fallback editor suggestion/chip theme; `theme.mentions` wins. |
| `resolveSelectionAttrs` / `resolveTheme` | Exported but not forwarded by the v1 document-handle editor binding. Do not configure a workflow that depends on them. |
| `onQueryChange` / `onSelect` | Exported but not invoked by that binding. Use normal editor content callbacks if you only need persisted-document observation. |

For the type-level field definitions, see [Types and Events Reference](Types-and-Events-Reference).
