# Demo

Use the demo’s event log to see which events fire and what data they send.

## Open in StackBlitz

[Launch the interactive demo](https://stackblitz.com/edit/stackblitz-starters-hsdpibzj?file=package.json).

## Run locally

```bash
npm ci
npm run demo:start
```

Open `http://localhost:4200`. The demo imports the library source, so you can test changes as you go.

For a production demo build, run `npm run demo:build:safe`. It sets `CI=1` to avoid local Angular cache failures.

## Browse the source

- [Application bootstrap](https://github.com/nikhilrajnair/ng-track-event-directive/blob/main/projects/demo-app/src/main.ts)
- [Adapter registration](https://github.com/nikhilrajnair/ng-track-event-directive/blob/main/projects/demo-app/src/app/app.config.ts)
- [Directive import](https://github.com/nikhilrajnair/ng-track-event-directive/blob/main/projects/demo-app/src/app/app.ts)
- [Tracked elements](https://github.com/nikhilrajnair/ng-track-event-directive/blob/main/projects/demo-app/src/app/app.html)
- [Demo adapter](https://github.com/nikhilrajnair/ng-track-event-directive/blob/main/projects/demo-app/src/app/demo-tracking-adapter.ts)
