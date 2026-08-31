# React Native Prose Editor v1

> **v1 documentation**
>
> For releases before v1, see [v0.x documentation](v0.x-Home).

`@apollohg/react-native-prose-editor` is a native rich-text editor for React Native. It pairs native iOS and Android editing with a Rust document engine, HTML and ProseMirror JSON, configurable schemas, consumer-rendered custom atoms, themes, toolbars, a Fabric viewer, and Yjs collaboration.

Every editor uses a shared `NativeEditorDocumentHandle`. Create that handle once, choose its initial document and engine policy there, mount `NativeRichTextEditor` with it, and destroy it when its owner unmounts.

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
| Start from or persist HTML / ProseMirror JSON | [Content and State](Content-and-State) |
| Control the editor from buttons outside it | [Content and State](Content-and-State) and [Toolbar Setup](Toolbar-Setup) |
| Change typography, document spacing, or toolbar chrome | [Styling](Styling) |
| Add formatting controls or place a toolbar inline | [Toolbar Setup](Toolbar-Setup) |
| Prompt for a URL or pick, upload, and insert an image | [Links and Images](Links-and-Images) |
| Render an interactive application component as a document node | [Custom Atom Nodes](Custom-Atom-Nodes) |
| Display and revise provisional text inside the editor | [External Text Composition](External-Text-Composition) |

## Advanced integrations

- [Mentions](Mentions)
- [Collaboration](Collaboration)
- [External Text Composition](External-Text-Composition)
- [Custom Atom Nodes](Custom-Atom-Nodes)
- [Schema Customization](Schema-Customization)
- [Viewer](Viewer)
- [Production Limits and Errors](Production-Limits-and-Errors)

## API reference

- [NativeRichTextEditor Reference](NativeRichTextEditor-Reference)
- [NativeProseViewer Reference](NativeProseViewer-Reference)
- [EditorToolbar Reference](EditorToolbar-Reference)
- [EditorTheme Reference](EditorTheme-Reference)
- [Document API Reference](Document-API-Reference)
- [Types and Events Reference](Types-and-Events-Reference)

## Project internals

- [Architecture](Architecture)
- [Design Decisions](Design-Decisions)
- [Development Workflow](Development-Workflow)
