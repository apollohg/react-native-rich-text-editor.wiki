# Markdown Shortcuts

From 2.5.0, the iOS and Android editors can format text as you type. For example, type `##` at the start of a paragraph and press **Space** to turn it into a level 2 heading. Type `**review**` to make **review** bold.

## Enable the Markdown preset

Shortcuts are off by default. Set `policy.inputRules` when you [create the document handle](Document-API-Reference#nativeeditorcreateconfig). The setting applies for the lifetime of that handle.

```tsx
import { useEffect, useMemo } from 'react';
import {
  createNativeEditorDocumentHandle,
  defaultSchema,
  RichTextEditor,
  withTaskListSchema,
} from '@apollohg/react-native-rich-text-editor';

export function NoteEditor() {
  const documentHandle = useMemo(
    () =>
      createNativeEditorDocumentHandle({
        initialization: { type: 'localEmpty' },
        schema: withTaskListSchema(defaultSchema),
        policy: { inputRules: { preset: 'markdown' } },
      }),
    []
  );

  useEffect(() => () => documentHandle.destroy(), [documentHandle]);

  return <RichTextEditor documentHandle={documentHandle} />;
}
```

The [default schema](Schema-Customization#built-in-schemas) supports headings, bullet lists, numbered lists and bold. The example adds task lists with `withTaskListSchema(defaultSchema)`. The `tiptapCompatibleSchema` preset already includes task lists. Shortcuts that your schema doesn't support stay as plain text.

## Built-in shortcuts

Start a paragraph with one of these markers, then press **Space**. The editor removes the marker and the space.

| Marker | Result |
| --- | --- |
| `#` through `######` | Heading level 1 through 6, one level per `#` |
| `-`, `+` or `*` | Bullet list |
| `1.`, `7.` or another number followed by a period | Numbered list starting at that number |
| `[ ]` | Unchecked task. Type one space between the brackets. |
| `[x]` or `[X]` | Checked task |

To try a checklist, type `[x]`, press **Space**, type `Done` and press **Return**. The original task stays checked and the next task starts unchecked.

In a paragraph directly after a numbered list ending at 6, typing `7.` and pressing **Space** continues the list. Using `1.` starts a new list.

For **bold**, type `**` on both sides of the text. The closing `**` triggers the shortcut immediately. Subsequent typing keeps the formatting you had before the shortcut. To keep the delimiters visible, escape the opening pair with a backslash, as in `\**review**`.

## Restore the typed text

Press **Backspace** immediately after a shortcut to restore the literal text, including the triggering space or closing delimiter. Moving the caret or editing the document ends this option.

[Undo](Content-and-State#undo-and-redo) reverses the edit that triggered the shortcut. If you type `##` and then press **Space**, Undo leaves `##` while immediate Backspace leaves both hashes and the space.

## Custom rules

To extend the preset, define the following rules outside `NoteEditor` and use `policy: { inputRules }` in the handle configuration. Try `h2` followed by **Space** for a level 2 heading, `7)` followed by **Space** for a list starting at 7, or `++review++` for underlined text.

```ts
import type { InputRules } from '@apollohg/react-native-rich-text-editor';

const inputRules: InputRules = {
  preset: 'markdown',
  rules: [
    {
      kind: 'block',
      match: '^h([1-6]) $',
      action: { type: 'setHeading', level: { capture: 1, as: 'integer' } },
    },
    {
      kind: 'block',
      match: '^([0-9]+)\\) $',
      action: {
        type: 'wrapInList',
        listType: 'ordered_list',
        start: { capture: 1, as: 'integer' },
      },
    },
    {
      kind: 'inline',
      open: '++',
      close: '++',
      action: { type: 'setMark', markType: 'underline' },
    },
  ],
};
```

The editor tries custom rules in array order before the preset. The first applicable rule wins. To use only your own shortcuts, omit `preset` and supply at least one rule.

- **Block rules** use a Rust regular expression string that must match the entire paragraph from its start to the caret. The space before `$` in both patterns is part of the shortcut. The pattern must consume text.
- **Inline rules** use literal opening and closing delimiters around nonblank text. The mark must be valid without extra attributes.
- **Schema names** must match your document. For example, use `ordered_list` with `defaultSchema` and `orderedList` with `tiptapCompatibleSchema`.

The following block action fields accept a fixed value or a capture. Capture groups start at 1, so `{ capture: 1, as: 'integer' }` reads the first group's digits as a number.

| Field | Fixed value | Capture conversion |
| --- | --- | --- |
| `setHeading.level` | 1 through 6 | `'integer'` reads digits. `'length'` counts Unicode scalars, such as the hashes in `###`. |
| `wrapInList.start` | Starting number for an ordered list | `'integer'` reads digits. |
| `wrapInList.checked` | `true` or `false` for a task | `'checkbox'` reads `x` or `X` as checked and a single space as unchecked. |

Use at most one of `start` and `checked` per list rule. A handle accepts up to 32 custom rules. A pattern can use up to 1,024 UTF-8 bytes and each single-line delimiter up to 64 UTF-8 bytes. Invalid patterns, missing capture groups and unsupported custom targets cause handle creation to fail with `CONFIG_INVALID`.

## When shortcuts apply

Rules run when the native keyboard commits local text, after `policy.inputFilter` has filtered it. The editor checks up to 512 Unicode scalars including the new text. Shortcuts skip code blocks and inline code and cannot cross a line break.

Pasting text, loading a document, calling editor commands and receiving remote edits do not run shortcuts. To save the formatted document as CommonMark or GitHub Flavored Markdown, see [Markdown export](Content-and-State#markdown-export).
