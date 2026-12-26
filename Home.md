# React Native Rich Text Editor

`@apollohg/react-native-rich-text-editor` is a native rich-text editor for React Native. It pairs native iOS and Android editing with a Rust document engine, HTML and ProseMirror JSON, [Markdown export](Content-and-State#markdown-export), configurable schemas, consumer-rendered custom atoms, themes, toolbars, a Fabric viewer, [tables](Tables), and Yjs collaboration.

## Start here

[Install the package](Installation) and build your app, then use the hook to create a local editor. It manages the document and cleans up when the screen unmounts.

```tsx
import { RichTextEditor, useRichTextEditor } from '@apollohg/react-native-rich-text-editor';

export function NoteEditor() {
    const editor = useRichTextEditor();
    return <RichTextEditor editor={editor} placeholder="Start typing..." />;
}
```

[Getting Started](Getting-Started) shows how to load a draft, read edits, and size the editor. See [Advanced Usage](Advanced-Usage) if you need to share a document, work without a view, or connect a collaboration room.

## Core tasks

| I want to… | Read |
| --- | --- |
| Create an editor in an Expo or bare React Native app | [Installation](Installation) and [Getting Started](Getting-Started) |
| Start from or persist HTML / ProseMirror JSON, or export Markdown | [Content and State](Content-and-State) |
| Format text as I type or define custom typing shortcuts | [Markdown Shortcuts](Markdown-Shortcuts) |
| Control the editor from buttons outside it | [Content and State](Content-and-State) and [Toolbar Setup](Toolbar-Setup) |
| Apply text colour or paragraph/heading alignment | [Text Colour and Alignment](Styling#text-colour) |
| Change typography, document spacing, or toolbar chrome | [Styling](Styling) |
| Add formatting controls or place a toolbar inline | [Toolbar Setup](Toolbar-Setup) |
| Prompt for a URL or pick, upload, and insert an image | [Links and Images](Links-and-Images) |
| Add tables, edit rows/columns, or set spacing after a table | [Tables](Tables) |
| Render an interactive application component as a document node | [Custom Atom Nodes](Custom-Atom-Nodes) |
| Show styled, pressable text chips that live in the document | [Inline Content Nodes](Inline-Content-Nodes) |
| Display and revise provisional text inside the editor | [External Text Composition](External-Text-Composition) |

## Advanced integrations

- [Advanced Usage](Advanced-Usage) covers document ownership, headless access, and switching documents.
- [Addons](Addons)
- [Code Syntax Highlighting](Code-Syntax-Highlighting)
- [Mentions](Mentions)
- [Collaboration](Collaboration)
- [External Text Composition](External-Text-Composition)
- [Custom Atom Nodes](Custom-Atom-Nodes)
- [Inline Content Nodes](Inline-Content-Nodes)
- [Schema Customization](Schema-Customization)
- [Viewer](Viewer)
- [Production Limits and Errors](Production-Limits-and-Errors)

## API reference

- [RichTextEditor Reference](RichTextEditor-Reference)
- [RichTextViewer Reference](RichTextViewer-Reference)
- [EditorToolbar Reference](EditorToolbar-Reference)
- [EditorTheme Reference](EditorTheme-Reference)
- [Tables Reference](Tables-Reference)
- [Document API Reference](Document-API-Reference)
- [Types and Events Reference](Types-and-Events-Reference)

## Project

- [Comparison with other React Native editors](Editor-Comparison)
- [Feature requests and roadmap](https://github.com/apollohg/react-native-rich-text-editor/discussions/4)
- [Architecture](Architecture)
- [Design Decisions](Design-Decisions)
- [Development Workflow](Development-Workflow)
