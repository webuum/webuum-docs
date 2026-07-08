# Elements

Webuum ships ready-made element mixins that package common patterns built on top of its helpers. Like the [observers](/docs/observers), they live in a separate entry point, so you only pay for them when you actually use them:

```js
import { WebuumLazyElement } from 'webuum/elements'
```

## `WebuumLazyElement`

`WebuumLazyElement(Element)` is a class mixin — it takes any custom element constructor and returns a subclass wired for lazy initialization, deferring expensive setup until the element scrolls into view.

Under the hood it:

- runs [`defineElement()`](/docs/element#composition-definition) in the constructor, so Webuum features like the lifecycle-bound [`$signal`](/docs/element#cleanup-with-signal) are available even on base classes that don't extend `WebuumElement`
- starts a [`defineIntersectionObserver`](/docs/observers#defineintersectionobserver) (with `threshold: 0.1`) in `connectedCallback`
- aborts `$controller` in `disconnectedCallback`, which disconnects the observer automatically

Implement `intersectCallback(entry)` on your class and run the deferred work once `entry.isIntersecting`:

```js
import { WebuumLazyElement } from 'webuum/elements'

customElements.define('x-comments', class extends WebuumLazyElement(HTMLElement) {
  intersectCallback(entry) {
    if (!entry.isIntersecting || this.$loaded) return

    this.$loaded = true
    // expensive work — fetch data, import a script, hydrate…
  }
})
```

The observer keeps reporting every intersection change, so guard one-shot initialization with a flag like `$loaded` above.

::: tip
If you need different `IntersectionObserver` options, or want to keep a reference to the observer to `disconnect()` it manually, use [`defineIntersectionObserver`](/docs/observers#defineintersectionobserver) directly — see the [lazy load example](/docs/observers#example-lazy-load-an-element).
:::
