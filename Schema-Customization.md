# Schema Customization

A schema is the document contract for a handle. It determines valid JSON and HTML, empty-document construction, commands, serialized output, viewer rendering, and collaboration snapshot compatibility. Choose it before creating a `NativeEditorDocumentHandle`; it cannot be changed for that handle later.

## Built-in schemas

`defaultSchema` is the default for handles and viewers. It is the same object as `prosemirrorSchema`, uses ProseMirror `snake_case` list and void-node names, and retains `codeBlock` for code blocks. `tiptapCompatibleSchema` uses Tiptap-compatible camelCase list and void-node names.

| Preset | Lists | Void nodes |
| --- | --- | --- |
| `defaultSchema` / `prosemirrorSchema` | `bullet_list`, `ordered_list`, `list_item` | `hard_break`, `horizontal_rule`, `image` |
| `tiptapCompatibleSchema` | `bulletList`, `orderedList`, `listItem` | `hardBreak`, `horizontalRule`, `image` |

Both presets expose `doc`, `paragraph`, `heading`, `blockquote`, `codeBlock`, and `text`, plus the marks `bold`, `italic`, `underline`, `strike`, `code`, `link`, and (from 2.2.0) `textStyle`. A heading is represented publicly as `{ type: 'heading', attrs: { level: 1..6 } }`; the schema projection maps it to the native `h1` through `h6` variants.

For camelCase documents, pass `tiptapCompatibleSchema` explicitly to every handle and viewer. For snake_case documents, omit `schema` or use `defaultSchema`.

Each compiled preset also has a keyed authoring form: `defaultSchemaSpec`, `prosemirrorSchemaSpec`, and `tiptapCompatibleSchemaSpec`.

`tiptapCompatibleSchema` also includes `taskList` and `taskItem`. Task items contain `paragraph block*`, support nested lists, and declare a boolean `checked` attribute defaulting to `false`. For the default/ProseMirror schema, use `withTaskListSchema(defaultSchema)` and pass the result to both the handle and viewer. The helper adds missing task nodes without replacing existing declarations. `TASK_LIST_NODE_NAME` and `TASK_ITEM_NODE_NAME` are exported for commands and document construction.

Task-list HTML round trips use Tiptap's `data-type` discriminators, `data-checked` attributes, and checkbox label/content wrappers. An empty `data-checked` value or `"true"` means checked; any other value or a missing attribute means unchecked. Plain `ul`/`li` markup remains an ordinary bullet list. Yjs stores `checked` as a boolean.

Both presets declare `codeBlock.attrs.language` with a default of `null`. Set it in JSON to record the code language; optional syntax coloring is configured through an addon, not through a different node type. See [Code Syntax Highlighting](Code-Syntax-Highlighting).

Do not rename stored node types and assume the result is equivalent. Node names, mark names, projections, attributes, and HTML rules are part of schema identity and the collaboration fingerprint.

## Author a keyed schema

`defineSchema()` accepts a ProseMirror-shaped `SchemaSpec` keyed by public JSON node and mark names and compiles it into the serializable `SchemaDefinition` used by native code.

```ts
import {
  defineSchema,
  resolveDocumentDescriptor,
} from '@apollohg/react-native-rich-text-editor';

const articleSchema = defineSchema({
  nodes: {
    article: { content: 'block+', role: 'doc' },
    paragraph: {
      content: 'inline*',
      group: 'block',
      parseDOM: [{ tag: 'p' }],
      toDOM: ['p', 0],
    },
    callout: {
      content: 'inline*',
      group: 'block',
      attrs: { tone: { default: 'info' } },
      parseDOM: [{ tag: 'aside' }],
      toDOM: ['aside', 0],
    },
    text: { group: 'inline' },
  },
  marks: {
    highlight: {
      parseDOM: [{ tag: 'mark' }],
      toDOM: ['mark', 0],
    },
  },
});

const articleDescriptor = resolveDocumentDescriptor(articleSchema);
```

`articleDescriptor.documentNodeName` is `article`. Pass `articleSchema` to the handle and every `RichTextViewer` that renders its content.

### `SchemaSpec`

| Field | Contract |
| --- | --- |
| `nodes` | Required record keyed by the public JSON node type. |
| `marks` | Optional record keyed by the public JSON mark type. |
| `atoms` | Optional `AtomNodeDefinition[]` composed into the compiled schema. See [Custom Atom Nodes](Custom-Atom-Nodes). |

### `SchemaNodeSpec`

| Field | Contract |
| --- | --- |
| `content` | ProseMirror-style content expression. Defaults to an empty leaf. |
| `group` | Space-separated content groups such as `block` or `inline`. |
| `attrs` | Declared persisted attributes. An `AttrSpec` without `default` is required. |
| `role` | Optional native semantic role. Common `doc`, `paragraph`, and `text` shapes are inferred; use `heading` for an attribute-projected heading. |
| `tableRole` | From 2.1.0: `table`, `row`, `cell`, or `header_cell`, identifying table behavior independently of public node names. |
| `parseDOM` | Declarative input tag rules with optional fixed attrs. |
| `toDOM` | One static `[tag]` or `[tag, 0]` output, or an attribute-driven output projection. |
| `html` | `NodeHtmlRules` for tag discriminators and mapped attributes on void or container nodes. |
| `htmlClassMap` | Maps attribute values to HTML classes for import and export; see [Attribute classes](#attribute-classes). |
| `isVoid` | Marks a node with no editable content. |
| `allowUndeclaredAttrs` | Explicit pass-through opt-in for undeclared JSON metadata. |

`SchemaMarkSpec` supports `attrs`, `excludes`, `inclusive`, `parseDOM`, `toDOM`, and `allowUndeclaredAttrs`. Custom mark HTML output is restricted to inert supported tags: `span`, `strong`, `em`, `u`, `s`, `code`, `a`, `sub`, `sup`, and `mark`.

`content` supports node or group symbols, sequences, alternatives, parentheses, and `?`, `*`, `+`, `{n}`, and `{min,max}` quantifiers. A valid schema has exactly one document role and one text role and can construct a valid empty document.

## Attribute-driven node projections

Use an `AttributeDOMOutputSpec` when one public JSON node type maps to several native HTML variants. The built-in heading is the canonical example:

```ts
const heading = {
  content: 'inline*',
  group: 'block',
  role: 'heading' as const,
  attrs: { level: { default: 1 } },
  parseDOM: [1, 2, 3, 4, 5, 6].map((level) => ({
    tag: `h${level}`,
    attrs: { level },
  })),
  toDOM: {
    switchOn: 'level',
    cases: {
      1: ['h1', 0],
      2: ['h2', 0],
      3: ['h3', 0],
      4: ['h4', 0],
      5: ['h5', 0],
      6: ['h6', 0],
    },
  },
};
```

The switch attribute must be declared and use one consistent scalar type. When `parseDOM` is supplied, its rules must map one-to-one to the output cases. The compiled native variants retain a JSON projection back to the public type and discriminator attribute.

The related public types are `ParseDOMRule`, `DOMOutputSpec`, `AttributeDOMOutputSpec`, and `NodeJSONProjection`.

## Declarative HTML rules

`NodeHtmlRules` supports mapped attributes on void and container nodes. Containers retain their child content during parsing and serialization:

```ts
interface NodeHtmlRules {
  tag: string;
  staticAttrs?: Record<string, string>;
  attrMap?: Record<string, string>;
}
```

`staticAttrs` must provide a discriminator that identifies the node before tag-only fallback when parsing. `attrMap` maps every declared JSON attribute to a unique HTML attribute without colliding with the discriminator. Prefer `defineAtomNode()` for component-backed atoms because it validates safe tags, fills default `data-*` mappings, and rejects incomplete, ambiguous, or colliding rules. See [Custom Atom Nodes](Custom-Atom-Nodes).

## Attribute classes

`htmlClassMap` maps attribute values to HTML classes, for content written by an editor that stores formatting as classes. Each key is a declared attribute, and each entry maps one of its values to a class name. Any node can declare one. On a heading declared through `toDOM` cases, the map applies to every level.

This schema reads and writes Quill's alignment classes on paragraphs and headings:

```ts
import { defineSchema, tiptapCompatibleSchemaSpec } from '@apollohg/react-native-rich-text-editor';

const quillAlignment = {
  textAlign: {
    left: 'ql-align-left',
    center: 'ql-align-center',
    right: 'ql-align-right',
    justify: 'ql-align-justify',
  },
};

const schema = defineSchema({
  ...tiptapCompatibleSchemaSpec,
  nodes: {
    ...tiptapCompatibleSchemaSpec.nodes,
    paragraph: {
      ...tiptapCompatibleSchemaSpec.nodes.paragraph,
      htmlClassMap: quillAlignment,
    },
    heading: {
      ...tiptapCompatibleSchemaSpec.nodes.heading,
      htmlClassMap: quillAlignment,
    },
  },
});
```

On import, an element with a mapped class gets that attribute value, so `<p class="ql-align-center">Hi</p>` loads as a centred paragraph. Other classes on the element are ignored. An inline `text-align` style on the same element takes precedence over a class, as it does in CSS.

On export, a value with a mapped class is written as that class instead of its usual HTML form, so the content goes back to the other editor unchanged. A value without a mapping is written as before; for example, an unmapped alignment is still written as `style="text-align:…"`. Markdown export uses the same rules wherever it falls back to HTML.

Each mapped value must be valid for its attribute. A `justify` mapping needs 2.5.0 or later and a `textAlign` attribute whose `enum` includes `justify`, as in both built-in schemas. Class names must be non-empty, contain no whitespace, and be unique within the node. A node that already uses the `class` attribute, as a declared attribute or in its `html` rules, cannot also declare `htmlClassMap`. A schema that breaks these rules fails to load. The map changes only HTML import and export, not documents, so it does not affect the schema fingerprint.

## Compiled schema types

`SchemaDefinition`, `NodeSpec`, and `MarkSpec` are the lower-level serializable forms sent to the native engine. `defineSchema()` produces them and should be the ordinary authoring path.

| Type | Important fields |
| --- | --- |
| `SchemaDefinition` | `nodes: NodeSpec[]`, `marks: MarkSpec[]` |
| `NodeSpec` | `name`, `content`, `role`, optional `tableRole`, `group`, `attrs`, `htmlTag`, `html`, `htmlClassMap`, `json`, `isVoid`, `allowUndeclaredAttrs` |
| `MarkSpec` | `name`, optional `attrs`, `excludes`, `inclusive`, `htmlTag`, `allowUndeclaredAttrs` |
| `NodeJSONProjection` | Public `type` and optional fixed `attrs` for a compiled native variant. |
| `AttrSpec` | Optional `default`, `type`, `validate`, `enum`, `min`, and `max`; omitting `default` makes the attribute required. |
| `AttrSpec.validate` | ProseMirror type names joined by `\|`, such as `'number\|null'`. Types attributes imported from HTML; see [Typing attributes imported from HTML](Custom-Atom-Nodes#typing-attributes-imported-from-html). |

Attribute types are `string`, `number`, `boolean`, `object`, or `array`. Bounds require a compatible explicit type and apply to numeric values, Unicode string lengths, or array lengths. Enum values must share one JSON type. Constraints validate defaults, imports, and mutation candidates and contribute to the schema fingerprint. For inferred component and fragment types, see [Custom Atom Nodes](Custom-Atom-Nodes).

`allowUndeclaredAttrs` is an escape hatch, not a convenience setting. Use it only when arbitrary persisted metadata is a deliberate part of the node or mark contract. Atom definitions do not allow it.

## Table extension

From 2.1.0, `withTablesSchema(defaultSchema)` adds the four ProseMirror-named table roles without mutating the base schema. The built-in presets remain table-free unless extended. For Tiptap-named stored content, use `withTablesSchema(tiptapCompatibleSchema, { preset: 'tiptap' })`; the table preset is not inferred from the base schema. `options.names` can supply all four custom names.

Adding table roles changes the schema fingerprint, including for an otherwise table-free document. Choose the extended schema before creating the handle, use it for every viewer/peer, and migrate room snapshots deliberately. Conflicting or incomplete role declarations are rejected. See [Tables](Tables#prosemirror-tiptap-and-custom-names) and [Tables Reference](Tables-Reference#schema-helpers).

## Mention, image, and atom extensions

Use extension helpers instead of copying shipped node specs:

```ts
import {
  defaultSchema,
  withAtomsSchema,
  withImagesSchema,
  withMentionsSchema,
} from '@apollohg/react-native-rich-text-editor';

const messageSchema = withAtomsSchema(
  withMentionsSchema(withImagesSchema(defaultSchema)),
  atomDefinitions
);
```

`withImagesSchema()` and `withMentionsSchema()` return the input unchanged when it already has the standard `image` or `mention` node. The presets already include `image`. `withAtomsSchema()` similarly adds each definition once but rejects a conflicting node with the same name or ambiguous atom HTML rules.

The image helpers remain `IMAGE_NODE_NAME`, `ImageNodeAttributes`, `imageNodeSpec()`, `withImagesSchema()`, and `buildImageFragmentJson()`. The standard image has required `src` and nullable `alt`, `title`, `width`, and `height` attributes.

## Inline content nodes

A node with `group: 'inline'` and `content: 'text*'` is an inline content node. `role: 'inline'` is inferred from the group, and `isVoid` stays unset. The editor and viewer render it as a styled, pressable box. Insert it with `insertContentJson()`, style it with `theme.inlineNodes`, and keep it identical to the Tiptap `Node.create` declaration so stored documents interoperate.

```ts
const schema = defineSchema({
  ...prosemirrorSchemaSpec,
  nodes: {
    ...prosemirrorSchemaSpec.nodes,
    tag: {
      group: 'inline',
      content: 'text*',
      role: 'inline',
      attrs: { id: { default: null } },
    },
  },
});
```

See [Inline Content Nodes](Inline-Content-Nodes) for the complete contract. Unlike `mention`, which is a void node, its text is real document content.

## Build fragments against the active root

`insertContentJson()` accepts a document fragment. For a custom root, resolve its descriptor and reuse it:

```ts
const descriptor = resolveDocumentDescriptor(articleSchema);

const callout = buildDocumentFragmentJson(
  [
    {
      type: 'callout',
      attrs: { tone: 'warning' },
      content: [{ type: 'text', text: 'Check the result.' }],
    },
  ],
  descriptor
);

const image = buildImageFragmentJson(
  { src: 'https://cdn.example.com/report.png', alt: 'Report chart' },
  descriptor
);
```

The helpers set the document-root type; they do not make an undeclared node valid.

## Compatibility rules

- Create a handle with the final schema, fragment name, policy, and resource limits. An editor prop cannot override them.
- Use the same schema for stored content, viewers, and every participant in a collaboration room.
- A room snapshot records the schema fingerprint and fragment name. A changed schema requires an explicit content migration and compatible history strategy.
- Invalid or unconstructible schemas are rejected with schema errors; public handle or viewer creation does not silently substitute a fallback schema.
- Keep `maxSchemaNodes` and `maxSchemaExpressionBytes` large enough for the schema while staying within the hard bounds in [Production Limits and Errors](Production-Limits-and-Errors).

For handle construction and schema exports, see [Document API Reference](Document-API-Reference).

## Mark boundary behaviour

From 2.2.0, `SchemaMarkSpec` and compiled `MarkSpec` accept `inclusive?: boolean` (default true). It controls whether typing at a mark's edge inherits the mark. Both built-in schemas set `link.inclusive` to false, so typing after a link does not extend it. Typing inside the link still inherits it; explicit mark commands can set formatting for new input. Custom marks retain inclusive behaviour unless configured otherwise. Inclusivity participates in schema identity.

The presets also now include `textStyle` with `color: { default: null }` and `textAlign: { default: null, enum: [null, 'left', 'center', 'right', 'justify'] }` on paragraphs and headings. These change the preset fingerprints; `justify` was added in 2.5.0 and changes them again. Existing custom schemas need explicit declarations to support the new formatting. See [Text Colour and Alignment](Styling#text-colour) and [schema compatibility across clients](Collaboration#schema-compatibility-across-clients).
