# Events and triggers

Use these event-name endings to select a trigger. The directive also accepts the suffix on its own, such as `clicked`.

| Suffix     | Trigger                           | Default `once` |
| ---------- | --------------------------------- | -------------- |
| `:clicked` | click                             | `false`        |
| `:hovered` | mouse enter                       | `false`        |
| `:viewed`  | viewport (`IntersectionObserver`) | `true`         |

```html
<button [trackEvent]="trackConfig('checkout:clicked', { step: 1 })">Checkout</button>
<div [trackEvent]="trackConfig('help:hovered')">Hover for help</div>
<section [trackEvent]="trackConfig('hero:viewed')">Hero</section>
```

## One-time events

Pass a boolean as the third argument to `trackConfig` to override `once`.

```ts
trackConfig('save:clicked', undefined, true); // first click only
trackConfig('promo:viewed', { campaign: 'summer' }, false); // every intersection
```

Changing the event name or trigger lets the next matching event fire again.

## Explicit DOM triggers

Use `trigger` to listen for a standard or custom DOM event. An explicit trigger overrides the suffix.

```ts
trackConfig('search:focused', { source: 'header' }, { trigger: 'focus' });
trackConfig('form:submitted', undefined, { trigger: 'submit' });
trackConfig('dialog:opened', undefined, { trigger: 'dialog-opened', once: true });
```

The directive sends only the configured `data` to the adapter. To track an Angular component output, call the adapter from the output handler or dispatch a DOM `CustomEvent` from the component host.

## View events

`:viewed` uses `IntersectionObserver` with a threshold of `0.1` and sends events for intersecting entries. Browsers without `IntersectionObserver` skip view tracking.

## Unknown suffixes

If the directive cannot infer a trigger and you omit `trigger`, it skips the event and logs a warning in development mode.
