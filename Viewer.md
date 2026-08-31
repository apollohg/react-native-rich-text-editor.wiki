# Viewer

`NativeProseViewer` is the read-only Fabric renderer for HTML and ProseMirror JSON. It prepares and measures native layout directly; it does not create an editable document handle. The viewer is New Architecture-only and requires a host with a finite positive width.

## Render one source

Supply exactly one of `contentJSON` or `contentHTML`. JSON may be a `DocumentJSON` object or an already serialized JSON string. Use the same schema that produced custom content.

```tsx
import { NativeProseViewer, type DocumentJSON } from '@apollohg/react-native-prose-editor';

const content: DocumentJSON = {
  type: 'doc',
  content: [
    {
      type: 'paragraph',
      content: [{ type: 'text', text: 'Read-only content' }],
    },
  ],
};

export function NotePreview() {
  return (
    <NativeProseViewer
      contentJSON={content}
      style={{ width: '100%' }}
      onPressLink={({ href }) => openTrustedLink(href)}
      onError={(error) => reportViewerError(error)}
    />
  );
}
```

Use `contentHTML` for an HTML source instead:

```tsx
<NativeProseViewer contentHTML='<p>Read-only <strong>HTML</strong>.</p>' />
```

The TypeScript props deliberately make the two source choices exclusive. Keep the JSON object identity stable when its content has not changed so the wrapper can reuse its serialized representation.

## Sizing and virtualized lists

The viewer measures to its prepared native layout. Give it a finite width through its parent or normal React Native `style`; do not provide a manual height, premeasure content, maintain a height cache, or use the removed `containerWidth` and content-height callback APIs.

In a `FlatList`, render the viewer as the row's natural-size content and use stable item keys. Let the list and Fabric request the native measurement at the real row width. A viewer can be remeasured when its width, source, theme, image state, or `fontEnvironmentRevision` changes; that is the supported path for rotation and dynamic-type changes.

`collapseTrailingEmptyParagraphs` defaults to `true`. It removes every trailing empty paragraph. A document containing only empty paragraphs collapses to zero visual height. Set it to `false` only when those blocks are intentional visible spacing.

The final rendered element does not add its trailing block or list spacing to the viewer height.

## Interactions

`enableLinkTaps` defaults to `true`, but a link becomes actionable only when `onPressLink` is supplied. Without that callback, link text remains readable static text and does not expose a tappable accessibility action. Set `enableLinkTaps={false}` to suppress interaction even when a callback exists:

```tsx
<NativeProseViewer
  contentJSON={content}
  enableLinkTaps
  onPressLink={({ href, text }) => {
    auditLinkTap({ href, text });
    openTrustedLink(href);
  }}
/>
```

For mentions, the viewer adds the standard mention schema node itself. `prefix` controls a rendered prefix override, while `trigger` is available when the document's mention convention needs to be declared. A mention becomes actionable only when `addons.mentions.onPress` is supplied. The callback receives the native document position, label, and parsed node attributes.

```tsx
<NativeProseViewer
  contentJSON={content}
  addons={{
    mentions: {
      prefix: '@',
      theme: { textColor: '#124e78', backgroundColor: '#dcefff' },
      onPress: ({ docPos, label, attrs }) => {
        openMention({ docPos, label, userId: String(attrs.userId) });
      },
    },
  }}
/>
```

`addons.mentions.theme` supplies the viewer's base mention style. A `mentionTheme` attribute already stored on an individual mention overrides that base appearance for the mention. If native data sends malformed mention attributes, `onPress` is skipped and `onError` receives non-fatal `INVALID_MENTION_ATTRIBUTES`.

## Images, fonts, and errors

`renderImages` defaults to `true`. Set it to `false` for text-only or low-bandwidth views; image blocks remain part of layout but no image resources are requested. `allowBase64Images` defaults to `false` and controls whether base64 image input is permitted for this viewer. `imageLoadingPolicy` applies bounded fetch, queue, timeout, byte, decode-size, and concurrency rules; [Production Limits and Errors](Production-Limits-and-Errors) lists its defaults and hard ceilings.

```tsx
<NativeProseViewer
  contentJSON={content}
  renderImages={false}
  fontEnvironmentRevision={fontRevision}
  imageLoadingPolicy={{
    maxSourceBytes: 4 * 1024 * 1024,
    maxConcurrentRequests: 2,
    maxPendingRequests: 16,
    maxDecodedBytes: 16 * 1024 * 1024,
  }}
  onError={(error) => {
    if (error.fatal) showDocumentFallback(error.message);
    else reportViewerWarning(error.code);
  }}
/>
```

Increment `fontEnvironmentRevision` when the app changes an external font environment that the viewer cannot observe itself. A new revision invalidates prepared layout using the same content and width.

Prepared layouts are also separated by effective light/dark appearance and accessibility contrast. On iOS, remote image pixels are retained for the visible viewport and refreshed as a direct UIKit or Fabric viewer moves through an ancestor scroll view.

The native accessibility tree follows document and inline order. Headings expose heading traits, images expose their `alt` text, and actionable links and mentions use their shaped local geometry. A replacement layout cannot activate stale interaction targets.

`onError` receives `{ domain, code, message, fatal }`. Fatal errors describe a source/configuration/layout generation that cannot render; replace or correct that input. Non-fatal resource-load errors leave the textual document usable and are appropriate for logging, placeholder UI, or a later rerender. Viewer error events are not imperative v2 exceptions; handle them through this callback.

## Viewer-only configuration

| Prop | Default | Use |
| --- | --- | --- |
| `schema` | `defaultSchema`, with mention support composed | Provide the schema for custom roots, nodes, marks, and atoms. Custom atom React components are editor-only; the viewer uses its native void-node fallback. |
| `theme` | native defaults | Read-only document appearance. |
| `collapseTrailingEmptyParagraphs` | `true` | Remove trailing empty paragraphs and collapse an all-empty document. |
| `enableLinkTaps` | `true` | Permit link interaction when `onPressLink` is also supplied. |
| `renderImages` | `true` | Enable image resource loading and rendering. |
| `fontEnvironmentRevision` | `0` | Bump to invalidate layout after an external font-environment change. |
| `addons.mentions` | none | Viewer mention prefix, theme, and press handling. |

For the full prop and event type signatures, see [NativeProseViewer Reference](NativeProseViewer-Reference).
