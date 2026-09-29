Contributions that make DeckLab clearer, more accurate and easier to test are welcome.

## Ways to help

- Report a reproducible visual or interaction problem.
- Compare a specific scenario with real hardware.
- Share a minimal plugin compatibility finding and its trace.
- Improve confusing labels, keyboard access, documentation or starter examples.
- Propose a focused code change with evidence for the changed behaviour.

Use [Issues](https://github.com/violet89-stack/DeckLab/issues) to discuss substantial work before implementing it. Use [Community testing](Community-Testing) for report details and keep unrelated problems separate.

## Developer setup

Use **Node.js 22+**, **Python 3.10+** and Playwright Chromium. From a source checkout:

```sh
npm ci --ignore-scripts
npx playwright install chromium
npm run check:release
npm test
```

Linux may also need Playwright's system dependencies; the repository [testing guide](https://github.com/violet89-stack/DeckLab/blob/main/TESTING.md) describes supported setup options.

Useful groups are `npm run test:core`, `npm run test:browser` and `npm run test:security`. A group run only supplies evidence for that group. Results are written under `test-results/` unless an explicit artifact directory is configured.

GitHub CI covers Windows and Linux. Review the [actual workflow results](https://github.com/violet89-stack/DeckLab/actions) for the commit being discussed. Existing workflow configuration or old passing logs do not establish that a new change passed.

## Protocol changes

`sdk-contract.json` is the canonical inventory. Individual fixtures live in `fixtures/protocol/`. Regenerate the derived browser data and check it with:

```sh
node scripts/build-sdk-data.cjs
node tests-protocol.cjs
```

Add independent expected packet/state assertions for new behaviour, including relevant controller and version cases. Accepting an event name or passing an unsupported-command rejection must not inflate implementation coverage.

## Contribution boundaries

Original source changes use **MPL-2.0**. Preserve third-party notices and include assets only when their rights and attribution permit it. Do not commit private profiles, proprietary imported plugins, credentials or generated personal logs.

Explain the problem, resulting behaviour, checks performed and remaining limits in a pull request. For documentation fixes, point to the affected wiki section or propose the corresponding repository-guide change.

## Priorities and possible directions

These are discussion areas, not delivery promises:

| Area | Useful next evidence or improvement |
| --- | --- |
| Rendering and controls | Real-device alignment checks, every dial position, zoom/GPU behaviour and LCD-region interaction |
| Protocol compatibility | More complete behavioural assertions, SDK sample testing, PI/lifecycle correctness and version cases |
| Hardware validation | Comparable community captures with reproducible scenarios |
| Profile adaptation | Reviewable cross-device reflow and suggestions for unsupported controllers |
| Native packaging | Explore tested native profile/plugin export workflows; not currently implemented |
| Creator tools | More LCD templates, reusable assets, animations and guided examples |
| Distribution | Easier setup and clearer release/update guidance |

The 1.3.11 release adds a bundled Neo Dino Runner sample. These wiki guides cover that release. Watch [Releases](https://github.com/violet89-stack/DeckLab/releases) for published changes.

See [CONTRIBUTING.md](https://github.com/violet89-stack/DeckLab/blob/main/CONTRIBUTING.md) for repository contribution guidance.
