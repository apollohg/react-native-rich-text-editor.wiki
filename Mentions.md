The editor includes an optional mentions addon that provides a native `@`-mention flow with native suggestion UI shown in the editor toolbar area.

## Basic Setup

Pass an `addons` prop with a `mentions` configuration:

```tsx
import {
  NativeRichTextEditor,
  type MentionSuggestion,
} from '@apollohg/react-native-prose-editor';

const suggestions: MentionSuggestion[] = [
  { key: 'alice', title: 'Alice Chen', label: '@alice', attrs: { id: 'user_1' } },
  { key: 'ben', title: 'Ben Ortiz', label: '@ben', attrs: { id: 'user_2' } },
];

<NativeRichTextEditor
  initialContent="<p>Hello</p>"
  addons={{
    mentions: {
      trigger: '@',
      suggestions,
    },
  }}
/>;
```

When the user types `@` (or your chosen trigger) at a valid position, the native toolbar switches into mention-suggestion mode with the configured suggestions.

Inserted mention attrs always include:

- `label`
- `mentionSuggestionChar`

`mentionSuggestionChar` defaults to the configured `trigger` so mention nodes round-trip cleanly with Tiptap and other ProseMirror editors. If a suggestion sets `attrs.mentionSuggestionChar` explicitly, that value is preserved.

## Mention Suggestions

```ts
interface MentionSuggestion {
  key: string;
  title: string;
  subtitle?: string;
  label?: string;
  attrs?: Record<string, unknown>;
}
```

| Field | Type | Description |
| --- | --- | --- |
| `key` | `string` | Unique identifier for the suggestion. |
| `title` | `string` | Primary display text in the suggestion UI. |
| `subtitle` | `string` | Optional secondary text shown below the title. |
| `label` | `string` | Text displayed in the inline mention chip after insertion. Defaults to `trigger + title` if omitted. |
| `attrs` | `Record<string, unknown>` | Arbitrary attributes stored on the inserted mention node. Use this for IDs, entity types, or any metadata your app needs. The final node attrs also include `label` and `mentionSuggestionChar`. |

## Listening to Events

### Query Changes

Fires as the user types after the trigger character. Use this to filter suggestions or fetch results from an API.

```tsx
<NativeRichTextEditor
  addons={{
    mentions: {
      trigger: '@',
      suggestions,
      onQueryChange: (event) => {
        console.log(event.query);    // what the user typed after @
        console.log(event.isActive); // false when mention suggestion mode closes
      },
    },
  }}
/>;
```

```ts
interface MentionQueryChangeEvent {
  query: string;
  trigger: string;
  range: { anchor: number; head: number };
  isActive: boolean;
}
```

### Selection

Fires when the user picks a suggestion from the native mention suggestions.

```tsx
<NativeRichTextEditor
  addons={{
    mentions: {
      trigger: '@',
      suggestions,
      onSelect: (event) => {
        console.log(event.suggestion.key); // which suggestion was picked
        console.log(event.attrs);          // attrs stored on the node
      },
    },
  }}
/>;
```

```ts
interface MentionSelectEvent {
  trigger: string;
  suggestion: MentionSuggestion;
  attrs: Record<string, unknown>;
}
```

`event.attrs` contains the final attrs written to the mention node, including normalized `label`, `mentionSuggestionChar`, and any attrs added by `resolveSelectionAttrs`.

### Adding Custom Attrs at Selection Time

Use `resolveSelectionAttrs` to add or override mention attrs at the moment the user picks a suggestion.

```tsx
<NativeRichTextEditor
  addons={{
    mentions: {
      trigger: '@',
      suggestions,
      resolveSelectionAttrs: ({ suggestion, attrs, range }) => ({
        ...attrs,
        entityType: 'user',
        externalId: suggestion.key,
        selectedRange: `${range.anchor}-${range.head}`,
      }),
      onSelect: (event) => {
        console.log(event.attrs.entityType); // 'user'
      },
    },
  }}
/>;
```

```ts
interface MentionSelectionAttrsEvent {
  trigger: string;
  suggestion: MentionSuggestion;
  attrs: Record<string, unknown>;
  range: { anchor: number; head: number };
}
```

`resolveSelectionAttrs` runs synchronously. Return an object to merge extra attrs into the inserted mention node, or `null`/`undefined` to keep the defaults.

### Per-Mention Theme at Insertion Time

Use `resolveTheme` to set a per-mention theme when the user picks a suggestion. The resolved theme is stored as a `mentionTheme` attribute on the mention node and used when rendering.

```tsx
<NativeRichTextEditor
  addons={{
    mentions: {
      trigger: '@',
      suggestions,
      resolveTheme: ({ suggestion, attrs }) =>
        attrs.role === 'admin'
          ? { textColor: '#fff', backgroundColor: '#c2410c', fontWeight: '700' }
          : undefined,
    },
  }}
/>;
```

```ts
type MentionThemeResolveEvent = MentionSelectionAttrsEvent;
```

`resolveTheme` receives the same event as `resolveSelectionAttrs` (trigger, suggestion, attrs, range). Return an `EditorMentionTheme` to style this specific mention, or `null`/`undefined` to use the base `theme.mentions` tokens. The resolved theme merges over the base theme at render time.

## Styling Mentions

Style both the inline mention chip and the native mention suggestions through `theme.mentions`:

```tsx
<NativeRichTextEditor
  theme={{
    mentions: {
      textColor: '#1a5c4f',
      backgroundColor: '#daf0eb',
      borderColor: '#a8d5cb',
      borderWidth: 1,
      borderRadius: 8,
      fontWeight: '700',
      optionTextColor: '#24292f',
      optionHighlightedBackgroundColor: '#daf0eb',
      optionHighlightedTextColor: '#1a5c4f',
    },
  }}
  addons={{
    mentions: {
      trigger: '@',
      suggestions,
    },
  }}
/>;
```

The `popover*` tokens are kept as legacy aliases. The current mention UI renders in the toolbar area, not a floating popover.

See [EditorMentionTheme](EditorTheme-Reference#editormentiontheme) for the full list of tokens.

## Schema Integration

The mentions addon automatically adds a `mention` node to your schema. If you need to add it manually (for example, to customize its attributes), use the provided helpers:

```tsx
import {
  tiptapSchema,
  withMentionsSchema,
  mentionNodeSpec,
  MENTION_NODE_NAME,
} from '@apollohg/react-native-prose-editor';

// Automatic — adds the default mention node if not already present
const schema = withMentionsSchema(tiptapSchema);

// Manual — use mentionNodeSpec() to get the default spec and customize it
const customSpec = {
  ...mentionNodeSpec(),
  attrs: {
    label: { default: null },
    mentionSuggestionChar: { default: null },
    id: { default: null },
  },
};
```

If your schema tightens mention attrs, include `mentionSuggestionChar` so the trigger character has a schema-level default.

### Schema Helpers

| Export | Type | Description |
| --- | --- | --- |
| `MENTION_NODE_NAME` | `string` | The node name used for mentions (`'mention'`). |
| `mentionNodeSpec()` | `() => NodeSpec` | Returns the default mention `NodeSpec` (inline, void, with a `label` attribute). |
| `withMentionsSchema(schema)` | `(schema: SchemaDefinition) => SchemaDefinition` | Returns a new schema with the mention node added. No-op if a node named `mention` already exists. |
| `buildMentionFragmentJson(attrs)` | `(attrs: Record<string, unknown>) => DocumentJSON` | Builds a `DocumentJSON` fragment containing a single mention node with the given attributes. Useful for programmatic mention insertion via `insertContentJson`. |

## Full Configuration

```ts
interface MentionsAddonConfig {
  trigger?: string;
  suggestions?: readonly MentionSuggestion[];
  theme?: EditorMentionTheme;
  resolveSelectionAttrs?: (
    event: MentionSelectionAttrsEvent
  ) => Record<string, unknown> | null | undefined;
  resolveTheme?: (
    event: MentionThemeResolveEvent
  ) => EditorMentionTheme | null | undefined;
  onQueryChange?: (event: MentionQueryChangeEvent) => void;
  onSelect?: (event: MentionSelectEvent) => void;
}

interface EditorAddons {
  mentions?: MentionsAddonConfig;
}
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `trigger` | `string` | `'@'` | Character that activates mention suggestion mode. |
| `suggestions` | `readonly MentionSuggestion[]` | `[]` | List of available suggestions shown in the native mention suggestions. |
| `theme` | `EditorMentionTheme` | — | Mention styling. Can also be set via `theme.mentions` on the editor. |
| `resolveSelectionAttrs` | `(event) => Record<string, unknown> \| null \| undefined` | — | Synchronously merges extra attrs into the mention node when a suggestion is picked. |
| `resolveTheme` | `(event) => EditorMentionTheme \| null \| undefined` | — | Per-mention theme override stored as a `mentionTheme` attr on the node. |
| `onQueryChange` | `(event) => void` | — | Fires as the user types after the trigger character. |
| `onSelect` | `(event) => void` | — | Fires after a suggestion is inserted. When `resolveSelectionAttrs` is set, the event carries the final merged attrs. |

## `EditorAddonEvent`

Internal event type emitted by the native bridge. Prefer the addon config callbacks (`onQueryChange`, `onSelect`) — this type is exported only for advanced integrations that handle raw bridge events.

```ts
type EditorAddonEvent =
  | {
      type: 'mentionsQueryChange';
      query: string;
      trigger: string;
      range: { anchor: number; head: number };
      isActive: boolean;
    }
  | {
      type: 'mentionsSelectRequest';
      trigger: string;
      suggestionKey: string;
      attrs: Record<string, unknown>;
      range: { anchor: number; head: number };
    }
  | {
      type: 'mentionsSelect';
      trigger: string;
      suggestionKey: string;
      attrs: Record<string, unknown>;
    };
```

`mentionsSelectRequest` is emitted internally when `resolveSelectionAttrs` is configured, letting the JS side resolve the final attrs before the mention node is inserted.

## Related Docs

- [Getting Started](Getting-Started)
- [Styling Guide](Styling)
- [EditorTheme Reference](EditorTheme-Reference)
- [NativeRichTextEditor Reference](NativeRichTextEditor-Reference)
