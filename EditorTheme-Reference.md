# EditorTheme Reference

EditorTheme is a native-rendering token object. It styles document content, the native keyboard toolbar, the inline toolbar, and the viewer; React Native style and containerStyle still control only outer layout. See [Styling](Styling) for an application example.

All theme fields are optional. Undefined fields are omitted before native serialization, and non-finite numeric values are omitted. Platform defaults apply for omitted values.

## EditorTheme

| Field | Type | Scope |
| --- | --- | --- |
| text | EditorTextStyle | Base text fallback. |
| paragraph | EditorTextStyle | Paragraph text; also supplies the empty-editor placeholder font. |
| blockquote | object | text?: EditorTextStyle; indent?, borderColor?, borderWidth?, markerGap?. |
| codeBlock | object | text?: EditorTextStyle; backgroundColor?, borderRadius?, paddingHorizontal?, paddingVertical?. |
| headings | EditorHeadingTheme | Per-level h1 through h6 styles. |
| list | EditorListTheme | List indentation, spacing, and marker treatment. |
| horizontalRule | EditorHorizontalRuleTheme | Rule color, thickness, and vertical margin. |
| links | EditorLinkTheme | Link typography, color, background, and underline. |
| toolbar | EditorToolbarTheme | Toolbar appearance and chrome. |
| placeholderColor | string | Native placeholder color; platform default is used when absent. |
| backgroundColor | string | Native editor/viewer background. |
| borderRadius | number | Native editor surface corner radius. |
| contentInsets | EditorContentInsets | Native content insets. |

## Text, headings, links, lists, and rules

| Export | Optional fields |
| --- | --- |
| EditorTextStyle | fontFamily, fontSize, fontWeight, fontStyle, color, lineHeight, spacingAfter |
| EditorLinkTheme | fontFamily, fontSize, fontWeight, fontStyle, color, backgroundColor, underline |
| EditorHeadingTheme | h1, h2, h3, h4, h5, h6; each is EditorTextStyle |
| EditorListTheme | indent, baseIndentMultiplier, itemSpacing, spacingAfter, markerColor, markerScale, markerGap, orderedMarker |
| EditorHorizontalRuleTheme | color, thickness, verticalMargin |
| EditorContentInsets | top, right, bottom, left |

EditorFontStyle is normal or italic. EditorFontWeight is normal, bold, or 100 through 900. These are string tokens, not numeric font-weight values. A font family must be available to the target native runtime; an unavailable family falls back to the platform font.

### List spacing and ordered markers

`itemSpacing` controls space between list items. `spacingAfter` controls space after each completed list, including nested lists. `markerGap` controls the distance between a bullet, checkbox, or number and its item content.

`orderedMarker` has two optional fields:

| Field | Type | Default |
| --- | --- | --- |
| schemes | readonly EditorOrderedListNumberingScheme[] | decimal, lowerAlpha, lowerRoman |
| suffix | `.` or `)` | `.` |

Supported numbering schemes are `decimal`, `lowerAlpha`, `upperAlpha`, `lowerRoman`, and `upperRoman`. Schemes cycle by visual nesting depth. Unordered and task-list ancestors also advance that depth. The same settings apply to the editor and viewer on iOS and Android.

## Mentions

Mention styling is not an `EditorTheme` field. Configure `EditorMentionTheme` through `addons.mentions.theme` on the editor or viewer.

| Export | Optional fields |
| --- | --- |
| EditorMentionTheme | node, suggestions |
| EditorMentionNodeTheme | textColor, backgroundColor, fontWeight, borderColor, borderWidth, borderRadius |
| EditorMentionSuggestionsTheme | backgroundColor, borderColor, borderWidth, borderRadius, shadowColor, option |
| EditorMentionSuggestionOptionTheme | textColor, secondaryTextColor, backgroundColor, borderColor, borderWidth, borderRadius, fontWeight, highlightedBackgroundColor, highlightedTextColor |

The editor renders mention nodes with text spans, so node border fields apply to `NativeProseViewer` but not the editor. `resolveTheme` can persist an individual `mentionTheme` attribute that overrides the addon base style for that mention. See [Mentions](Mentions).

## Toolbar

EditorToolbarTheme fields are:

- appearance: EditorToolbarAppearance, custom or native
- height, backgroundColor, borderColor, borderWidth, borderRadius, marginTop
- showTopBorder, keyboardOffset, horizontalInset, separatorColor
- buttonIconSize, buttonColor, buttonBackgroundColor, buttonActiveColor, buttonDisabledColor, buttonActiveBackgroundColor, buttonDisabledBackgroundColor, buttonBorderRadius

EditorToolbarAppearance chooses chrome treatment, not which toolbar API is used. custom is the default. native applies platform-native visual defaults to the native keyboard toolbar:

| Platform | Native toolbar geometry |
| --- | --- |
| iOS | Native appearance normally forces the bar border width to one physical pixel (1 / UIScreen.main.scale), ignoring borderWidth. With a Swift 6.2+ build on iOS 26+, non-empty mention buttons activate transparent mention chrome, which instead forces border width to 0. On earlier supported iOS, the bar uses a supplied borderRadius or 20 by default; buttonBorderRadius remains caller-controlled, with a fallback of 10. With a Swift 6.2+ build on iOS 26+, native appearance instead uses capsule corner configuration with maximum radius 24 for the bar, not caller borderRadius. |
| Android | Native appearance forces the bar stroke/border width to 0, borderRadius to 32, and buttonBorderRadius to 20. Those supplied geometry fields are ignored; keyboardOffset and horizontalInset remain theme-controlled. |

For custom appearance, iOS fallbacks are keyboardOffset 0, horizontalInset 0, borderRadius 0, borderWidth 0.5, and buttonBorderRadius 8. Android custom fallbacks are keyboardOffset 0, horizontalInset 0, borderRadius 0, borderWidth 1, and buttonBorderRadius 6. Use custom appearance and explicit tokens when both radius values must remain caller-controlled across platforms.

The standalone React EditorToolbar has its own presentation fallbacks: height 40, white background, separator/border #E5E5EA, normal button #666666, active #007AFF, disabled #C7C7CC, transparent idle background, active background rgba(0, 122, 255, 0.12), and button radius 6. Without an explicit disabled background, a disabled button retains the fill for its active or idle state. Its showTopBorder resolves from the prop, then theme.showTopBorder, then true. NativeRichTextEditor inline placement explicitly defaults that top border to false unless theme.toolbar.showTopBorder is set.

Every toolbar leaf or group may set `buttonStyle: EditorToolbarButtonStyle`. Its `iconSize`, idle/active/disabled colors and backgrounds, and `borderRadius` override the matching theme fields for that one button across React, iOS, and Android. See [EditorToolbar Reference](EditorToolbar-Reference#per-button-style).

## Related pages

- [Styling](Styling)
- [EditorToolbar Reference](EditorToolbar-Reference)
- [NativeProseViewer Reference](NativeProseViewer-Reference)
- [Mentions](Mentions)
