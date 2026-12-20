# Toolbar Setup

From 2.1.0, table actions use native long-press menus on iOS and Android by default. They are separate from the formatting toolbar configured here: `RichTextEditor.tableToolbar={false}` disables table-action UI, while a render function supplies a custom React overlay. Programmatic insertion uses `runTableCommand({ type: 'insertTable' })`. See [Tables](Tables#native-menus-and-custom-toolbars) and [Tables Reference](Tables-Reference#table-toolbar).

Start with the editor's built-in toolbar. Use `EditorToolbar` directly only when its layout must live outside the editor wrapper.

Except for the standalone component below, snippets assume `documentHandle` is the long-lived handle created in [Getting Started](Getting-Started).

## Built-in toolbar

`showToolbar` defaults to `true`; `toolbarItems` defaults to `DEFAULT_EDITOR_TOOLBAR_ITEMS`.

```tsx
import {
  DEFAULT_EDITOR_TOOLBAR_ITEMS,
  RichTextEditor,
} from '@apollohg/react-native-rich-text-editor';

<RichTextEditor
  documentHandle={documentHandle}
  showToolbar
  toolbarItems={DEFAULT_EDITOR_TOOLBAR_ITEMS}
/>;
```

The default list supplies bold, italic, underline, strike, paragraph alignment, blockquote, bullet and ordered lists, list indent/outdent, line break, horizontal rule, undo, and redo. A button only enables when the active schema and selection allow its operation.

`toolbarPlacement="keyboard"` is the default: it is a native iOS keyboard accessory or Android above-keyboard toolbar. `toolbarPlacement="inline"` renders a React toolbar below the editor and remains visible with the keyboard closed.

```tsx
<RichTextEditor
  documentHandle={documentHandle}
  toolbarPlacement="inline"
  containerStyle={{ gap: 8 }}
/>
```

On Android the editor reserves the space covered by the keyboard toolbar. A fixed editor scrolls internally. An auto-growing editor includes the clearance in its measured height so its parent can scroll the last line above the toolbar. Remove any fixed spacer you added for that overlap. The app still positions independent floating controls outside the editor.

For a toolbar within a `ScrollView`, `FlatList`, or other keyboard-aware parent, preserve toolbar taps while the keyboard is open. Composer-style screens normally use `keyboardShouldPersistTaps="always"` on that parent.

## External focus-preserving controls

Use `focusPreservingRefs` for controls outside the editor that should not dismiss its keyboard or selection, such as send and attachment buttons.

```tsx
import { useRef } from 'react';
import { Pressable, Text, View } from 'react-native';

const sendButtonRef = useRef<View>(null);

<>
  <RichTextEditor
    documentHandle={documentHandle}
    focusPreservingRefs={sendButtonRef}
  />
  <Pressable ref={sendButtonRef} onPress={sendMessage}>
    <Text>Send</Text>
  </Pressable>
</>;
```

Pass a readonly array of refs when several controls should preserve focus. Explicit calls to `blur()` and `Keyboard.dismiss()` still dismiss the editor.

## Custom item list

Items use schema names. A custom mark button requires that mark in the handle's schema; node buttons require the matching node. The link and image items also require host callbacks, described in [Links and Images](Links-and-Images).

```tsx
import {
  RichTextEditor,
  type EditorToolbarItem,
} from '@apollohg/react-native-rich-text-editor';

const toolbarItems: readonly EditorToolbarItem[] = [
  { type: 'mark', mark: 'bold', label: 'Bold', icon: { type: 'default', id: 'bold' } },
  { type: 'heading', level: 2, label: 'Heading 2', icon: { type: 'default', id: 'h2' } },
  { type: 'list', listType: 'bullet_list', label: 'Bullets', icon: { type: 'default', id: 'bulletList' } },
  { type: 'separator' },
  { type: 'node', nodeType: 'horizontal_rule', label: 'Rule', icon: { type: 'default', id: 'horizontalRule' } },
];

<RichTextEditor documentHandle={documentHandle} toolbarItems={toolbarItems} />;
```

Use `placement: "start" | "scroll" | "end"` on an actionable item, group, or separator to control where it sits in the toolbar. An `action` item routes to `onToolbarAction(key)` and is for application behavior rather than a document command.

Every leaf item and group can set `buttonStyle` to override its icon size, colors, state backgrounds, or corner radius. Per-item fields override `theme.toolbar` for that button on the React, Android, and iOS toolbars:

```ts
const toolbarItems: readonly EditorToolbarItem[] = [
  {
    type: 'action',
    key: 'publish',
    label: 'Publish',
    icon: { type: 'glyph', text: '✓' },
    buttonStyle: {
      iconSize: 22,
      color: '#ffffff',
      backgroundColor: '#2563eb',
      disabledBackgroundColor: '#94a3b8',
      borderRadius: 10,
    },
  },
];
```

## Grouped controls

Groups reduce a long toolbar to one slot. Their children must be actionable items: groups cannot contain another group or a separator. `presentation` defaults to `"expand"`; `"menu"` opens the children in a menu instead. From 2.2.1, `disclosure` controls the group button's chevron (`"down"` by default, `"up"`, or `"none"`), and `iconSource: "activeChild"` uses the active child's icon when exactly one child is active. With zero or multiple active children, the group keeps its own icon.

On iOS, menu groups open as a vertical menu anchored to the group button. Tapping the same button closes it; tapping another menu group switches directly to that menu.

```tsx
const toolbarItems: readonly EditorToolbarItem[] = [
  {
    type: 'group',
    key: 'headings',
    label: 'Headings',
    icon: { type: 'glyph', text: 'H' },
    presentation: 'menu',
    disclosure: 'down',
    iconSource: 'activeChild',
    items: [
      {
        type: 'paragraph',
        label: 'Normal text',
        icon: { type: 'default', id: 'paragraph' },
      },
      {
        type: 'heading',
        level: 1,
        label: 'Heading 1',
        icon: { type: 'default', id: 'h1' },
      },
      {
        type: 'heading',
        level: 2,
        label: 'Heading 2',
        icon: { type: 'default', id: 'h2' },
      },
    ],
  },
];
```

The `paragraph` item turns every selected heading or code block back into a paragraph, so a text-style menu does not need to track the active heading level. It shows as active while the selection starts in a paragraph. The same command is available as `setParagraph()` on the editor ref.

### Follow the selection in a custom action

From 2.5.0, an action can use `activeWhen` to match an attribute in `activeState.markAttrs`. For example, this menu entry is selected when the caret is in red text. Use the canonical colour from the editor, including the alpha channel.

```tsx
const redAction: EditorToolbarGroupChildItem = {
  type: 'action',
  key: 'red',
  label: 'Red',
  icon: { type: 'glyph', text: 'R' },
  activeWhen: { mark: 'textStyle', attribute: 'color', value: '#ff0000ff' },
};
```

Handle the `red` key in `onToolbarAction` with `editorRef.current?.setTextColor('red')`. The toolbar updates the selection indicator automatically. The binding takes precedence over `isActive`. Values must match exactly, and `null` matches only an explicitly present null attribute.

## Link and image items

The package deliberately does not provide a URL modal, media-library permission flow, upload client, or image picker. Add the item, render your own UI in the request callback, then call the supplied context method.

```tsx
const toolbarItems: readonly EditorToolbarItem[] = [
  { type: 'link', label: 'Link', icon: { type: 'default', id: 'link' } },
  { type: 'image', label: 'Image', icon: { type: 'default', id: 'image' } },
];

<RichTextEditor
  documentHandle={documentHandle}
  toolbarItems={toolbarItems}
  onRequestLink={(context) => context.setLink('https://example.com')}
  onRequestImage={(context) =>
    context.insertImage('https://cdn.example.com/photo.jpg', { alt: 'Example photo' })
  }
/>;
```

See [Links and Images](Links-and-Images) for a request-context walkthrough, schema requirements, image policy, and a real host-flow pattern.

## Text colour item

From 2.5.0, a `textColor` item opens a palette of swatches and applies the `textStyle` colour to the selection. It works on the React toolbar and on both native keyboard toolbars, and the keyboard stays open while the palette is showing.

```tsx
const toolbarItems: readonly EditorToolbarItem[] = [
  {
    type: 'textColor',
    label: 'Text colour',
    icon: {
      type: 'default',
      id: 'textColor',
    },
    colors: [
      {
        color: '#e53935',
        label: 'Red',
      },
      {
        color: '#1e88e5',
        label: 'Blue',
      },
    ],
    defaultLabel: 'Default',
  },
];
```

Each entry in `colors` needs a `label`: it is the swatch's accessibility name. `color` accepts any colour string React Native accepts, such as `'#e53935'`, `'rgb(229, 57, 53)'` or `'red'`, and an entry whose colour cannot be parsed is left out. `defaultLabel` adds a final swatch that removes the colour, so the text follows the theme again.

The button is active while the selection has a colour, and the swatch with that colour is shown as selected. A colour that is not in `colors` keeps the button active with no swatch selected. A selection that mixes colours reports no colour, so the button is not active and no swatch is selected. Choosing a swatch applies it and closes the palette.

A `textColor` item is a top-level item: it cannot be placed inside a group. The editor enables it when `activeState.commands.setTextColor` is true and the item has a valid swatch, a `defaultLabel`, or an `onRequestTextColor` handler. The schema must declare `textStyle.color`. Setting or clearing the colour preserves other attributes on each selected run.

On iOS 17 and later the keyboard toolbar shows the swatches as a palette row. iOS 16 lists them as menu rows, each with its colour and label.

### Presenting your own colour picker

Pass `onRequestTextColor` to replace the palette with your own UI. The button then calls the handler, and `colors` and `defaultLabel` are not used.

```tsx
<RichTextEditor
  documentHandle={documentHandle}
  toolbarItems={toolbarItems}
  onRequestTextColor={(context) => {
    openColourSheet({
      current: context.color,
      onPick: context.setColor,
      onClear: context.unsetColor,
    });
  }}
/>;
```

`context.color` is the selection's colour in `#rrggbbaa` form, or `undefined` when it has none. See [RichTextEditor Reference](RichTextEditor-Reference#textcolorrequestcontext) for the full context.

With a standalone `EditorToolbar`, supply `onSetTextColor` so the palette can apply its choice. It receives the colour in `#rrggbbaa` form, or `null` from the default swatch:

```tsx
<EditorToolbar
  activeState={activeState}
  historyState={historyState}
  toolbarItems={toolbarItems}
  onToggleBold={() => editorRef.current?.toggleMark('bold')}
  onToggleItalic={() => editorRef.current?.toggleMark('italic')}
  onToggleUnderline={() => editorRef.current?.toggleMark('underline')}
  onToggleStrike={() => editorRef.current?.toggleMark('strike')}
  onUndo={() => editorRef.current?.undo()}
  onRedo={() => editorRef.current?.redo()}
  onSetTextColor={(color) => editorRef.current?.setTextColor(color)}
/>;
```

## Standalone toolbar

Use `EditorToolbar` when you own the layout. It receives editor state through callbacks and sends commands to the mounted editor ref.

```tsx
import { useRef, useState } from 'react';
import {
  EditorToolbar,
  RichTextEditor,
  type HistoryState,
  type NativeEditorDocumentHandle,
  type RichTextEditorRef,
  type ReadonlyActiveState,
} from '@apollohg/react-native-rich-text-editor';

const emptyActiveState: ReadonlyActiveState = {
  textAlign: null,
  marks: {}, markAttrs: {}, nodes: {}, commands: {}, allowedMarks: [], insertableNodes: [],
};

export function StandaloneToolbarEditor({
  documentHandle,
}: {
  documentHandle: NativeEditorDocumentHandle;
}) {
  const editorRef = useRef<RichTextEditorRef>(null);
  const [activeState, setActiveState] = useState<ReadonlyActiveState>(emptyActiveState);
  const [historyState, setHistoryState] = useState<HistoryState>({ canUndo: false, canRedo: false });

  return (
    <>
      <RichTextEditor
        ref={editorRef}
        documentHandle={documentHandle}
        showToolbar={false}
        onActiveStateChange={setActiveState}
        onHistoryStateChange={setHistoryState}
      />
      <EditorToolbar
        activeState={activeState}
        historyState={historyState}
        onToggleBold={() => editorRef.current?.toggleMark('bold')}
        onToggleItalic={() => editorRef.current?.toggleMark('italic')}
        onToggleUnderline={() => editorRef.current?.toggleMark('underline')}
        onToggleStrike={() => editorRef.current?.toggleMark('strike')}
        onToggleBlockquote={() => editorRef.current?.toggleBlockquote()}
        onUndo={() => editorRef.current?.undo()}
        onRedo={() => editorRef.current?.redo()}
        onToggleMark={(mark) => editorRef.current?.toggleMark(mark)}
        onToggleHeading={(level) => editorRef.current?.toggleHeading(level)}
        onSetParagraph={() => editorRef.current?.setParagraph()}
        onToggleListType={(listType) => editorRef.current?.toggleList(listType)}
        onInsertNodeType={(nodeType) => editorRef.current?.insertNode(nodeType)}
        onRunCommand={(command) => {
          if (command === 'indentList') editorRef.current?.indentListItem();
          if (command === 'outdentList') editorRef.current?.outdentListItem();
          if (command === 'undo') editorRef.current?.undo();
          if (command === 'redo') editorRef.current?.redo();
        }}
      />
    </>
  );
}
```

Standalone `EditorToolbar` preserves the associated editor's focus by default. Set `preserveEditorFocus={false}` only when it is not associated with an editor or you intentionally manage focus yourself. The generic handlers above take precedence over the specific built-in handlers for matching items.

For the complete item union, icon descriptors, and handler precedence, see [EditorToolbar Reference](EditorToolbar-Reference).

## Custom icons

From 2.2.0, use `renderToolbarIcon` on `RichTextEditor` with `toolbarPlacement="inline"`, or on standalone `EditorToolbar`, to render icons from your application's chosen React icon library. The callback receives the resolved button state and presentation:

```tsx
renderToolbarIcon={({ icon, size, color }) => {
    if (icon.type === 'default' && icon.id === 'bold') {
        return <YourBoldIcon size={size} color={color} />;
    }
    return undefined;
}}
```

`YourBoldIcon` represents a component supplied by your app. Return `undefined` to retain built-in rendering or `null` to hide an icon. The package no longer relies on `@expo/vector-icons` for its React toolbar; install and import your preferred library in your application if needed.

Native keyboard toolbars cannot render React components. Use an image descriptor for either placement:

```ts
const boldItem = {
    type: 'mark',
    mark: 'bold',
    label: 'Bold',
    icon: {
        type: 'image',
        source: require('./assets/bold.png'),
        tintable: true,
        fallbackText: 'B',
    },
    buttonStyle: { width: 48, minWidth: 44 },
} satisfies EditorToolbarItem;
```

Import `EditorToolbarItem` from the package. `source` also accepts `{ uri, width?, height?, scale? }`. The default `tintable: true` applies the resolved idle/active/disabled icon colour; set it to false for original artwork colours. `fallbackText` supplies a glyph if loading fails; its default is `?`. Bundled bitmap assets are a portable choice for native toolbars. An icon library that only returns React/SVG components needs an image asset for keyboard placement.

`width` and `minWidth` are per-button overrides on leaves and group buttons. `minWidth` is a floor on the requested width; omitted values preserve existing sizing. These options apply to React and native toolbars. Alignment item examples are in [Text Colour and Alignment](Styling#text-colour).
