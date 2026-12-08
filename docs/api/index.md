# API reference

## `TrackEventDirective`

Standalone directive with a required `trackEvent` input of type `TrackConfig`.

```html
<button [trackEvent]="trackConfig('save:clicked', { id: 42 })">Save</button>
```

## `trackConfig`

Creates a typed `TrackConfig` object.

```ts
function trackConfig<E extends string, D = unknown>(
  event: E,
  data?: D,
  onceOrOptions?: boolean | TrackOptions,
): TrackConfig<E, D>;
```

## `provideTrackingAdapter`

Registers a `TrackingAdapter` with Angular dependency injection.

```ts
function provideTrackingAdapter(adapter: TrackingAdapter): Provider;
```

## `TRACKING_ADAPTER`

The `InjectionToken<TrackingAdapter>` used by `provideTrackingAdapter`.

## `parseTriggerFromEvent`

Returns the trigger inferred from the suffix after the final `:`.

```ts
function parseTriggerFromEvent(event: string): TrackTrigger;

parseTriggerFromEvent('save:clicked'); // 'click'
parseTriggerFromEvent('dialog:opened'); // 'unknown'
```

## `TrackConfig`

```ts
interface TrackConfig<E extends string = string, D = unknown> {
  event: E;
  data?: D;
  trigger?: TrackTrigger;
  once?: boolean;
}
```

- `event` is the analytics event name. Its suffix selects the trigger when `trigger` is omitted.
- `data` is passed unchanged to the adapter.
- `trigger` selects a standard or custom DOM event, or the special `view` trigger.
- `once` overrides the trigger's default one-time behavior.

## `TrackOptions`

```ts
interface TrackOptions {
  trigger?: TrackTrigger;
  once?: boolean;
}
```

Pass this object as the third `trackConfig` argument. A boolean in the same position sets `once` directly.

## `TrackTrigger`

```ts
type TrackTrigger = 'click' | 'view' | 'hover' | 'unknown' | (string & {});
```

Use `view` for viewport tracking or `hover` for `mouseenter`. The directive skips `unknown` and uses other nonempty strings as DOM event names. See [Events and triggers](/guide/events-and-triggers).

## `TrackingAdapter`

```ts
interface TrackingAdapter {
  track(eventName: string, data?: unknown): void;
}
```

See [Analytics adapters](/guide/adapter-setup) for provider examples.
