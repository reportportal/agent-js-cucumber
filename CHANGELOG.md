
## [5.6.5] - 2026-12-08
### Security
- Addressed [CVE-2026-12143](https://www.cve.org/CVERecord?id=CVE-2026-12143), [CVE-2026-67312](https://www.cve.org/CVERecord?id=CVE-2026-67312), [CVE-2026-67313](https://www.cve.org/CVERecord?id=CVE-2026-67313), [CVE-2026-67314](https://www.cve.org/CVERecord?id=CVE-2026-67314), [CVE-2026-67315](https://www.cve.org/CVERecord?id=CVE-2026-67315), [CVE-2026-67316](https://www.cve.org/CVERecord?id=CVE-2026-67316), [CVE-2026-67317](https://www.cve.org/CVERecord?id=CVE-2026-67317), [CVE-2026-67318](https://www.cve.org/CVERecord?id=CVE-2026-67318), [CVE-2026-67319](https://www.cve.org/CVERecord?id=CVE-2026-67319), [CVE-2026-67320](https://www.cve.org/CVERecord?id=CVE-2026-67320), [CVE-2026-67321](https://www.cve.org/CVERecord?id=CVE-2026-67321), [CVE-2026-101898](https://www.cve.org/CVERecord?id=CVE-2026-101898), [CVE-2026-101899](https://www.cve.org/CVERecord?id=CVE-2026-101899), [CVE-2026-101900](https://www.cve.org/CVERecord?id=CVE-2026-101900), [CVE-2026-101901](https://www.cve.org/CVERecord?id=CVE-2026-101901), [CVE-2026-101902](https://www.cve.org/CVERecord?id=CVE-2026-101902), [CVE-2026-101903](https://www.cve.org/CVERecord?id=CVE-2026-101903), [CVE-2026-101904](https://www.cve.org/CVERecord?id=CVE-2026-101904), [CVE-2026-101905](https://www.cve.org/CVERecord?id=CVE-2026-101905), [CVE-2026-101906](https://www.cve.org/CVERecord?id=CVE-2026-101906), [CVE-2026-101908](https://www.cve.org/CVERecord?id=CVE-2026-101908), [CVE-2026-101909](https://www.cve.org/CVERecord?id=CVE-2026-101909), [CVE-2026-111755](https://www.cve.org/CVERecord?id=CVE-2026-111755), [CVE-2026-111756](https://www.cve.org/CVERecord?id=CVE-2026-111756), [CVE-2026-116689](https://www.cve.org/CVERecord?id=CVE-2026-116689).
### Changed
- `@reportportal/client-javascript` bumped to version `5.6.1`.

## [5.6.4] - 2026-09-15
### Changed
- `@reportportal/client-javascript` bumped to version `5.6.0`.

## [5.6.3] - 2026-05-26
### Security
- Addressed [CVE-2025-69873](https://www.cve.org/CVERecord?id=CVE-2025-69873), [CVE-2026-33532](https://www.cve.org/CVERecord?id=CVE-2026-33532), [CVE-2026-33750](https://www.cve.org/CVERecord?id=CVE-2026-33750), [CVE-2026-32141](https://www.cve.org/CVERecord?id=CVE-2026-32141), [CVE-2026-33228](https://www.cve.org/CVERecord?id=CVE-2026-33228), [CVE-2026-26996](https://www.cve.org/CVERecord?id=CVE-2026-26996), [CVE-2026-27903](https://www.cve.org/CVERecord?id=CVE-2026-27903), [CVE-2026-27904](https://www.cve.org/CVERecord?id=CVE-2026-27904), [CVE-2026-33671](https://www.cve.org/CVERecord?id=CVE-2026-33671), [CVE-2026-33672](https://www.cve.org/CVERecord?id=CVE-2026-33672).
### Added
- Google Analytics improvements.

## [5.6.2] - 2026-02-05
### Added
- Support for custom log methods with flexible log levels beyond the predefined ones (INFO, ERROR, DEBUG, TRACE, FATAL, WARN). Check the [Logs](README.md#Logs) section in the README for detailed usage examples.
**Note:** Custom logs management supported by ReportPortal versions from [25.2](https://github.com/reportportal/reportportal/releases/tag/25.2).
### Changed
- `@reportportal/client-javascript` bumped to version `5.5.10`.

## [5.6.1] - 2025-10-21
### Added
- OAuth 2.0 Password Grant authentication, check [Authentication Options](https://github.com/reportportal/agent-js-cucumber?tab=readme-ov-file#authentication-options) for more details.
- Allow configuring the HTTP retry strategy via `restClientConfig.retry` and tune the [default policy](https://github.com/reportportal/client-javascript?tab=readme-ov-file#retry-configuration).
### Changed
- `@reportportal/client-javascript` bumped to version `5.4.3`.

## [5.6.0] - 2025-09-02
### Added
- `@cucumber/cucumber` version 12 support. Addressed [181](https://github.com/reportportal/agent-js-cucumber/issues/181).
### Changed
- **Breaking change** Drop support of Node.js 14. The version [5.5.0](https://github.com/reportportal/agent-js-cucumber/releases/tag/v5.5.0) is the latest that supports it.
- Revert time format back to milliseconds (based on [#217](https://github.com/reportportal/client-javascript/issues/217#issuecomment-2659843471)). This is also fixing the issue with agents installation on ARM processors [#212](https://github.com/reportportal/agent-js-cypress/issues/212).
- `@reportportal/client-javascript` bumped to version `5.4.1`.
### Security
- Updated versions of vulnerable packages (axios).

## [5.5.2] - 2025-05-13
### Fixed
- Adjusted retrieval of active features. Addressed [168](https://github.com/reportportal/agent-js-cucumber/issues/168)

## [5.5.1] - 2025-02-26
### Added
- `launchId` option to the config to attach run results to an existing launch. Related to parallel execution on one and several machines.

## [5.5.0] - 2024-10-01
### Added
- `@cucumber/cucumber` version 11 support. Addressed [169](https://github.com/reportportal/agent-js-cucumber/issues/169).
### Changed
- **Breaking change** Drop support of Node.js 12. The version [5.4.0](https://github.com/reportportal/agent-js-cucumber/releases/tag/v5.4.0) is the latest that supports it.
- The agent now supports reporting the time for launches, test items and logs with microsecond precision in the ISO string format.
For logs, microsecond precision is available on the UI from ReportPortal version 24.2.
- `@reportportal/client-javascript` bumped to version `5.3.0`.
### Deprecated
- Node.js 14 usage. This minor version is the latest that supports Node.js 14.

## [5.4.0] - 2024-07-17
### Added
- New API methods for scenarios.
### Fixed
- Scenario retries are inconsistently tagged. Addressed [#142](https://github.com/reportportal/agent-js-cucumber/issues/142).
### Changed
- `@reportportal/client-javascript` bumped to version `5.1.4`, new `launchUuidPrintOutput` types introduced: 'FILE', 'ENVIRONMENT'.
### Security
- Updated versions of vulnerable packages (braces).
### Deprecated
- Node.js 12 usage. This minor version is the latest that supports Node.js 12.

## [5.3.1] - 2024-04-30
### Security
- Updated versions of vulnerable packages (@reportportal/client-javascript, @cucumber/cucumber).

## [5.3.0] - 2024-02-07
### Added
- `@cucumber/cucumber` version 10 support. Addressed [155](https://github.com/reportportal/agent-js-cucumber/issues/155).
### Changed
- **Breaking change** Drop support of cucumber <7. Addressed [153](https://github.com/reportportal/agent-js-cucumber/issues/153).
- **Breaking change** Drop support of Node.js 10. The version [5.2.3](https://github.com/reportportal/agent-js-cucumber/releases/tag/v5.2.3) is the latest that supports it.
- `@reportportal/client-javascript` bumped to version `5.1.0`.

## [5.2.3] - 2024-01-19
### Deprecated
- Node.js 10 usage. This version is the latest that supports Node.js 10.
### Changed
- `@reportportal/client-javascript` bumped to version `5.0.15`.
### Security
- Updated versions of vulnerable packages (@babel/traverse, follow-redirects).

## [5.2.2] - 2023-07-18
### Added
- `@cucumber/cucumber` version 9 support. Addressed [147](https://github.com/reportportal/agent-js-cucumber/issues/147).
### Changed
- `token` configuration option was renamed to `apiKey` to maintain common convention.
- `@reportportal/client-javascript` bumped to version `5.0.12`.

## [5.2.1] - 2023-02-21
### Added
- Provide BDD entities titles to their names
- Screenshot attaching on failure
- Parallel reporting support 
### Fixed
- Finish feature/scenario only when its children have already been finished
- [#130](https://github.com/reportportal/agent-js-cucumber/issues/130) DEBUG mode in the config file does not report to Debug

## [5.1.1] - 2023-01-05
### Fixed
- [#118](https://github.com/reportportal/agent-js-cucumber/issues/118) Scenarios in separate Feature files are reported under same Feature
- [#119](https://github.com/reportportal/agent-js-cucumber/issues/119) Status interrupted for second scenario
- Cucumber <6 version compatibility issues

## [5.1.0] - 2022-11-29
### Added
- `@cucumber/cucumber` versions 7-8 support.
### Updated
- `@reportportal/client-javascript` version to the latest

## [5.0.2] - 2021-06-23
### Fixed
- Launch status calculation
### Updated
- `@reportportal/client-javascript` version to the latest

## [5.0.1] - 2020-11-04
### Fixed
- [#66](https://github.com/reportportal/agent-js-cucumber/issues/66) Incorrect calculation of test status
- Lots of other bugs
### Updated
- `@reportportal/client-javascript` version to the latest

## [5.0.0] - 2020-08-28
### Added
- Full compatibility with ReportPortal version 5.* (see [reportportal releases](https://github.com/reportportal/reportportal/releases))
### Deprecated
- Previous package versions (`reportportal-agent-cucumber`, `agent-js-cucumber`) will no longer supported by reportportal.io
