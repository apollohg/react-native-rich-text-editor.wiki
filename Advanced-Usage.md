# Advanced Usage

For a local input, start with [`useRichTextEditor`](Getting-Started). You can configure a schema, editing policy, and limits directly on the hook. Formatting commands and content getters are available on the [editor ref](RichTextEditor-Reference#ref-api).

Use a `NativeEditorDocumentHandle` when your app needs to own the document independently of the editor view. Pass exactly one of `editor` or `documentHandle` to `RichTextEditor`.

| What you need | Where to start |
| --- | --- |
| Set the initial caret or share a document across screens | [Create a document handle](#create-a-document-handle) |
| Read or update a document without mounting an editor | [Headless access](#headless-access) |
| Switch drafts while keeping the keyboard open | [Rebind a mounted editor](#rebind-a-mounted-editor) |
| Join a shared room or restore a room snapshot | [Collaboration](Collaboration) |
| Subscribe to native errors | [Observe native errors](#observe-native-errors) |

## Create a document handle

This example opens an HTML draft with the caret at the end. The parent owns the document. Switching between the editor and a plain-text preview preserves the edits and undo history.

```tsx
import { useEffect, useState } from 'react';
import { Button, Text } from 'react-native';
import {
    createNativeEditorDocumentHandle,
    RichTextEditor,
    useNativeEditorDocument,
    type NativeEditorDocumentHandle,
} from '@apollohg/react-native-rich-text-editor';

export function DraftScreen({ initialHtml }: { initialHtml: string }) {
    const [html] = useState(initialHtml);
    const [handle, setHandle] = useState<NativeEditorDocumentHandle | null>(null);
    const [preview, setPreview] = useState(false);

    useEffect(() => {
        const document = createNativeEditorDocumentHandle({
            initialization: { type: 'localHtml', html, selection: 'end' },
        });
        setHandle(document);
        return () => document.destroy();
    }, [html]);

    if (!handle) return null;

    return (
        <>
            <Button
                title={preview ? 'Edit' : 'Preview'}
                onPress={() => setPreview(current => !current)}
            />
            {preview ? (
                <Preview handle={handle} />
            ) : (
                <RichTextEditor documentHandle={handle} autoFocus />
            )}
        </>
    );
}

function Preview({ handle }: { handle: NativeEditorDocumentHandle }) {
    const document = useNativeEditorDocument({ handle });
    if (!document.isReady) return null;

    return <Text>{document.getTextContent({ blockSeparator: '\n' })}</Text>;
}
```

`DraftScreen` captures the initial HTML once. Use `key={draft.id}` on `DraftScreen` to open a different draft. For a document that must outlive a screen, move the effect to a parent that stays mounted.

### Strict Mode and cleanup

Create the handle in an effect and close over that exact handle in the cleanup. React can discard a render before committing it, which would leave a native session created in `useMemo` without a cleanup. Strict Mode can also run setup, cleanup, and setup again. Pairing creation and destruction in one effect gives each setup a live session.

Only the owner calls `destroy()`. A child that receives the handle can unmount without ending the session. If you create a handle outside React, release it after the final consumer detaches.

### Initial content and selection

| `initialization` | Purpose |
| --- | --- |
| `{ type: 'localEmpty' }` | Start with the schema's valid empty document. |
| `{ type: 'localHtml', html }` | Parse HTML with the selected schema and policy. |
| `{ type: 'localJson', json }` | Start from a schema-valid ProseMirror document. |
| `{ type: 'room', documentId, lineageId }` | Wait for a shared document or supply a compatible room snapshot. |

Both `localHtml` and `localJson` accept `selection: 'start' | 'end'`. The default is `'start'`. Initial placement creates no undo entry. See the [Document API Reference](Document-API-Reference#nativeeditorcreateconfig) for schema, fragment name, policy, limits, and snapshot options.

## Headless access

`useNativeEditorDocument({ handle })` reads and edits an existing document without a native view. In the example, `Preview` mounts only when the user taps **Preview**, so it reads the latest text. You can also call `getContent()`, `getContentJson()`, `getContentMarkdown()`, `setContent()`, `undo()`, and `redo()`.

If you mount two bindings simultaneously, they share the engine and undo history. To keep a second binding current, forward the editor's `onDocumentChange` revision to the binding's `revisionSignal` or call its `refresh()` after a change. Choose one binding to emit save callbacks to avoid duplicate saves.

## Rebind a mounted editor

Pass a different ready handle to the same `RichTextEditor` to switch documents without remounting the native view. A focused editor keeps the keyboard open and clamps the selection to the new document. Each document retains its own undo history.

A room in `AwaitRemote` displays no editor until the server document arrives. It does not inherit focus. Check `isReady` before reading a headless binding because getters return empty values while it waits.

## Observe native errors

Use `addErrorListener` for failures that occur outside your own calls. It returns an unsubscribe function that can serve as the cleanup for an effect. Inside a child that receives a live handle and a `reportError` callback, use the following pattern.

```tsx
useEffect(() => handle.addErrorListener(reportError), [handle, reportError]);
```

Handle errors thrown by direct calls at the call site. See [Production Limits and Errors](Production-Limits-and-Errors#handle-typed-document-api-errors-by-domain) for the error types and recovery options.

## Collaboration

Create a room handle and pass it to `useYjsCollaboration`. Spread `collaboration.editorBindings` onto `RichTextEditor`. The bindings already include the room handle, so omit `editor` and controlled content props. See [Collaboration](Collaboration#smallest-correct-hook-wiring) for the complete setup.
