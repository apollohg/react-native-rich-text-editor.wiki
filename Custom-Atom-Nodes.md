# Custom Atom Nodes

Custom atoms are schema-declared block void nodes whose editable presentation is a React component supplied by the application. Use them for persisted, interactive document objects such as counters, status cards, embeds, or structured controls that do not contain editable prose.

The schema owns the node and its attributes. `NativeRichTextEditor` owns mounting the component into the native text layout. The component can update declared attributes through a revision-guarded document transaction, so its state survives JSON or HTML persistence, undo, collaboration, and a later editing session.

## Define and mount an atom

Define the component, its attributes, and its HTML representation together. Add the definition to the handle schema and pass it to the editor's `atoms` prop:

```tsx
import { useEffect, useMemo, useRef } from 'react';
import { Pressable, Text, View } from 'react-native';
import {
  AtomUpdateAttrsError,
  createNativeEditorDocumentHandle,
  defaultSchema,
  defineAtomNode,
  defineSchema,
  NativeRichTextEditor,
  withAtomsSchema,
  type AtomComponentProps,
  type NativeRichTextEditorRef,
} from 'react-native-rich-text-editor';

function CounterCard({ attrs, selected, updateAttrs }: AtomComponentProps) {
  const title = String(attrs.title);
  const count = Number(attrs.count);

  const increment = async () => {
    try {
      await updateAttrs({ count: count + 1 });
    } catch (error) {
      if (error instanceof AtomUpdateAttrsError) {
        console.warn(error.code);
      }
    }
  };

  return (
    <View accessibilityState={{ selected }}>
      <Text>{title}</Text>
      <Pressable onPress={increment}>
        <Text>Count: {count}</Text>
      </Pressable>
    </View>
  );
}

const counterCard = defineAtomNode({
  name: 'counterCard',
  attrs: {
    title: { default: 'Untitled counter' },
    count: { default: 0 },
  },
  html: {
    tag: 'div',
    staticAttrs: { 'data-type': 'counter-card' },
    attrMap: { title: 'data-title', count: 'data-count' },
  },
  component: CounterCard,
  estimatedHeight: 120,
});

const schema = withAtomsSchema(defaultSchema, [counterCard]);

export function CounterEditor() {
  const editorRef = useRef<NativeRichTextEditorRef>(null);
  const documentHandle = useMemo(
    () =>
      createNativeEditorDocumentHandle({
        schema,
        initialization: { type: 'localHtml', html: '<p>Counter demo</p>' },
      }),
    []
  );

  useEffect(() => () => documentHandle.destroy(), [documentHandle]);

  return (
    <NativeRichTextEditor
      ref={editorRef}
      documentHandle={documentHandle}
      atoms={[counterCard]}
    />
  );
}
```

The same definitions can be composed while authoring a keyed schema:

```ts
const schema = defineSchema({
  nodes: {
    doc: { content: 'block+' },
    paragraph: { content: 'inline*', group: 'block', toDOM: ['p', 0] },
    text: { group: 'inline' },
  },
  atoms: [counterCard],
});
```

The handle and editor have separate responsibilities: the handle schema must contain every atom node that may occur in the document, while `atoms` supplies the React renderers for this mounted editor. If the schema contains a custom void block without a matching renderer, the editor shows a built-in chip instead of an invisible blank line.

## Insert atoms

Insert a node with its schema defaults through the editor ref:

```ts
editorRef.current?.insertNode(counterCard.name);
```

Use the definition's fragment helper when the inserted atom needs explicit attributes:

```ts
editorRef.current?.insertContentJson(
  counterCard.buildFragmentJson({ title: 'Sample item', count: 10 })
);
```

`buildFragmentJson()` uses `doc` as the root by default. For a custom document root, pass the descriptor returned by `resolveDocumentDescriptor(schema)` as its second argument.

Atoms participate in native selection and deletion as one document node. A component receives `selected: true` for a node selection, an all selection, or a text range that fully covers it. Backspace at the adjacent boundary removes the atom through the normal editor transaction path.

## Persist interactive state

`updateAttrs(partial)` updates only the supplied declared attributes and returns a promise. A successful update changes the authoritative document; it is not component-local state. Save the resulting `onContentChangeJSON` or `onContentChange` output and initialize another compatible handle with that JSON or HTML to restore the same attributes in a later session.

For example, the counter above is represented in JSON as:

```json
{
  "type": "counterCard",
  "attrs": { "title": "Sample item", "count": 10 }
}
```

Its HTML representation is equivalent to:

```html
<div data-type="counter-card" data-title="Sample item" data-count="10"></div>
```

Updates also create normal undo entries and local commits. On a room handle, they enter the shared Yjs document and reach other editors using the same schema. Treat `attrs` as the rendered snapshot: await `updateAttrs()` and let the next props update drive the component rather than maintaining a second durable copy.

### Update failures

`updateAttrs()` rejects with `AtomUpdateAttrsError`. Its `code` is:

| Code | Meaning |
| --- | --- |
| `not-applicable` | The position no longer identifies an applicable atom, or the partial update cannot apply. |
| `stale-revision` | The document changed before the revision-guarded update could apply. Re-read the next props before deciding whether to retry the user intent. |
| `not-ready` | The handle is unavailable, destroyed, or not ready. |
| `engine-error` | The engine rejected or could not complete the update. |

Only attributes declared in the atom definition can be changed. Do not use `allowUndeclaredAttrs`; atom definitions reject that escape hatch.

## HTML rules

`html` is required so JSON and HTML conversion can identify the atom and preserve every declared attribute.

| Field | Contract |
| --- | --- |
| `tag` | A safe lowercase HTML tag for the void element. |
| `staticAttrs` | At least one fixed discriminator, such as `data-type="counter-card"`. |
| `attrMap` | Maps every declared node attribute to one unique HTML attribute. When omitted, names are converted to kebab-cased `data-*` attributes. |

Every declared attribute must have a mapping. Mapping targets must be unique and cannot collide with `staticAttrs`. Event-handler attributes and unsafe tags or attributes are rejected. Atom definitions using the same tag must have unambiguous static discriminators. Scalar values round-trip directly; supported structured values are JSON-encoded in HTML and restored on parsing.

## API reference

### `AtomNodeConfig` and `AtomNodeDefinition`

| Field | Contract |
| --- | --- |
| `name` | Required non-empty node name. Reserved wire names are rejected. |
| `attrs` | Optional declared `Record<string, AttrSpec>`. An omitted default makes the attribute required. |
| `html` | Required `NodeHtmlRules` for lossless parsing and serialization. |
| `component` | Required `AtomComponent`. |
| `estimatedHeight` | Optional non-negative initial layout estimate; defaults to `0`. Native layout replaces it with the measured component height. |
| `nodeSpec` | Compiled block, void `NodeSpec` exposed by the returned definition. |
| `buildFragmentJson(attrs?, descriptor?)` | Builds a one-atom `DocumentJSON` fragment for insertion. |

### `AtomComponentProps`

| Prop | Type | Meaning |
| --- | --- | --- |
| `attrs` | `Record<string, unknown>` | Current persisted attributes. |
| `selected` | `boolean` | Whether the editor selection covers the atom; always false in a viewer. |
| `readOnly` | `boolean` | Reflects `!editable` in an editor and the viewer’s `readOnly` prop. |
| `isViewer` | `boolean` | True in `NativeProseViewer`, false in `NativeRichTextEditor`. |
| `nodeType` | `string` | The schema node name. |
| `updateAttrs` | `(partial: Record<string, unknown>) => Promise<void>` | Revision-guarded declared-attribute update. |

### Composition and low-level helpers

| Export | Contract |
| --- | --- |
| `defineAtomNode(config)` | Validates and compiles one component-backed block atom. |
| `withAtomsSchema(schema, atoms)` | Adds definitions once, rejects conflicting node specs, and checks HTML-rule ambiguity. |
| `serializeEditorAtoms(atoms?)` / `SerializedEditorAtoms` | Serializes registered node types and estimated heights for the native editor boundary. Most applications do not call this directly. |
| `AtomInstance` / `collectAtomInstances()` | Derives mounted atom identity, attrs, and document position from render blocks. |
| `applyRenderPatch()` | Applies a `RenderBlocksPatch` to previously prepared render blocks. |
| `atomSelected()` | Tests whether an engine selection covers one atom position. |
| `DEFAULT_ATOM_CHIP_HEIGHT` | `32`, used for the fallback chip. |
| `NATIVE_VOID_BLOCK_TYPES` | Built-in native void blocks excluded from custom atom mounting unless explicitly registered. |

## Viewer interactions

Pass definitions to `NativeProseViewer` through `atoms`; the viewer composes their schemas for both HTML and JSON. Components receive `isViewer: true`, `selected: false`, and `readOnly` (true by default). Set `readOnly={false}` to allow interactions. Components can use their own callbacks/local state or call `updateAttrs(partial)` through the optional `onUpdateAtomAttrs` viewer callback.

`onUpdateAtomAttrs({ nodeType, docPos, attrs, partial })` returns void or a promise. The viewer never changes or stores document attributes: the app handles the request and supplies updated content. The update promise settles with the handler, including its failures. Use persisted ID attributes for durable identity; `docPos` identifies a position in the current content snapshot.

Missing handlers and read-only updates reject with `not-applicable`, replaced-content callbacks reject with `stale-revision`, and unmounted-viewer callbacks reject with `not-ready`. Only declared attributes can be requested. See `example/components/ViewerCounterExample.tsx` for a complete state-owned counter.

## Current limits

- Atoms are block-level. Both the editor and `NativeProseViewer` mount registered React components.
- `NativeProseViewer` uses native fallback rendering for unregistered nodes.
- Atom components are not virtualized. Avoid mounting an unbounded number of expensive components in one editor.
- The React component controls its own visual accessibility and interactive children. Use ordinary React Native controls such as `Pressable`; the document engine still owns node selection, deletion, attributes, undo, and collaboration.

See [Schema Customization](Schema-Customization) for the keyed schema API and [Content and State](Content-and-State) for persistence choices.
