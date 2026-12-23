# Polyfills

Import from `webuum` to use customized built-in elements such as `<button is="x-button">`. Webuum checks for native support and loads [@webreflection/custom-elements-builtin](https://www.npmjs.com/package/@webreflection/custom-elements-builtin) only when needed. The package is installed with Webuum.

| Import | Behavior |
| --- | --- |
| `webuum` | Webuum API with automatic support for customized built-ins |
| `webuum/core` | Same API without feature detection or polyfill imports |
| `webuum/polyfill/builtins` | Check and load only the customized built-ins fallback |
| `webuum/polyfill/commands` | Check and load only the Invoker Commands fallback |
| `webuum/polyfill` | Run both checks and load the missing features |

The two entries that enable Invoker Commands require [one additional dependency](#command-api).

## Customized Built-in Elements

Import Webuum in the module that declares the class. In browsers that need the fallback, such as Safari, the module waits for it before evaluating `extends HTMLDialogElement`. Other modules can continue loading in parallel.

```js
import { defineElement } from 'webuum'

class AppDialog extends HTMLDialogElement {
  constructor() {
    super()
    defineElement(this)
  }

  disconnectedCallback() {
    this.$controller?.abort()
  }
}

customElements.define('app-dialog', AppDialog, { extends: 'dialog' })
```

```html
<dialog is="app-dialog">Hello!</dialog>
```

If a component extends a native element directly and uses no Webuum helpers, import the standalone fallback in that component.

```js
import 'webuum/polyfill/builtins'

class SaveButton extends HTMLButtonElement {
  connectedCallback() {
    this.type = 'submit'
  }
}

customElements.define('save-button', SaveButton, { extends: 'button' })
```

::: warning Import order
Putting `import 'webuum/polyfill/builtins'` above `import './save-button.js'` in an application entry point does not make the second module wait. Static imports can evaluate independently. Put the fallback import in the module that declares the class, as shown above. If you cannot change that module, use `await import('./save-button.js')` after the fallback import.
:::

See [Element](/docs/element#customized-built-in-elements) for more examples.

## Skipping automatic detection

If your project uses only autonomous custom elements or handles browser compatibility separately, import from `webuum/core`.

```js
import { WebuumElement } from 'webuum/core'

customElements.define('app-greeting', class extends WebuumElement {})
```

This choice applies to the importing module. A dependency that imports `webuum` or `webuum/elements` still enables automatic detection. Use one entry consistently if your code relies on `instanceof WebuumElement`, since each entry creates its own base class.

For direct CDN imports, use `https://cdn.jsdelivr.net/npm/webuum/dist/core.js`.

## Command API

The [Invoker Commands API](https://developer.mozilla.org/en-US/docs/Web/API/Invoker_Commands_API) lets a button send a command to another element.

```html
<button commandfor="mydialog" command="show-modal">Show modal dialog</button>
<dialog id="mydialog">
  <button commandfor="mydialog" command="close">Close</button>
  Dialog Content
</dialog>
```

To support browsers without this API, install [invokers-polyfill](https://www.npmjs.com/package/invokers-polyfill).

```shell
npm install invokers-polyfill
```

Import the command fallback in the module that needs it.

```js
import 'webuum/polyfill/commands'
```

If you already use `import 'webuum/polyfill'`, you can keep it to enable both fallbacks. The default Webuum entry and the combined entry share the same built-ins check.

See [Command](/docs/command) for custom actions and event handling.
