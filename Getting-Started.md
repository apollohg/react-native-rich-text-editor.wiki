# Getting Started

After [installing the package](Installation), add an editor to a screen. The formatting toolbar appears with the keyboard by default.

## Smallest editor

```tsx
import { RichTextEditor, useRichTextEditor } from '@apollohg/react-native-rich-text-editor';

export function NoteEditor() {
    const editor = useRichTextEditor();

    return <RichTextEditor editor={editor} placeholder="Start typing..." />;
}
```

The hook keeps your draft and undo history while `NoteEditor` stays mounted. It releases the document automatically when you leave the screen and the component unmounts.

## Load and save a draft

Pass HTML as `initialContent` and use `onContentChange` to receive the edited HTML. This example takes a save callback from the parent.

```tsx
import { RichTextEditor, useRichTextEditor } from '@apollohg/react-native-rich-text-editor';

type DraftProps = {
    html: string;
    onSave: (html: string) => void;
};

export function Draft({ html, onSave }: DraftProps) {
    const editor = useRichTextEditor({ initialContent: html });

    return <RichTextEditor editor={editor} onContentChange={onSave} />;
}
```

For ProseMirror JSON, pass the document object as `initialContent` and use `onContentChangeJSON` to receive edits.

`initialContent` applies once. To open a different note with its own undo history, use the note ID as the React `key` on the component that calls the hook.

```tsx
<Draft key={note.id} html={note.html} onSave={saveDraft} />
```

For content that changes while the same note is open, see [Controlled HTML and JSON](Content-and-State#controlled-html-and-json).

## Editor size and scrolling

The editor grows with its content by default. To scroll inside a fixed frame, give it a height.

```tsx
<RichTextEditor editor={editor} heightBehavior="fixed" style={{ height: 280 }} />
```

Set `toolbarPlacement="inline"` to keep the toolbar visible when the keyboard closes. Use `showToolbar={false}` to hide it.

## What next

- [Content and State](Content-and-State) covers saving on demand, formatting with a ref, and undo.
- [Styling](Styling) and [Toolbar Setup](Toolbar-Setup) cover the editor's appearance and controls.
- [Viewer](Viewer) shows how to display a saved document.
- [Advanced Usage](Advanced-Usage) covers sharing a document, headless access, and collaboration.
