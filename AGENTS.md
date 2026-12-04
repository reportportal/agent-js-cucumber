# AGENTS.md

`@reportportal/agent-js-cucumber`: a **Cucumber.js formatter** (not a reporter) driven by Cucumber's `envelope` message stream, reporting to ReportPortal via `@reportportal/client-javascript`. Plain CommonJS JS (no build); Node >= 16; `@cucumber/cucumber` 7.x – 12.x; Jest for its own tests.

See `DEV_GUIDE.md` for event flow, item tree, and code patterns.

## Commands

| Task     | Command                                                                                               |
| -------- | ----------------------------------------------------------------------------------------------------- |
| Install  | `npm install`                                                                                         |
| Lint     | `npm run lint` (ESLint + Prettier over `modules/**/*.js`); fix with `npm run format`                  |
| Test     | `npm test`; one file `npx jest tests/cucumber-reportportal-formatter.spec.js`; one test `-t "<name>"` |
| Coverage | `npm run test:coverage` (global 80% threshold: branches, functions, lines, statements)                |

CI (`.github/workflows/CI-pipeline.yml`, Node 24): `npm install` → lint → test:coverage.

## Rules & gotchas

**Event handlers**

- All work starts in `eventHandler(envelope)`, which switches on the message key (`CUCUMBER_MESSAGES` in `modules/constants.js`); add a new message type there.
- Never `await` a client call in a handler; the client orders requests by `tempId`. `onTestRunFinishedEvent` waits with `getPromiseFinishAllItems` before `finishLaunch`.
- Never throw from a handler; log the error instead.
- Pair every `startTestItem` with a `finishTestItem` under the right parent `tempId`.

**State & lifecycle**

- Keep cross-message state in `Storage` (`modules/storage.js`): documents, pickles, hooks, test cases, steps, feature / rule / scenario `tempId`s. Messages refer to each other by id, so look things up there instead of caching on the formatter.
- Features start lazily on their first scenario and finish at `testRunFinished`. Rules finish when their last child scenario finishes.
- A set `launchId` joins an existing launch, which is then never finished here.
- `rerun` / `rerunOf` come from Cucumber's `parsedArgvOptions` first, then from the config.

**Known traps**

- `scenarioBasedStatistics: true` changes the whole entity model (DEV_GUIDE → Item tree). Test both modes when touching item types, statuses or retries.
- Without `scenarioBasedStatistics`, retried attempts reuse the same scenario item; with it, each attempt is its own item with `retry: true`.
- Scenario Outline rows get ` [n]` suffixes on name and code ref through `codeRefIndexesMap`; it is cleared when a rule finishes.
- `RPWorld` talks to the formatter only through `this.attach(JSON, '<rp/... media type>')` (`RP_EVENTS`); plain `text/plain` JSON attachments are logs. Keep the media types stable.
- Keep every Cucumber version in the peer range working; message shapes differ between majors.
- HTTP, retries, auth, proxy and config validation belong to `@reportportal/client-javascript`, not here.

## Public contract

Users depend on these. Ask before changing any, and update `README.md` in the same change.

- `modules/index.js` exports `createRPFormatterClass(config)`, `RPWorld` and `Logger`; users build a formatter file from the factory and pass it with `--format`.
- Options come only from the config passed to `createRPFormatterClass` (no `RP_*` env vars here), including `scenarioBasedStatistics`, `skippedIssue`, `launchId`, `rerun` / `rerunOf`.
- Public API: `RPWorld` / `Logger` step-definition methods (`log` + level methods, `setTestCaseId`, `addAttributes`, `addDescription`, `setStatus*`, `setLaunchStatus*`, and the scenario-level `setScenarioTestCaseId`, `addScenarioAttributes`, `addScenarioDescription`, `setScenarioStatus*`) and the `rp/...` attachment media types.
- `package.json`: `main: ./modules/index`, `files: ["/modules"]`, `engines.node >=16.x`, `peerDependencies["@cucumber/cucumber"]`, scripts.

## Tests

- Jest; specs match `tests/*.spec.js`. Every `modules/` change comes with a test.
- Reuse `tests/mocks.js` (`RPClientMock`, `getDefaultConfig`, `mockedDate`) and the envelope fixtures in `tests/data.js` instead of new mocks.
- Never hit a real ReportPortal.

## Boundaries

**Always**

- Run `npm run lint` and `npm test` before calling a change done.
- Update `README.md` when a user-facing option or default changes.

**Ask first**

- Any [public contract](#public-contract) change.
- Adding, removing, or upgrading a dependency, or changing the `@cucumber/cucumber` peer range (runtime deps must pass `npm audit`).
- Editing `CHANGELOG.md` ([keepachangelog](https://keepachangelog.com/en/1.1.0/); version and date headings are added at release time) or `VERSION` / `version_fragment`.

**Never**

- Read, print, or commit `.env*` files (ReportPortal credentials).
- Commit `coverage/`, `*.tgz`, or `.codegraph/` data.
- Put contributor notes in `README.md` (published to npm; use `DEV_GUIDE.md`), or run `npm publish`.
- Branch from or target `master`: `develop` is the working branch, `master` the release branch.
