# Analytics adapters

Implement `TrackingAdapter.track` to send the event name and optional data to your analytics provider. Register the adapter in `app.config.ts`. If you omit the adapter, the directive drops events.

```ts
import { provideTrackingAdapter } from 'ng-track-event-directive';
import { trackingAdapter } from './tracking-adapter';

export const appConfig = {
  providers: [provideTrackingAdapter(trackingAdapter)],
};
```

## Mixpanel

See the [Mixpanel example](/examples/mixpanel) for installation and registration.

## Google Analytics 4

Load the Google tag before using this adapter.

```ts
import type { TrackingAdapter } from 'ng-track-event-directive';

declare function gtag(...args: unknown[]): void;

export const trackingAdapter: TrackingAdapter = {
  track: (eventName, data) => gtag('event', eventName, (data ?? {}) as Record<string, unknown>),
};
```

## Segment

Load Segment Analytics.js before using this adapter.

```ts
import type { TrackingAdapter } from 'ng-track-event-directive';

declare const analytics: {
  track(eventName: string, properties?: Record<string, unknown>): void;
};

export const trackingAdapter: TrackingAdapter = {
  track: (eventName, data) => analytics.track(eventName, (data ?? {}) as Record<string, unknown>),
};
```
