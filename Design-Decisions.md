# Design Decisions

## One handle owns one document session

v1 makes NativeEditorDocumentHandle the source of document identity, initial state, schema, policy, limits, collaboration attachment, and lifecycle. This prevents an editor view, a headless hook, and a collaboration controller from creating divergent native sessions for the same document.

The consequence is intentional: initial content and schema are creation config, not component props. An app keeps the handle stable and destroys it with its document owner. See [Content and State](Content-and-State).

## Rust owns semantic truth

Schema validity, JSON/HTML conversion, command application, selection normalization, history, render preparation, snapshots, and Yjs state have one implementation in Rust. Android and iOS own platform interaction and presentation, but they apply Rust-authorized state rather than maintaining independent document models.

This keeps persistence and collaboration behavior aligned across platforms and gives boundary failures one typed vocabulary.

## Native editing, not a WebView

The editing surface uses platform text input, keyboard behavior, selection/caret handling, accessibility, and native image/layout facilities. That avoids a DOM/WebView dependency while preserving the interaction conventions users expect on iOS and Android.

It also means internal rich text is not a React Native view tree. React styles outer layout; EditorTheme styles native document content and toolbar chrome.

## Explicit controlled-content semantics

HTML and JSON are supported as controlled inputs, but value wins over valueJSON. JSON applies have a deliberate history choice: replace creates one undoable boundary and reset clears history. A revision mismatch refreshes the real engine state before a controlled effect can reapply; no operation is replayed against guessed document positions.

Room collaboration deliberately omits controlled document bindings. The native/Rust room session owns document updates, while React observes state and renders native-derived remote selections.

## Typed, serializable toolbar configuration

Toolbar items and icon descriptors must travel to native keyboard toolbars as well as the React inline toolbar. The union therefore uses explicit mark/node/command/action items and default, glyph, or platform icon descriptors instead of arbitrary React elements.

String schema names are a deliberate extension point: custom schemas can add marks/nodes without a package enum release. Runtime capability from ActiveState decides whether a configured control is actionable.

## Native and custom toolbar appearance are separate axes

toolbarPlacement decides where an editor toolbar is rendered: keyboard means a native platform toolbar; inline means React EditorToolbar. EditorToolbarAppearance decides chrome defaults: custom or native. Separating placement from appearance lets an app keep behavior portable while choosing a platform-oriented visual treatment.

Native appearance is not a portable caller-controlled geometry mode. On iOS it normally forces the bar border width to one physical pixel (1 / UIScreen.main.scale), ignoring borderWidth; with a Swift 6.2+ build on iOS 26+, non-empty mention buttons activate transparent mention chrome, which forces that width to 0. Earlier supported iOS uses a supplied bar borderRadius or a 20 fallback, while buttonBorderRadius remains caller-controlled with a 10 fallback; with a Swift 6.2+ build on iOS 26+, native capsule corner configuration with maximum radius 24 replaces the bar borderRadius. Android native appearance forces a zero stroke/border width, bar borderRadius 32, and buttonBorderRadius 20, ignoring those supplied geometry fields. Use custom appearance with explicit tokens when the app needs app-defined radius values across platforms.

## The viewer is a dedicated Fabric renderer

Read-only rendering does not reuse an editable document handle. NativeProseViewer compiles/prepares native layout from an HTML/JSON source and integrates with Fabric measurement, prepared-layout caching, drawing, and native accessibility/interaction.

This keeps list measurement and rendering independent of an editor session, but requires New Architecture and a finite width.

## Collaboration ownership is deliberately narrow

The package owns its native WebSocket/Yjs client transport and exposes status, peers, snapshots, awareness, and an optional authentication prelude. The application owns server implementation, credentials, authorization, persistence, screen state, and recovery UX.

The optional protocol adapter is attempt-scoped so it can read current credentials for a reconnect without persisting sensitive values in native code. The adapter gates Yjs traffic until it returns ready; it does not take ownership of reconnect policy.

## Limits are budgets, not sanitizers

Resource, editing, collaboration, and image-loading limits bound work at the JavaScript/native/Rust boundary. They do not make untrusted input safe by themselves and do not replace URL allowlists, server-side validation, compatible schema migrations, or a product recovery policy.

The package distinguishes legacy prop-resolution errors, typed v2 imperative errors, and viewer callback errors so callers can respond at the correct boundary. See [Production Limits and Errors](Production-Limits-and-Errors).

## Related pages

- [Architecture](Architecture)
- [Collaboration](Collaboration)
- [EditorTheme Reference](EditorTheme-Reference)
- [Production Limits and Errors](Production-Limits-and-Errors)
