<div align="center">

# LuminaUI

**Flutter's widget model for the plain-JavaScript web.**
No JSX. No build step. Zero dependencies.

[![CI](https://github.com/NeuraLumina/LuminaUI/actions/workflows/ci.yml/badge.svg)](https://github.com/NeuraLumina/LuminaUI/actions/workflows/ci.yml)
[![npm version](https://img.shields.io/npm/v/%40neuralumina%2Flumina-ui)](https://www.npmjs.com/package/@neuralumina/lumina-ui)
[![license](https://img.shields.io/npm/l/%40neuralumina%2Flumina-ui)](LICENSE)
![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)

[**Documentation**](https://luminaui.neuralumina.com) · [Tutorial](https://luminaui.neuralumina.com) · [Widget reference](https://luminaui.neuralumina.com) · [Changelog](CHANGELOG.md) · [Releases](https://github.com/NeuraLumina/LuminaUI/releases)

</div>

---

This is a complete, reactive LuminaUI app:

```js
import { mount, useState, Column, Text, Button } from "@neuralumina/lumina-ui";

const [count, setCount, subscribe] = useState(0);

function App(forceUpdate) {
  subscribe(forceUpdate);

  return Column({ gap: 12, padding: 24 }, [
    Text(`Clicked ${count()} times`, { size: 20, weight: 800 }),
    Button({ text: "Click me", onClick: () => setCount((n) => n + 1) }),
  ]);
}

mount(App, document.getElementById("root"));
```

No compiler ran. No virtual framework runtime loaded. Every widget is a plain
function that returns a small node object, and `mount()` turns the tree into
real DOM and patches it on state changes.

## Why LuminaUI

- **Zero dependencies, zero tooling.** One ESM package. Use a bundler if you
  want one — or an import map and a static file server if you don't.
- **The Flutter mental model, in JavaScript.** `Column`, `Row`, `Container`,
  `Scaffold`, `Stack`, `Expanded`, `GestureDetector` — if you know Flutter,
  you already know the API. If you don't, it reads like a UI outline.
- **120 documented exports across 16 widget families** — layout, text,
  controls, forms, navigation, scrolling, overlays, data tables, routing,
  theming, animation, accessibility, and more.
- **Batteries included.** A router, reactive state, a reducer store, design
  tokens with theming, a sortable `DataTable`, and a built-in DevTools error
  overlay — without installing anything else.
- **Responsive by default** (since v0.2.0). Fluid type and spacing, dynamic
  viewport sizing, safe-area awareness, 44px touch targets, and
  `prefers-reduced-motion` support ship inside the widgets.
- **Readable source.** The entire framework is ~7,000 lines of modern
  JavaScript you can read in an afternoon and debug with browser devtools.

## Install

```bash
npm install @neuralumina/lumina-ui
```

Works out of the box with Vite, Parcel, Webpack, or any ESM dev server.
Without a bundler, add an import map and serve static files:

```html
<script type="importmap">
  { "imports": { "@neuralumina/lumina-ui": "./node_modules/@neuralumina/lumina-ui/lumina-ui.js" } }
</script>
<div id="root"></div>
<script type="module" src="./app.js"></script>
```

## The mental model in 30 seconds

Widgets are functions that return renderable values — vnode objects, strings,
numbers, arrays, `null` for nothing, or real DOM nodes. Most accept two
calling styles, plus a single-child prop:

```js
Column([Text("Compact")]);                     // children first
Column({ gap: 12 }, [Text("Configured")]);     // props, then children
Padding({ padding: 16, child: Text("One") });  // single-child prop
```

State is explicit — a getter, a setter, and a subscriber, with no hidden
scheduler:

```js
const [value, setValue, subscribe] = useState(initial);
```

Numbers become pixels, strings pass through as CSS, and styles are plain
objects. That's the whole model. The
[tutorial](https://luminaui.neuralumina.com) takes you from hello-world to a
todo app in four short steps.

## What's in the box

| Family | Highlights |
| --- | --- |
| Layout | `Column`, `Row`, `Container`, `Stack`, `Expanded`, `Wrap`, `Card` + 20 more |
| Controls & Forms | `Button`, `TextField`, `Switch`, `Form`, `Dropdown`, `RadioGroup`, `Slider` |
| Navigation | `Scaffold`, `AppBar`, `TabBar`, `Drawer`, `BottomNavigationBar`, `NavigationRail` |
| Scrolling | `ListView`, `GridView`, `PageView`, sliver-style composition |
| Feedback & Overlays | `Dialog`, `SnackBar`, `Popover`, `Menu`, progress indicators |
| Data & Selection | Sortable `DataTable`, `Pagination`, `ComboBox`, `Autocomplete` |
| Routing | `createRouter`, `Router`, `Link`, `NavLink`, path params |
| Theming | `ThemeProvider`, `GlobalTheme`, CSS-variable design tokens |
| Interaction | `GestureDetector`, `Dismissible`, `Draggable`, `DragTarget` |
| DevTools | Floating error overlay backed by the `ErrorBus` singleton |

Every export is documented with props and copyable examples at
[luminaui.neuralumina.com](https://luminaui.neuralumina.com).

## Try the demo

The repository ships a full ecommerce storefront with an admin console —
product grid, cart drawer, checkout, inventory management — built entirely
from LuminaUI widgets:

```bash
git clone https://github.com/NeuraLumina/LuminaUI.git
cd LuminaUI
python3 -m http.server 4173   # then open http://127.0.0.1:4173/
```

## Development

```bash
npm test          # syntax check + DOM smoke test (no dependencies needed)
npm run pack:dry  # preview the publishable package contents
```

The published package is framework-only (`lumina-ui.js`, `core/`, `widgets/`);
the demo app stays in the repository. To add a widget: write a function in
`lumina-ui/widgets/` that returns `{ tag, props, children, key }`, export it
from `lumina-ui.js`, and cover it in the smoke test.

Repository debugging and maintenance may include AI-assisted analysis and
suggestions.

## License

[Apache-2.0](LICENSE) © Neura Lumina

---

<div align="center">

*LuminaUI is an experiment in bringing Flutter's widget model to the web
without giving up vanilla JavaScript — small enough to read, simple enough to
modify, expressive enough to ship.*

</div>
