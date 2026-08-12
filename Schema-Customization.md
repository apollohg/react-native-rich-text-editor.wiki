# Schema Customization

A schema is the document contract for a handle: it determines valid JSON and HTML, empty-document construction, commands, serialized output, viewer rendering, and collaboration snapshot compatibility. Choose it before creating a `NativeEditorDocumentHandle`; it cannot be changed for that handle later.

## Choose a starting schema

Use `tiptapSchema` for the built-in camelCase convention (`bulletList`, `listItem`, `hardBreak`, `horizontalRule`). Use `prosemirrorSchema` when existing data uses snake_case list and void-node names (`bullet_list`, `list_item`, `hard_break`, `horizontal_rule`). Both presets include the standard document, paragraph, headings, blockquote, lists, text, marks, and block `image` node.

Do not rename one preset in stored JSON and call it equivalent: node and mark names are part of the schema contract. Pass the same schema definition to every handle, viewer, persisted-document parser, and participant in one collaboration room.

### Preset node and mark tables

`tiptapSchema` uses these exact names:

| Kind | Node names |
| --- | --- |
| Structural | `doc`, `paragraph`, `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `blockquote`, `text` |
| Lists | `bulletList`, `orderedList`, `listItem` |
| Void / block nodes | `hardBreak`, `horizontalRule`, `image` |

| Mark names |
| --- |
| `bold`, `italic`, `underline`, `strike`, `link` |

`prosemirrorSchema` preserves the structural and mark names but uses these list and void-node names:

| Kind | Node names |
| --- | --- |
| Structural | `doc`, `paragraph`, `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `blockquote`, `text` |
| Lists | `bullet_list`, `ordered_list`, `list_item` |
| Void / block nodes | `hard_break`, `horizontal_rule`, `image` |

| Mark names |
| --- |
| `bold`, `italic`, `underline`, `strike`, `link` |

## Extend a schema safely

Use these public schema definitions when extending a preset:

```ts
interface SchemaDefinition {
  nodes: NodeSpec[];
  marks: MarkSpec[];
}

interface NodeSpec {
  name: string;
  content: string;
  group?: string;
  attrs?: Record<string, AttrSpec>;
  role: string;
  htmlTag?: string;
  isVoid?: boolean;
  allowUndeclaredAttrs?: boolean;
}

interface MarkSpec {
  name: string;
  attrs?: Record<string, AttrSpec>;
  excludes?: string;
  htmlTag?: 'span' | 'strong' | 'em' | 'u' | 's' | 'code' | 'a' | 'sub' | 'sup' | 'mark';
  allowUndeclaredAttrs?: boolean;
}

interface AttrSpec {
  default?: unknown;
}
```

| Spec | Field | Meaning |
| --- | --- | --- |
| `SchemaDefinition` | `nodes` / `marks` | The complete node and mark sets. |
| `NodeSpec` | `name` / `content` / `group` | Persistent JSON name, content expression, and optional content-model group. |
| `NodeSpec` | `role` / `htmlTag` / `isVoid` | Native semantic role, HTML mapping, and void-node behavior. |
| `NodeSpec` / `MarkSpec` | `attrs` | Declared persisted attribute definitions. |
| `MarkSpec` | `excludes` / `htmlTag` | Mark exclusion expression and one of the supported inert serializer tags. |
| `NodeSpec` / `MarkSpec` | `allowUndeclaredAttrs` | Explicit pass-through opt-in for undeclared JSON metadata. |
| `AttrSpec` | `default` | Value supplied when incoming JSON omits the attribute; without one the attribute is required. |

`content` uses the supported ProseMirror-style content expression grammar: node or group symbols, sequence, alternatives, parentheses, and quantifiers such as `?`, `*`, `+`, `{n}`, and `{min,max}`. A `group` gives one node one or more symbols that another node can use in its `content` expression.

Use exactly one node with `role: 'doc'` and exactly one with `role: 'text'`. The common rendering roles are `textBlock`, `list`, `listItem`, `hardBreak`, `inline`, and `block`. A valid schema must be able to construct a valid empty document: each node's required content must be satisfiable and its required attributes must have defaults.

Public handle and viewer creation require that valid, constructible schema. Invalid or unconstructible custom schemas are rejected with schema errors; do not depend on the internal `resolveDocumentSchema()` fallback as an application recovery path or expect a public handle/viewer to silently switch to `tiptapSchema`. Use `resolveDocumentDescriptor()` only after supplying a valid schema, to obtain its root name and empty-document shape for fragment construction.

## A complete custom-root schema

This compact article schema changes the document root from `doc` to `article`, adds a typed callout block, and adds a serializable `highlight` mark. Its defaults make an empty document constructible.

```tsx
import { useEffect, useMemo } from 'react';
import {
  createNativeEditorDocumentHandle,
  NativeProseViewer,
  NativeRichTextEditor,
  resolveDocumentDescriptor,
  type DocumentJSON,
  type SchemaDefinition,
} from '@apollohg/react-native-prose-editor';

const articleSchema: SchemaDefinition = {
  nodes: [
    { name: 'article', content: 'block+', role: 'doc' },
    {
      name: 'paragraph',
      content: 'inline*',
      group: 'block',
      role: 'textBlock',
      htmlTag: 'p',
    },
    {
      name: 'callout',
      content: 'inline*',
      group: 'block',
      role: 'textBlock',
      htmlTag: 'aside',
      attrs: { tone: { default: 'info' } },
    },
    { name: 'text', content: '', group: 'inline', role: 'text' },
  ],
  marks: [{ name: 'highlight', htmlTag: 'mark' }],
};

const articleDescriptor = resolveDocumentDescriptor(articleSchema);

export function ArticleEditor() {
  const documentHandle = useMemo(
    () =>
      createNativeEditorDocumentHandle({
        initialization: { type: 'localEmpty' },
        schema: articleSchema,
      }),
    []
  );

  useEffect(() => () => documentHandle.destroy(), [documentHandle]);

  return <NativeRichTextEditor documentHandle={documentHandle} />;
}

export function ArticlePreview({ content }: { content: DocumentJSON }) {
  return <NativeProseViewer contentJSON={content} schema={articleSchema} />;
}
```

`articleDescriptor.documentNodeName` is `"article"`; check that result while developing a custom root. `NativeProseViewer` must receive `articleSchema` too, otherwise its default Tiptap schema does not know the custom root or callout node.

## Attributes and pass-through metadata

Declare ordinary persisted attributes with defaults whenever the schema needs to make an empty node. For example, `attrs: { tone: { default: 'info' } }` guarantees that every callout has a value. An attribute declared as `src: {}` is required and must be present in incoming JSON.

`allowUndeclaredAttrs` is an escape hatch, not a convenience setting. By default, JSON ingestion keeps only declared attributes. Set it to `true` only for a deliberately pass-through node or mark whose arbitrary metadata is part of your application contract. The standard mention node is the main example.

## Mention and image extensions

Use the extension helpers instead of hand-copying their node specs:

```ts
import {
  tiptapSchema,
  withImagesSchema,
  withMentionsSchema,
} from '@apollohg/react-native-prose-editor';

const messageSchema = withMentionsSchema(withImagesSchema(tiptapSchema));
```

`withImagesSchema()` and `withMentionsSchema()` are no-ops when a node with the standard `image` or `mention` name already exists. The shipped presets already include `image`, so only add it when extending a schema that does not. `mentionNodeSpec()` intentionally supports undeclared metadata; do not replace it with a narrower custom node if you need mention IDs, trigger characters, or themes to survive round-trips.

The built-in `image` node is a void block node. Its helper contract is:

```ts
interface ImageNodeAttributes {
  src: string;
  alt?: string | null;
  title?: string | null;
  width?: number | null;
  height?: number | null;
}

const IMAGE_NODE_NAME = 'image';

function imageNodeSpec(name?: string): NodeSpec;
function withImagesSchema(schema: SchemaDefinition): SchemaDefinition;
function buildImageFragmentJson(
  attrs: ImageNodeAttributes,
  descriptor?: Pick<ResolvedDocumentSchema, 'documentNodeName'>
): DocumentJSON;
```

`src` is required. `alt`, `title`, `width`, and `height` default to `null` in the shipped node spec. The fragment helper creates an `image` node; it does not fetch or validate the resource. Apply [Production Limits and Errors](Production-Limits-and-Errors) image policy and URL-trust guidance wherever that JSON may render.

## Build fragments against the active root

`insertContentJson()` accepts a document fragment. For a default `doc` root, the helpers work without a descriptor. For a custom root, resolve one descriptor and reuse it:

```ts
import {
  buildDocumentFragmentJson,
  buildImageFragmentJson,
  buildMentionFragmentJson,
  resolveDocumentDescriptor,
} from '@apollohg/react-native-prose-editor';

const descriptor = resolveDocumentDescriptor(articleSchema);

const callout = buildDocumentFragmentJson(
  [
    {
      type: 'callout',
      attrs: { tone: 'warning' },
      content: [{ type: 'text', text: 'Check the laboratory result.' }],
    },
  ],
  descriptor
);

const image = buildImageFragmentJson(
  { src: 'https://cdn.example.com/report.png', alt: 'Report chart' },
  descriptor
);

const mention = buildMentionFragmentJson(
  { label: '@ada', mentionSuggestionChar: '@', userId: 'user_42' },
  descriptor
);
```

Use these fragment objects with an editor ref's `insertContentJson()`. They set the correct document-root type; they do not make a node valid in a schema that lacks it.

## Compatibility rules

- Create the handle with the final schema, fragment name, policy, and resource limits. An editor prop cannot override them.
- Store documents using the exact node names, mark names, attributes, and root name from that schema. A viewer needs the same schema for custom content.
- A collaboration room's snapshot records a schema fingerprint and fragment name. Restoring it under a changed schema or fragment name is rejected; migrate the document and start a deliberate new compatible history instead.
- Keep `resourceLimits.maxSchemaNodes` and `maxSchemaExpressionBytes` large enough for the schema you actually use, but never above the hard bounds documented in [Production Limits and Errors](Production-Limits-and-Errors).

The tables above cover the schema and preset contract needed for customization. For adjacent handle and event types, see [Types and Events Reference](Types-and-Events-Reference).
