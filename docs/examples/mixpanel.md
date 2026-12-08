# Send events to Mixpanel

Install the Mixpanel browser SDK.

```bash
npm install mixpanel-browser
```

Initialize Mixpanel with your project token and register the adapter in `app.config.ts`.

```ts
import { ApplicationConfig } from '@angular/core';
import mixpanel from 'mixpanel-browser';
import { provideTrackingAdapter, type TrackingAdapter } from 'ng-track-event-directive';

mixpanel.init('your_mixpanel_project_token', {
  track_pageview: true,
  persistence: 'localStorage',
});

const mixpanelAdapter: TrackingAdapter = {
  track(eventName, data) {
    mixpanel.track(eventName, (data ?? {}) as Record<string, unknown>);
  },
};

export const appConfig: ApplicationConfig = {
  providers: [provideTrackingAdapter(mixpanelAdapter)],
};
```

Trigger a tracked event in your app and check Mixpanel Live View.
