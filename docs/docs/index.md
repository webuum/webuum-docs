# Getting Started

You can use Webuum with or without a bundler — it's designed to be as native and lightweight as possible.

::: warning
This is a pre-release version. Use in production with caution — the API's may still change before the stable release.
:::

::: tip Migrating from Stimulus?
Follow the [Stimulus to Webuum migration guide](/docs/migrations/stimulus) to move controllers, targets, values and actions to Custom Elements and native browser APIs.
:::

## Installation

### Via package manager

::: code-group
```bash [npm]
npm install webuum
```
```bash [Yarn]
yarn add webuum
```
```bash [pnpm]
pnpm add webuum
```
```bash [Bun]
bun install webuum
```
```bash [Deno]
deno install npm:webuum
```
:::

Then import it in your JavaScript:

```js
import { WebuumElement } from 'webuum'
```

The default import checks for customized built-in support and loads a fallback only when needed. For a build without automatic detection, import from `webuum/core`. See [Polyfills](/docs/polyfills) for standalone fallbacks and browser support.

### Via CDN

```js
import { WebuumElement } from 'https://cdn.jsdelivr.net/npm/webuum/dist/index.js'
```

### Via CDN with importmap
::: code-group
```js [example.js]
import { WebuumElement } from 'webuum'
```
```html [example.html]
<script type="importmap">
  {
    "imports": {
      "webuum": "https://cdn.jsdelivr.net/npm/webuum/dist/index.js"
    }
  }
</script>
```
:::

## Hello World Example

A minimal custom element using Webuum.

::: code-group
```js [example.js]
import { WebuumElement } from 'webuum'

customElements.define('x-hello-world', class extends WebuumElement {
  static parts = {
    $foo: 'custom-name', // maps to data-x-hello-world-part="custom-name"
  }

  static props = {
    $buu: null, // maps to data-buu="Hello world"
  }

  connectedCallback() {
    this.$foo.textContent = this.$buu
  }
})
```
```ts [example.ts]
import { WebuumElement } from 'webuum'

customElements.define('x-hello-world', class extends WebuumElement {
  declare $foo: HTMLElement | null
  declare $buu: string | null
    
  static parts = {
    $foo: 'custom-name', // maps to data-x-hello-world-part="custom-name"
  }

  static props = {
    $buu: null, // maps to data-buu="Hello world"
  }

  connectedCallback() {
    this.$foo.textContent = this.$buu
  }
})
```
```html [example.html]
<x-hello-world data-buu="Hello world">
    <span data-x-hello-world-part="custom-name"></span>
</x-hello-world>
```
:::

The browser upgrades each `<x-hello-world>` on the page when the component is registered.

## Trying Webuum Online

On [StackBlitz](https://stackblitz.com/) or [GitHub](https://github.com/webuum/webuum/tree/main/examples) with basic examples how to use it with [Vite](https://vitejs.dev/) or other frameworks.

<style>
    #trying-winduum-online a {
        display: flex;
        align-items: center;
        gap: 0.5rem;
    }

    #trying-winduum-online a svg {
        width: 0.875rem;
        height: 0.875rem;
    }

    .dark #trying-winduum-online a svg {
        fill: #fff;
    }

    @media all and (max-width: 720px) {
        #trying-winduum-online {
            display: block !important;
            gap: 3rem !important;
        }
    }
</style>

<div id="trying-winduum-online" style="display: flex; gap: 6rem; font-size: 1.125rem;">
<div>

* <a href="https://stackblitz.com/github/webuum/webuum/tree/main/examples/vanilla" target="_blank" rel="noreferrer">vanilla <svg><use href="#icon-sb" /></svg></a>
* <a href="https://stackblitz.com/github/webuum/webuum/tree/main/examples/vite" target="_blank" rel="noreferrer">vite <svg><use href="#icon-sb" /></svg></a>
* <a href="https://stackblitz.com/github/webuum/webuum/tree/main/examples/astro" target="_blank" rel="noreferrer">astro<svg><use href="#icon-sb" /></svg></a>
* <a href="https://stackblitz.com/github/webuum/webuum/tree/main/examples/astro-extended" target="_blank" rel="noreferrer">astro extended<svg><use href="#icon-sb" /></svg></a>

</div>
</div>
