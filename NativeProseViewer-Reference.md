# NativeProseViewer Reference

NativeProseViewer is the read-only Fabric renderer for one HTML or ProseMirror JSON source. It prepares native layout directly and does not create or use NativeEditorDocumentHandle.

The viewer is New Architecture-only. Give it a finite positive layout width; see [Viewer](Viewer) for list sizing and error handling.

## Source contract

NativeProseViewerProps is an exclusive union:

| Source prop | Type | Requirement |
| --- | --- | --- |
| contentJSON | DocumentJSON \| string | Supply this or contentHTML, but not both. A string must be serialized ProseMirror JSON, not HTML. |
| contentHTML | string | Supply this or contentJSON, but not both. |

NativeProseViewerBaseProps extends React Native ViewProps, so ordinary view props such as style and accessibility props apply to its outer view (an overlay container when atoms are registered). The named props below are the package-specific contract.

## Props

| Prop | Type | Status / default | Behavior |
| --- | --- | --- | --- |
| schema | SchemaDefinition | Optional; defaultSchema plus mention node | Schema used to parse and render. Give the same custom schema that produced the content. The viewer composes the standard mention node automatically. |
| atoms | readonly AtomNodeDefinition[] | Optional | Composes atom schema definitions and mounts their React components. |
| readOnly | boolean | true | Makes custom atoms inert; prose is always read-only. |
| onUpdateAtomAttrs | (event: NativeProseViewerAtomAttrsUpdateEvent) => void or Promise<void> | Optional | Handles component attribute update requests in app-owned data; supply updated content to render the result. |
| theme | EditorTheme | Optional | Native document theme. Mention styling is configured separately with addons.mentions.theme. |
| style and other ViewProps | ViewProps | Optional | Layout, background, accessibility, and other ordinary Fabric-view props forwarded through NativeProseViewerBaseProps. |
| allowBase64Images | boolean | false | Enables the viewer configuration's data-image policy for supported HTML paths. |
| imageLoadingPolicy | EditorImageLoadingPolicy | Optional | Native image fetch/decode budget. |
| resourceLimits | EditorResourceLimits | Optional | Resource budget resolved before the viewer configuration is sent to native. Invalid values throw NativeEditorBoundaryError. |
| collapseTrailingEmptyParagraphs | boolean | true | Removes every trailing empty paragraph and collapses an all-empty document to zero height. |
| enableLinkTaps | boolean | true | Permits native link interaction when onPressLink is also supplied. Without a handler, links remain static readable text. |
| renderImages | boolean | true | false preserves document layout while preventing native image resource requests. |
| fontEnvironmentRevision | number | 0 | Increase when the surrounding native font environment changes and layout should be rebuilt. |
| addons | NativeProseViewerAddons | Optional | Currently supports mentions configuration. |
| onPressLink | (event: NativeProseViewerLinkPressEvent) => void | Optional | Receives href and rendered text after a link activation. |
| onError | (event: NativeProseViewerErrorEvent) => void | Optional | Receives viewer failures; these are callback events, not typed document-handle exceptions. |

There is no contentRevision, contentJSONRevision, contentId, containerWidth, mentionPrefix, or resolveMentionTheme prop in v1.

## Events and mentions

| Export | Shape / behavior |
| --- | --- |
| NativeProseViewerLinkPressEvent | href: string; text: string. Delivered only when enableLinkTaps is true and onPressLink is supplied; only then is the link actionable to accessibility. |
| NativeProseViewerMentionPressEvent | docPos: number; label: string; attrs: Record<string, unknown>. Delivered, and exposed as actionable, only when addons.mentions.onPress is supplied. |
| NativeProseViewerAtomAttrsUpdateEvent | nodeType: string; docPos: number; attrs: Readonly<Record<string, unknown>>; partial: Readonly<Record<string, unknown>>. Emitted by component updateAttrs; requires readOnly=false and a handler. |
| NativeProseViewerErrorEvent | domain: string; code: string; message: string; fatal: boolean. Fatal means the source/configuration/layout generation cannot render; non-fatal failures may leave text usable. |
| NativeProseViewerMentionsConfig | trigger?, prefix?, theme?, onPress?. trigger participates in mention parsing; prefix changes the displayed prefix; theme merges over the base mention theme. |
| NativeProseViewerAddons | mentions?: NativeProseViewerMentionsConfig. |

If native mention attrs cannot be decoded as a JSON object, the viewer calls onError with viewer / INVALID_MENTION_ATTRIBUTES and does not call the mention onPress handler.

~~~~tsx
<NativeProseViewer
  contentJSON={article}
  addons={{
    mentions: {
      prefix: '@',
      onPress: ({ attrs }) => openProfile(String(attrs.userId)),
    },
  }}
  onPressLink={({ href }) => openExternalLink(href)}
  onError={(error) => reportViewerFailure(error)}
/>
~~~~

## Rendering notes

- Object JSON is serialized by the component; preserve a stable object identity when possible.
- HTML and JSON are parsed using the selected schema. Unknown custom content needs its custom schema on the viewer too.
- imageLoadingPolicy, renderImages, and allowBase64Images govern different parts of image work. See [Production Limits and Errors](Production-Limits-and-Errors).
- Prepared layouts are keyed by effective appearance and accessibility contrast; `fontEnvironmentRevision` covers font changes the view cannot observe itself.
- Accessibility nodes preserve document/inline order, heading traits, image alt text, and actionable link/mention geometry. Static links and mentions remain readable without handlers.
- Registered custom atom components mount at native prepared positions and report their measured heights. Unregistered nodes use native fallback rendering. Components receive `isViewer: true`, `selected: false`, and the viewer’s `readOnly` value.
- The final rendered element does not add trailing block or list spacing to the measured height.
- The viewer has no editable ref, selection callbacks, toolbar, document revision, or collaboration transport.

## Related pages

- [Viewer](Viewer)
- [Schema Customization](Schema-Customization)
- [Mentions](Mentions)
- [EditorTheme Reference](EditorTheme-Reference)
- [Types and Events Reference](Types-and-Events-Reference)
