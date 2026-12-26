# React Native Rich Text Editor

`@apollohg/react-native-rich-text-editor` is a native rich-text editor for React Native. It pairs native iOS and Android editing with a Rust document engine, HTML and ProseMirror JSON, [Markdown export](Content-and-State#markdown-export), configurable schemas, consumer-rendered custom atoms, themes, toolbars, a Fabric viewer, [tables](Tables), and Yjs collaboration.

Every editor uses a shared `NativeEditorDocumentHandle`. Create that handle once, choose its initial document and engine policy there, mount `RichTextEditor` with it, and destroy it when its owner unmounts.

## Start here

1. [Install the package](Installation) and make a development build.
2. [Mount a first editor](Getting-Started) with an HTML or JSON-initialized handle.
3. [Choose a content and state path](Content-and-State) before connecting persistence or React state.
4. [Style the editor](Styling) and [configure the toolbar](Toolbar-Setup).
5. Add [links and images](Links-and-Images) when your editor needs host-provided URL or picker UI.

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

## Project internals

- [Architecture](Architecture)
- [Design Decisions](Design-Decisions)
- [Development Workflow](Development-Workflow)
