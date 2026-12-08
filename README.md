<p align="center">
  <img src="https://raw.githubusercontent.com/nikhilrajnair/ng-track-event-directive/main/projects/tracking/assets/ng-track-event-shield-250.png" width="120" height="120" alt="ng-track-event-directive shield logo" />
</p>

# ng-track-event-directive

Track clicks, hovers, viewport visibility, and custom DOM events from Angular templates. The `[trackEvent]` directive sends the event name and optional data to your analytics adapter.

```bash
npm install ng-track-event-directive
```

```html
<button [trackEvent]="trackConfig('signup:clicked', { source: 'hero' })">Sign up</button>
```

- [Getting started](https://nikhilrajnair.github.io/ng-track-event-directive/getting-started) covers Angular compatibility, adapter registration, and a working component.
- [Events and triggers](https://nikhilrajnair.github.io/ng-track-event-directive/guide/events-and-triggers) covers event suffixes, custom triggers, and one-time tracking.
- [Analytics adapters](https://nikhilrajnair.github.io/ng-track-event-directive/guide/adapter-setup) shows how to connect Mixpanel, Google Analytics 4, or Segment.
- [API reference](https://nikhilrajnair.github.io/ng-track-event-directive/api/) · [Demo](https://nikhilrajnair.github.io/ng-track-event-directive/demo) · [Release notes](https://github.com/nikhilrajnair/ng-track-event-directive/releases)

## Contributing

See the [contributor guide](.github/CONTRIBUTING.md) to run the demo, edit the docs, or test a library change.
