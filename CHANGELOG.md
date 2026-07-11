# Changelog

All notable changes to `@neuralumina/lumina-ui` are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] — 2026-07-05

A stability and responsiveness release: a framework-wide bug sweep across the
core renderer and every widget family, plus adaptive styling that works from
320px phones to desktop screens with no extra CSS.

### Fixed

- Controlled inputs keep the caret position: the renderer no longer rewrites
  `input.value` when it hasn't changed, so typing mid-text in `TextField` /
  `TextArea` no longer snaps the cursor to the end.
- `Fragment` no longer crashes on `null` / `undefined` children.
- `createState` / `createStore` compare with `Object.is`, so a `NaN` value no
  longer re-notifies subscribers on every set.
- `Dismissible` tracks swipe start on the DOM element (mid-swipe re-renders
  can't corrupt it), ignores a pointer-up without a matching pointer-down, and
  `direction: "any"` now requires an actual swipe past the threshold.
- `GestureDetector` no longer fires `onPanUpdate` on hover-only mouse moves,
  and long-press tolerates small touch jitter instead of cancelling on 1px of
  movement.
- `TabBar`, `BottomNavigationBar`, `NavigationRail`, and `Menu` no longer
  render every item as selected when `value` is undefined.
- Lazy (function) children work in every widget, including those that wrap or
  extend their child list (`Badge`, `FormField`, `FittedBox`, `AbsorbPointer`,
  `SnackBar`, `AppBar`, `ListView`, `GridView`, and more).
- `Overlay` fires `onKeyDown` once instead of twice; panel-less overlays
  (`OverlayEntry`) keep their keydown handler and gain Escape-to-dismiss.
- Non-keyed lists remove stale trailing DOM nodes when they shrink, and
  unkeyed children beside keyed siblings are patched in place instead of
  recreated (preserves focus and input state).
- Router only notifies subscribers when the path actually changes.
- `Input` no longer invokes `onChange` twice per keystroke.
- DevTools overlay is reactive: the badge and panel refresh as errors arrive.

### Changed

- Responsive styling across all widget families using fluid-first inline
  values (`clamp()`, `min()`, `dvh`, safe-area insets) that user `style` props
  can still override:
  - Text fields render 16px text under 640px, preventing iOS Safari focus zoom.
  - Buttons, menu items, combo box options, and pagination grow to 44px touch
    targets on touch screens; `Switch` gains an invisible tap halo.
  - `SnackBar`, `BottomNavigationBar`, and DevTools respect safe-area insets.
  - `Heading` levels scale fluidly with the viewport; `Dialog`, `AlertDialog`,
    `Card`, and `AppBar` spacing tightens on narrow screens.
  - Dialogs, overlays, and combo box lists cap height with dynamic viewport
    units (`dvh`) so they stay visible above mobile browser chrome.
  - `TabBar` scrolls horizontally when tabs overflow; `GridView` columns
    collapse instead of overflowing; `Image` and `Button` never exceed their
    container; `Popover` clamps to the viewport.
  - The global stylesheet honors `prefers-reduced-motion` and disables mobile
    text auto-inflation.

## [0.1.4] — 2026-05-29

### Changed

- Polished default styling across all widget families for a more professional
  appearance (focus rings, hover states, shadows, spacing, typography).

### Added

- Lazy children evaluation and condition guard utilities.

## [0.1.3] — 2026-05-25

### Added

- New widget families: theme (`ThemeProvider`, `GlobalTheme`, `createTheme`),
  routing (`createRouter`, `Router`, `Link`, `NavLink`), overlays (`Overlay`,
  `Popover`, `Menu`, `PopupMenuButton`), data (`DataTable`, `Pagination`), and
  selection (`ComboBox`, `Autocomplete`).
- `DevTools` runtime error overlay and the `ErrorBus` singleton with global
  `onerror` / `unhandledrejection` capture.
- Expanded ecommerce demo with storefront and admin console.

### Changed

- Package metadata finalized under the Apache-2.0 license.

### Fixed

- `Switch` reliably toggles for both `value` and `checked` usage.
- Hardened renderer reconciliation and demo state lifecycle.

## [0.1.2] — 2026-05-25

Superseded by 0.1.3 the same day (packaging metadata correction).

## [0.1.1] — 2026-05-21

First release published under the `@neuralumina` scope.

### Added

- Core renderer (`mount`, DOM patching, keyed children) and explicit state
  primitives (`useState` / `createState`, `useEffect`, `createStore`).
- Widget families: layout, text, controls, display, scrolling, interaction,
  accessibility, feedback, forms, navigation, and animation.
- Ecommerce demo application with responsive layout.

[0.2.0]: https://github.com/NeuraLumina/LuminaUI/releases/tag/v0.2.0
[0.1.4]: https://github.com/NeuraLumina/LuminaUI/compare/b2fe3f4...bcf7408
[0.1.3]: https://github.com/NeuraLumina/LuminaUI/compare/e93acfe...b2fe3f4
[0.1.2]: https://github.com/NeuraLumina/LuminaUI/compare/e93acfe...b2fe3f4
[0.1.1]: https://github.com/NeuraLumina/LuminaUI/commits/e93acfe
