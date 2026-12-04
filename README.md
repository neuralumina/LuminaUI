<div align="center">

# LuminaUI

**LuminaUI is a JavaScript library for building user interfaces.**

Build responsive, reactive web apps with plain JavaScript and a familiar widget-based API inspired by Flutter.

[![CI](https://github.com/NeuraLumina/LuminaUI/actions/workflows/ci.yml/badge.svg)](https://github.com/NeuraLumina/LuminaUI/actions/workflows/ci.yml)
[![npm version](https://img.shields.io/npm/v/%40neuralumina%2Flumina-ui)](https://www.npmjs.com/package/@neuralumina/lumina-ui)
[![License](https://img.shields.io/npm/l/%40neuralumina%2Flumina-ui)](LICENSE)
![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)

[Documentation](https://luminaui.neuralumina.com) · [Tutorial](https://luminaui.neuralumina.com) · [API Reference](https://luminaui.neuralumina.com) · [Changelog](CHANGELOG.md) · [Releases](https://github.com/NeuraLumina/LuminaUI/releases)

</div>

LuminaUI lets you compose interfaces from small, reusable widgets using modern JavaScript. It has no JSX compiler, virtual DOM, or runtime dependencies, and renders directly to the browser DOM.

```js
import { mount, useState, Column, Text, Button } from "@neuralumina/lumina-ui";

function App() {
  const [count, setCount] = useState(0);

  return Column({ gap: 12, padding: 24 }, [
    Text(`Count: ${count()}`, { size: 20, weight: 800 }),
    Button({
      text: "Add",
      onClick: () => setCount((value) => value + 1),
    }),
  ]);
}

mount(App, document.getElementById("root"));
```

## Declarative widgets

Create UI by composing widgets. LuminaUI widgets return renderable values that the renderer turns into real DOM nodes.

```js
Column({ gap: 16, align: "center" }, [
  Text("Welcome to LuminaUI", { as: "h1", size: 32, weight: 900 }),
  Button({ text: "Get started" }),
]);
```

Widgets can receive configuration as their first argument and child widgets as their second argument. A widget can also accept a `child` prop when it has only one child.

```js
Column([Text("Compact syntax")]);
Column({ gap: 12 }, [Text("Configured syntax")]);
Padding({ padding: 16, child: Text("One child") });
```

## Reactive state

LuminaUI keeps state explicit. `useState` returns a getter, setter, and subscription function.

```js
import { useState } from "@neuralumina/lumina-ui";

const [count, setCount, subscribe] = useState(0);

subscribe(() => {
  console.log("Count changed:", count());
});

setCount((value) => value + 1);
```

Subscribe the renderer callback once inside a component, then read state through the getter while rendering:

```js
const [count, setCount, subscribe] = useState(0);
const subscribed = new WeakSet();

function Counter(forceUpdate) {
  if (!subscribed.has(forceUpdate)) {
    subscribe(forceUpdate);
    subscribed.add(forceUpdate);
  }

  return Button({
    text: `Count: ${count()}`,
    onClick: () => setCount((value) => value + 1),
  });
}
```

## Installation

Install LuminaUI from npm:

```bash
npm install @neuralumina/lumina-ui
```

LuminaUI works with Vite, Parcel, Webpack, and other modern ESM tools.

```html
<div id="root"></div>
<script type="module" src="./app.js"></script>
```

You can also serve it without a bundler using an import map:

```html
<script type="importmap">
  {
    "imports": {
      "@neuralumina/lumina-ui": "./node_modules/@neuralumina/lumina-ui/lumina-ui.js"
    }
  }
</script>
```

## Learn LuminaUI

Visit the [official documentation](https://luminaui.neuralumina.com) for installation guidance, tutorials, API reference, and copyable examples.

The package includes:

- Layout, text, form, control, and display widgets
- Scrolling and navigation widgets
- Dialogs, menus, popovers, toolbars, and snack bars
- Reactive state, stores, effects, routing, and theming
- Accessible interaction, gesture, and animation widgets
- Sortable data tables and selection controls
- A built-in `DevTools` error overlay
- Responsive spacing and sizing for mobile and desktop

## Example app

The repository includes an ecommerce storefront and admin console built entirely with LuminaUI widgets.

```bash
git clone https://github.com/NeuraLumina/LuminaUI.git
cd LuminaUI
python3 -m http.server 4173
```

Open [http://localhost:4173](http://localhost:4173).

## Development

```bash
npm test          # run syntax checks and the DOM smoke test
npm run pack:dry  # preview the publishable npm package
```

The source is organized by responsibility:

```text
lumina-ui/
├── core/       # renderer, state, elements, errors, and utilities
├── widgets/    # widget implementations
└── app/        # example application
```

## Contributing

Contributions are welcome. Before submitting a pull request:

1. Write a focused widget or bug fix.
2. Export public APIs from `lumina-ui.js` when appropriate.
3. Add coverage to `scripts/smoke-test.mjs`.
4. Run `npm test` and verify the demo locally.

For a major API or architectural change, open an issue first to discuss the proposal.

## License

LuminaUI is available under the [Apache-2.0 License](LICENSE).

Copyright © Neuralumina

---

<div align="center">

LuminaUI is lightweight, framework-free JavaScript for building interfaces with real DOM nodes.

</div>
