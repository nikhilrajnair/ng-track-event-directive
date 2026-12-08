# Getting started

Add `[trackEvent]` to a button and check the event in your browser console.

## 1. Install

```bash
npm install ng-track-event-directive
```

Releases from `1.4.0` require Angular 22 (`@angular/core` and `@angular/common`). For Angular 21.2, pin `1.3.3` so npm stays on a compatible version.

```bash
npm install ng-track-event-directive@1.3.3
```

The examples below use the Angular 22 release. The `trigger` option requires `1.5.0` or later.

## 2. Register an adapter

Register a console adapter in `app.config.ts` to check which events the directive sends.

```ts
// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideTrackingAdapter, type TrackingAdapter } from 'ng-track-event-directive';

const trackingAdapter: TrackingAdapter = {
  track(eventName, data) {
    console.log('[analytics]', eventName, data);
  },
};

export const appConfig: ApplicationConfig = {
  providers: [provideTrackingAdapter(trackingAdapter)],
};
```

## 3. Use the directive

Import `TrackEventDirective` into the component and expose `trackConfig` to its template.

```ts
// app.ts
import { Component } from '@angular/core';
import { TrackEventDirective, trackConfig } from 'ng-track-event-directive';

@Component({
  selector: 'app-root',
  imports: [TrackEventDirective],
  template: `
    <button [trackEvent]="trackConfig('signup:clicked', { source: 'hero' })">Sign up</button>
  `,
})
export class App {
  protected readonly trackConfig = trackConfig;
}
```

Clicking the button calls `trackingAdapter.track('signup:clicked', { source: 'hero' })`.

To send events to your analytics provider, replace the console adapter. See [Analytics adapters](/guide/adapter-setup).
