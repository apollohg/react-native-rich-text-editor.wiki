# Content and State

Use `useRichTextEditor` for local drafts. It owns the native document for the lifetime of the component calling the hook. You can hide and remount the editor view without losing the draft while that component stays mounted.

```tsx
import {
  RichTextEditor,
  useRichTextEditor,
} from '@apollohg/react-native-rich-text-editor';

export function DraftEditor() {
  const editor = useRichTextEditor({ initialContent: '<p>Draft</p>' });
  return <RichTextEditor editor={editor} />;
}
```

## Initial content and precedence

`initialContent` accepts an HTML string or a ProseMirror JSON object. To start empty, call `useRichTextEditor()`. The default schema requires at least one block, so `{ type: 'doc', content: [] }` is invalid as initial content.

```tsx
const editor = useRichTextEditor({
    initialContent: {
        type: 'doc',
        content: [{ type: 'paragraph', content: [{ type: 'text', text: 'Hello' }] }],
    },
});
```

The hook reads its options when the component mounts. Later changes to `initialContent` leave the draft and undo history intact. To start a different draft, set the React `key` on the component calling the hook. To update the same document from React state, use a controlled prop.

| What you want | How to do it |
| --- | --- |
| Let the editor keep the working copy | [Save edits through callbacks](#uncontrolled-content) or read from the [editor ref](#imperative-editor-ref). |
| Keep HTML in React state | Pass `value` and `onContentChange`. |
| Keep ProseMirror JSON in React state | Pass `valueJSON` and `onContentChangeJSON`. |
| Work without a mounted editor or keep multiple drafts open | See [Advanced Usage](Advanced-Usage). |
| Edit a shared Yjs document | See [Collaboration](Collaboration). |

If both controlled props are present, `value` takes precedence. A controlled `valueJSON` with an empty root is normalized to the schema's empty document. Supply schema-valid content to `initialContent`, `setContentJson`, and `insertContentJson`.

Custom atom attributes are ordinary document state. Calling an atom component's `updateAttrs()` creates a revision-guarded document transaction, so the new attributes flow through JSON/HTML output, change callbacks, undo, persistence, and Yjs collaboration. See [Custom Atom Nodes](Custom-Atom-Nodes).

## Uncontrolled content

Use `onContentChange` to save HTML or `onContentChangeJSON` to save JSON. Leave `value` and `valueJSON` unset so the editor manages the working copy.

```tsx
import {
  RichTextEditor,
  useRichTextEditor,
  type DocumentJSON,
} from '@apollohg/react-native-rich-text-editor';

export function UncontrolledDraft({ save }: { save: (json: DocumentJSON) => void }) {
  const editor = useRichTextEditor();

  return (
    <RichTextEditor
      editor={editor}
      onContentChangeJSON={save}
    />
  );
}
```

## Controlled HTML and JSON

The editor has no generic `onChange` prop. Use `onContentChange` for HTML and `onContentChangeJSON` for JSON. Pair each callback with only its matching controlled prop.

```tsx
import { useState } from 'react';
import {
  RichTextEditor,
  useRichTextEditor,
} from '@apollohg/react-native-rich-text-editor';

export function ControlledHtmlEditor() {
  const [html, setHtml] = useState('<p>Hello</p>');
  const editor = useRichTextEditor({ initialContent: html });

  return (
    <RichTextEditor
      editor={editor}
      value={html}
      onContentChange={setHtml}
    />
  );
}
```

For JSON, add `valueJSONRevision` when a parent may recreate equivalent object graphs. A stable revision lets the component skip redundant serialization work.

```tsx
<RichTextEditor
  editor={editor}
  valueJSON={documentJson}
  valueJSONRevision={documentVersion}
  onContentChangeJSON={setDocumentJson}
/>;
```

`valueJSONUpdateMode` describes how external JSON replacements affect local undo history:

| Mode | Behavior |
| --- | --- |
| `"replace"` (default) | Replaces the document as an undoable boundary and retains existing history. |
| `"reset"` | Authoritatively replaces the document, discards pending native input/composition, and clears history. |

Use `replace` for app-driven edits that should remain undoable. Use `reset` for authoritative loads such as switching records or restoring a draft where prior undo history is no longer meaningful. The mode applies to controlled `valueJSON`; imperative whole-document setters preserve history, while `clearContent()` is a reset-style clear.

A reset is applied even when clearing an already-empty engine document: pending native text must still be discarded. On iOS and Android, a pending keyboard or external composition cannot restore the old content after an authoritative reset. Ordinary `replace` operations retain their composition-reconciliation behavior.

The binding recognizes a delayed controlled HTML or JSON echo of an earlier native callback. If the native document has already advanced, that stale echo is ignored instead of rolling back the newer edit or moving the caret.

## Undo and redo

Use the toolbar or call `editorRef.current?.undo()` and `editorRef.current?.redo()`. Each document has its own undo history.

One undo reverses one history group, which can contain more than one edit. Consecutive typing can be grouped; content-changing paste and cut actions create their own boundaries, separate from adjacent typing.

For [Markdown shortcuts](Markdown-Shortcuts#restore-the-typed-text), Undo reverses the edit that triggered formatting. Press Backspace immediately after a conversion to keep the literal text, including the last character you typed.

### Clipboard history

The following behaviour applies on both iOS and Android:

| Action | Undo behaviour |
| --- | --- |
| Copy | Does not change document content or add an undo entry. |
| Paste rich content | The entire insertion or selection replacement is one undo step, including its marks, nodes, and atom attributes. This also applies to supported content imported from external rich text sources. |
| Paste plain text | The entire insertion or selection replacement is one undo step, including multiple lines. This applies to `pasteMode="plainText"` and explicit Paste as Plain Text. |
| Cut | Copies the selection before deleting it. The deletion is one undo step; undo restores the deleted document content. |
| Disabled paste or a paste that makes no document change | Does not add a paste undo entry. |

For example, select an existing paragraph and paste two formatted paragraphs over it. One undo restores the original paragraph; one redo reapplies the pasted content. You do not need separate undo actions for deleting the selection and inserting its replacement. The same rule applies when pasting into a list item or blockquote.

Undo and redo change the document; they do not restore previous system clipboard contents. If a clipboard interaction first commits pending keyboard or [external text composition](External-Text-Composition), that composition is a separate edit from the clipboard action.

### Controls and history resets

Use `onHistoryStateChange` to receive `{ canUndo, canRedo }` and enable your controls. The editor ref also exposes `canUndo()` and `canRedo()` for imperative checks. The default toolbar includes undo and redo; see [Toolbar Setup](Toolbar-Setup) for custom controls.

Whole-document setters and controlled `valueJSONUpdateMode="replace"` retain history and create an undoable replacement. `clearContent()` and `valueJSONUpdateMode="reset"` clear history. See the controlled-content rules above before using a reset for an app-driven update. Remote collaboration updates do not become local undo entries.

## Change and state callbacks

From 2.1.0, tables persist through the same HTML/JSON APIs with a table-enabled schema. `onSelectionChange` can report a cell rectangle with `anchorCell`/`headCell`, and `onTableSelectionGeometryChange` reports transient window-coordinate geometry separately. See [Tables](Tables#html-json-and-clipboard) and [Tables Reference](Tables-Reference#selection-geometry).

`onContentChange` and `onContentChangeJSON` emit the current engine snapshot after a document change. The editor also exposes focused state callbacks for UI outside the native view. From 2.1.2, `onActiveStateChange` fires once when a document first binds, using that document's actual state:

| Callback | Use it for |
| --- | --- |
| `onSelectionChange(selection)` | Selection-aware app UI. Positions are engine document positions. |
| `onActiveStateChange(activeState)` | Enabling formatting controls and reading an active link's attributes. |
| `onHistoryStateChange(historyState)` | Enabling undo and redo controls. |
| `onFocus` / `onBlur` | Screen-level focus behavior. |
| `onLocalCommit` | Application notification after a successful local mutation; native collaboration transport does not depend on it. |

`EditorUpdate` is the exported snapshot shape behind native render updates. It contains `renderElements`, `selection`, `activeState`, and `historyState` (plus optional render-block patch/document-version fields). Application UI normally consumes the callbacks above rather than native render elements directly.

The important state types are:

- `Selection`: a text selection with optional `anchor`/`head`, a node selection with optional `pos`, or `{ type: 'all' }`.
- `ActiveState`: maps of active marks, mark attributes, nodes, and commands, plus `allowedMarks` and `insertableNodes`. For example, `activeState.markAttrs.link.href` is the active link target.
- `HistoryState`: `{ canUndo, canRedo }`.
- `DocumentJSON`: intentionally schema-dependent ProseMirror JSON.

See [Types and Events Reference](Types-and-Events-Reference) for their complete definitions.

## Imperative editor ref

Use a `RichTextEditorRef` for operations tied to the mounted editor and its current selection:

```tsx
import { useRef } from 'react';
import { Button } from 'react-native';
import {
  RichTextEditor,
  useRichTextEditor,
  type RichTextEditorRef,
} from '@apollohg/react-native-rich-text-editor';

export function EditorActions() {
  const editor = useRichTextEditor();
  const editorRef = useRef<RichTextEditorRef>(null);

  return (
    <>
      <Button title="Bold" onPress={() => editorRef.current?.toggleMark('bold')} />
      <RichTextEditor ref={editorRef} editor={editor} />
    </>
  );
}
```

Call the ref from a button or another event handler: `focus()`, `toggleMark('bold')`, `setLink(href)`, `insertImage(src, attrs)`, and `clearContent()` are common examples. The full ref provides focus/blur, mark/link/blockquote/heading/paragraph/list commands, list indent/outdent, node/text/HTML/JSON/image insertion, whole-document HTML/JSON setters, getters, caret geometry, and undo/redo. See [RichTextEditor Reference](RichTextEditor-Reference) for the complete method list and [Links and Images](Links-and-Images) for link/image workflows.

## Lightweight document notifications

Use `onDocumentChange` to mark a draft dirty without exporting its content on every edit. It reports `{ documentRevision, origin }` for a new revision, including controlled updates, history changes, and remote edits. Initial readiness and selection changes do not trigger it.

```tsx
<RichTextEditor
    editor={editor}
    onDocumentChange={({ documentRevision, origin }) => {
        markDraftDirty(documentRevision, origin);
    }}
/>
```

Here `markDraftDirty` is your application's dirty-state handler. Read `getContentJson()` or `getContent()` when your save action runs. With no controlled value and no HTML/JSON content callback, the binding avoids exporting content during revision refreshes. Adding `onDocumentChange` does not eliminate exports required by a controlled value or `onContentChange`/`onContentChangeJSON`. It is a revision notification, not a transport trigger or a snapshot payload.

`getTextContent(options?)` queries the document directly. It returns the text without markup or atom labels, and literal `&` and `<` stay literal characters, not HTML entities. By default, text blocks are joined with nothing between them, so `<p>Hello.</p><p>World</p>` reads as `Hello.World`. Pass `blockSeparator` to put a string between text blocks:

```tsx
const paragraphs = editorRef.current?.getTextContent({ blockSeparator: '\n' }).split('\n');
```

The separator goes before every text block except the first: each paragraph, heading, and code block, including those nested in lists, blockquotes, and table cells. Empty paragraphs count, so splitting on the separator returns one entry per text block. Hard breaks and line breaks inside a code block are not text blocks and add nothing. A result larger than the editor's derived output limit throws `DOCUMENT_LIMIT_EXCEEDED`. Use `getIsEmpty()` for the engine's emptiness decision; an image-only document can have empty text while still containing content. See [Headless access](Advanced-Usage#headless-access) to read content without a mounted editor.

## Markdown export

Call `getContentMarkdown()` on the editor ref to export CommonMark. Use `flavor: 'gfm'` for GitHub Flavored Markdown, including task markers, strikethrough, and eligible pipe tables. Export works independently of [Markdown Shortcuts](Markdown-Shortcuts).

```ts
const markdown = editorRef.current?.getContentMarkdown();
const gfm = editorRef.current?.getContentMarkdown({ flavor: 'gfm' });
```

`MarkdownExportOptions` accepts only `flavor?: 'commonmark' | 'gfm'`. Standard paragraphs, headings, lists, blockquotes, code, links, images, and hard breaks use Markdown syntax where their schema semantics allow it. Unsupported formatting, custom nodes, mentions, and tables that cannot be represented as simple GFM pipe tables use HTML fallback to preserve content and attributes. CommonMark also uses HTML fallback for GFM-only constructs. Export reads document state without creating an edit, history entry, or collaboration update.
