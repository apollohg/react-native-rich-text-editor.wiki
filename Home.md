`@apollohg/react-native-prose-editor` is a native rich text editor for React Native with a Rust document core, native iOS and Android rendering, configurable schemas, and a React-facing toolbar and theme API.

<p align="center">
  <img src="images/example-ios.png" alt="Example editor iOS" width="45%" align="top" />
  <img src="images/example-android.png" alt="Example editor Android" width="45%" align="top" />
</p>

Start here if you are new to the package:

1. [Installation](Installation)
2. [Getting Started](Getting-Started)
3. [Toolbar Setup](Toolbar-Setup)
4. [Styling](Styling)
5. [NativeRichTextEditor Reference](NativeRichTextEditor-Reference)

## Guides

| Page | Description |
| --- | --- |
| [Installation](Installation) | Peer dependencies, local repository setup, example app setup, and platform notes. |
| [Getting Started](Getting-Started) | First local setup, first editor, controlled vs uncontrolled mode, and common setup patterns. |
| [Toolbar Setup](Toolbar-Setup) | Built-in toolbar setup, custom toolbar configuration, standalone toolbar wiring, and action buttons. |
| [Styling](Styling) | Content theming, toolbar theming, mention theming, default toolbar fallbacks, and styling examples. |

## Modules

| Page | Description |
| --- | --- |
| [Mentions](Mentions) | @-mention addon setup, suggestion configuration, query and selection callbacks, and mention styling. |
| [Collaboration](Collaboration) | `useYjsCollaboration()` wiring, imperative controller API, encoded-state persistence, and remote awareness integration. |

## Reference

| Page | Description |
| --- | --- |
| [NativeRichTextEditor Reference](NativeRichTextEditor-Reference) | Component props, callback signatures, and ref methods. |
| [NativeProseViewer Reference](NativeProseViewer-Reference) | Read-only document renderer props, mention press events, and sizing behavior. |
| [EditorToolbar Reference](EditorToolbar-Reference) | Toolbar items, built-in defaults, icon types, and command values. |
| [EditorTheme Reference](EditorTheme-Reference) | Theme shape, token types, editor surface styling, and toolbar defaults. |
| [Editor State Reference](Editor-State-Reference) | Selection, active state, history state, editor updates, render elements, and list context. |
| [Schema Reference](Schema-Reference) | Schema definition types and built-in schema presets. |

## Explanations

| Page | Description |
| --- | --- |
| [Architecture](Architecture) | How the React Native layer, native views, render bridges, and Rust core fit together. |
| [Design Decisions](Design-Decisions) | Why the package uses typed themes, typed toolbar icons, Rust semantics, and different toolbar implementations by platform. |

## Development

| Page | Description |
| --- | --- |
| [Development Workflow](Development-Workflow) | Day-to-day commands, rebuild workflow, test entry points, and when to rebuild native artifacts. |
