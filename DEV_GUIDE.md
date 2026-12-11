# Dev Guide

Internal notes for contributors. This content is intentionally kept out of
README.md, which is published to package registries.

## Architecture

### Event flow

`CucumberReportPortalFormatter` (built by `createRPFormatterClass(config)`) subscribes to
`options.eventBroadcaster.on('envelope', …)`; `eventHandler` dispatches on the message key.

| Envelope message   | Handler                        | ReportPortal effect                                                                        |
| ------------------ | ------------------------------ | ------------------------------------------------------------------------------------------ |
| `gherkinDocument`  | `onGherkinDocumentEvent`       | none: store the feature and its AST nodes                                                  |
| `pickle`, `hook`   | `onPickleEvent`, `onHookEvent` | none: store for later lookup                                                               |
| `testRunStarted`   | `onTestRunStartedEvent`        | `startLaunch` (agent attribute, `rerun` / `rerunOf`, `id` when `launchId` is set)          |
| `testCase`         | `onTestCaseEvent`              | none: map test steps to pickle steps or Before / After hooks                               |
| `testCaseStarted`  | `onTestCaseStartedEvent`       | start the feature (once), the rule (once), then the scenario                               |
| `testStepStarted`  | `onTestStepStartedEvent`       | `startTestItem` for the step or hook                                                       |
| `attachment`       | `onTestStepAttachmentEvent`    | `rp/...` media types update step / scenario / launch data; others become logs or files     |
| `testStepFinished` | `onTestStepFinishedEvent`      | `finishTestItem` for the step; error log; failed / ambiguous / undefined messages          |
| `testCaseFinished` | `onTestCaseFinishedEvent`      | `finishTestItem` for the scenario (skipped while `willBeRetried`); finish the rule if done |
| `testRunFinished`  | `onTestRunFinishedEvent`       | finish open features; `getPromiseFinishAllItems`, then `finishLaunch` unless `launchId`    |

### Item tree

```text
default                                     scenarioBasedStatistics: true
Launch                                      Launch
└─ Suite "Feature: Login"   SUITE           └─ Test "Feature: Login"    TEST
   └─ Suite "Rule: …"       SUITE (optional)   └─ Test "Rule: …"        TEST (optional)
      └─ Test "Scenario: …" TEST                  └─ Step "Scenario: …" STEP (statistics unit, retry flag)
         ├─ "Before" hook   BEFORE_TEST              └─ nested steps    no statistics
         ├─ Step "Given …"  STEP
         └─ "After" hook    AFTER_TEST
```

Scenario Outline rows are separate scenarios, named `Scenario: name [n]`, with `parameters` from the examples table.

### Patterns in the code

- **Class factory.** `createRPFormatterClass(config)` closes over the user config and returns a `Formatter` subclass, because Cucumber instantiates formatters itself.
- **Storage by id.** `Storage` (`modules/storage.js`) holds everything messages reference by id: features by URI, pickles, hooks, test cases, steps, scenarios, rule children, the launch `tempId`.
- **Attachments as a side channel.** `RPWorld` / `Logger` (`modules/worlds/`) call `this.attach(JSON.stringify(data), mediaType)`; `onTestStepAttachmentEvent` switches on `RP_EVENTS` media types and stores the data until the step or scenario finishes.
- **Code refs.** `utils.formatCodeRef(uri, name)` joins the feature URI and item names (`features/login.feature/Login/User logs in`); `codeRefIndexesMap` numbers repeated outline rows.
- **Files.** `modules/cucumber-reportportal-formatter.js` (formatter, all handlers), `modules/storage.js`, `modules/utils.js` (status mapping, payloads, code refs, attributes from tags), `modules/constants.js` (`CUCUMBER_MESSAGES`, `RP_EVENTS`, `STATUSES`, `TEST_ITEM_TYPES`, `TEST_STEP_FINISHED_RP_MESSAGES`), `modules/worlds/`, `modules/index.js`.

### Where to look

| Symptom                                            | Look here first                                                        |
| -------------------------------------------------- | ---------------------------------------------------------------------- |
| Feature / rule / scenario hierarchy wrong          | `startFeature`, the rule branch in `onTestCaseStartedEvent`, `Storage` |
| Step status wrong (failed / ambiguous / undefined) | `onTestStepFinishedEvent`, `TEST_STEP_FINISHED_RP_MESSAGES`            |
| Attachment / screenshot missing                    | `onTestStepAttachmentEvent` (switches on media type)                   |
| Rerun creates duplicates                           | `rerun` / `rerunOf` (argv first, then config), `onTestRunStartedEvent` |
| Scenarios reported as suites, or the reverse       | `scenarioBasedStatistics`                                              |
| Code-ref mismatch on Scenario Outlines             | `codeRefIndexesMap`                                                    |
| Breaks on a new Cucumber version                   | message shapes in `constants.js`, `getFrameworkVersion`                |
