# Contributing to ng-track-event-directive

Fork and clone the repository. Use Node.js `^22.22.3 || ^24.15.0 || ^26.0.0` and run `npm ci` from the repository root.

## Find your way around

| Path                                                  | What's there                                        |
| ----------------------------------------------------- | --------------------------------------------------- |
| [`projects/tracking/src/`](../projects/tracking/src/) | The directive, adapter registration, and unit tests |
| [`projects/demo-app/src/`](../projects/demo-app/src/) | Angular demo that uses the workspace library        |
| [`docs/`](../docs/)                                   | VitePress guides and API reference                  |

Run `npm run demo:start` and open [the demo](http://localhost:4200) to see events in its log. Run `npm run docs:dev` and open [the docs](http://localhost:4000) to preview Markdown changes. VS Code starts the docs task on folder open.

## Open a pull request

Create a branch from `main`. In your PR, describe what changed and how you checked it. Update tests for behavior changes and docs for changes that affect users.

CI runs these commands from the repository root.

```bash
npm run prettier
npm run test
npm run build
npm run docs:build
npm run demo:build:safe
```

Use [Conventional Commits](https://www.conventionalcommits.org/), such as `fix: prevent duplicate hover events` or `docs: clarify adapter setup`. The release workflow uses `feat`, `fix`, and `perf` commits to publish releases. Mark breaking changes with `!` or a `BREAKING CHANGE:` footer.

Pull requests need passing CI and maintainer review before merge.

## Report an issue

Use the [issue templates](https://github.com/nikhilrajnair/ng-track-event-directive/issues/new/choose) for bugs and feature requests. Report vulnerabilities through the private channel in the [security policy](./SECURITY.md).

Follow the project's [Code of Conduct](./CODE_OF_CONDUCT.md).
