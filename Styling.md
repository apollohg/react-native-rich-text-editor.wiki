# Styling

The editor has two styling layers. React Native styles lay out the native view and its wrapper; `theme` styles the document that native iOS and Android render. A `StyleSheet` cannot reach paragraphs, markers, link text, image blocks, or a keyboard-hosted toolbar.

The examples below assume `documentHandle` is the long-lived handle created in [Getting Started](Getting-Started).

## React Native layout versus document theme

| Need | Use |
| --- | --- |
| Set the editor view's size, margin, border, or flex behavior | `style` |
| Style the wrapper shared by the editor and an inline toolbar | `containerStyle` |
| Style text, blocks, lists, links, document background, or content insets | `theme` |
| Style toolbar chrome or buttons | `theme.toolbar` |

```tsx
import {
  NativeRichTextEditor,
  type EditorTheme,
} from '@apollohg/react-native-prose-editor';

const theme: EditorTheme = {
  backgroundColor: '#ffffff',
  borderRadius: 16,
  contentInsets: { top: 16, right: 16, bottom: 16, left: 16 },
  text: {
    fontFamily: 'Avenir Next',
    fontSize: 16,
    lineHeight: 24,
    color: '#111827',
  },
  paragraph: { spacingAfter: 12 },
  headings: {
    h1: { fontSize: 30, fontWeight: '700', spacingAfter: 14 },
  },
  list: {
    indent: 22,
    baseIndentMultiplier: 0,
    itemSpacing: 6,
    spacingAfter: 12,
    markerGap: 8,
    orderedMarker: {
      schemes: ['decimal', 'lowerAlpha', 'lowerRoman'],
      suffix: '.',
    },
  },
  links: { color: '#0369a1', underline: true },
};

<NativeRichTextEditor
  documentHandle={documentHandle}
  style={{ minHeight: 240, borderWidth: 1, borderColor: '#d1d5db' }}
  containerStyle={{ marginHorizontal: 16 }}
  theme={theme}
/>;
```

All theme fields are optional. Omitted content tokens retain native defaults. `contentInsets` defines the text edge; on iOS, setting explicit insets also removes the built-in `UITextView` horizontal gutter, so zero left/right insets are genuinely flush.

`theme.text` is the base text style. `paragraph`, `headings`, `blockquote`, `codeBlock`, `list`, `horizontalRule`, and `links` target their matching native document elements. The active schema must contain the matching node or mark for its token to have an effect. Mention styling lives on `addons.mentions.theme`, not `EditorTheme`.

## List spacing and numbering

- `itemSpacing` sets the gap between list items.
- `spacingAfter` sets the gap after any completed list, including a nested list.
- `markerGap` sets the gap between the marker and item content.
- `orderedMarker.schemes` cycles by nesting depth.
- `orderedMarker.suffix` is `.` or `)`.

The default ordered-list cycle is `decimal`, `lowerAlpha`, `lowerRoman`. Other supported schemes are `upperAlpha` and `upperRoman`.

## Toolbar appearance

Set `theme.toolbar.appearance` to choose how the keyboard-hosted toolbar is painted:

| Appearance | Use it when | Fallback behavior |
| --- | --- | --- |
| `"custom"` (default) | You need package-controlled colors, borders, radii, or active button styling | Omitted toolbar values use the package's custom/platform defaults; layout offset and horizontal inset default to `0`. |
| `"native"` | You want platform-native keyboard toolbar chrome | Platform appearance takes precedence over custom color and radius tokens. iOS defaults to a 6-point keyboard offset and 10-point horizontal inset; Android defaults to an 8-point keyboard offset and no horizontal inset. |

Use `custom` for a design system toolbar. Use `native` for system-adaptive iOS/Android chrome; do not rely on custom paint tokens to override that appearance. `keyboardOffset` and `horizontalInset` remain the portable placement controls in either mode.

```ts
const theme: EditorTheme = {
  toolbar: {
    appearance: 'custom',
    backgroundColor: '#f8fafc',
    borderColor: '#cbd5e1',
    borderWidth: 1,
    borderRadius: 14,
    keyboardOffset: 8,
    horizontalInset: 12,
    separatorColor: '#cbd5e1',
    buttonIconSize: 20,
    buttonColor: '#334155',
    buttonBackgroundColor: 'transparent',
    buttonActiveColor: '#0f172a',
    buttonDisabledColor: '#94a3b8',
    buttonActiveBackgroundColor: '#e2e8f0',
    buttonDisabledBackgroundColor: '#f1f5f9',
    buttonBorderRadius: 10,
  },
};
```

The same toolbar theme is used by the built-in toolbar and `EditorToolbar`. Toolbar `height`, `marginTop`, and `showTopBorder` are useful when the toolbar is rendered inline or standalone. Any leaf item or group can set `buttonStyle` with the same icon size, idle/active/disabled colors and backgrounds, and border radius to override the theme for that one button.

## Useful theme details

- Set `list.baseIndentMultiplier: 0` to keep top-level lists at the content edge while each nested level still adds `list.indent`.
- `placeholderColor` controls placeholder color; its typeface inherits the resolved paragraph styling.
- `allowImageResizing` is an editor prop, not a theme token. See [Links and Images](Links-and-Images).
- Mention inline chips and suggestion UI use `addons.mentions.theme`; configure them in [Mentions](Mentions).

For every available token and its type, see [EditorTheme Reference](EditorTheme-Reference). For button placement and behavior, see [Toolbar Setup](Toolbar-Setup).
