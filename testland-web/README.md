# Testland Web

Testing web front ends: browser end-to-end tests, visual regression, accessibility, localization, PDF and print output, browser extensions, and progressive web apps.

37 skills and 7 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-web@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland Web.

## Try it

- "Set up Playwright end-to-end tests for our sign-up flow."
- "Audit this page for WCAG 2.2 accessibility issues and write tests for them."
- "Add visual regression checks to our component library."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Frontend | testland-essentials + testland-web |
| SDET | testland-essentials + testland-web + testland-api + testland-unit-testing |
| Automation engineer | testland-essentials + testland-web + testland-api + testland-mobile-desktop |

## Skills

| Skill | What it does | Skillland |
| --- | --- | --- |
| [browser-matrix-strategy-reference](skills/browser-matrix-strategy-reference/SKILL.md) | Use when deciding which browsers, OS versions and devices to test: a three-tier matrix built from traffic data, quarterly re-tier reviews, a published support… | [![Skillland score for browser-matrix-strategy-reference](https://skillland.io/badge/testland/qa/browser-matrix-strategy-reference)](https://skillland.io/skills/testland/qa/browser-matrix-strategy-reference) |
| [cloud-grid-e2e](skills/cloud-grid-e2e/SKILL.md) | Use when E2E tests must run on real browsers and devices in BrowserStack Automate, Sauce Labs or LambdaTest: credentials, the WebDriver hub URL and vendor capa… | [![Skillland score for cloud-grid-e2e](https://skillland.io/badge/testland/qa/cloud-grid-e2e)](https://skillland.io/skills/testland/qa/cloud-grid-e2e) |
| [cypress-testing](skills/cypress-testing/SKILL.md) | Use for any question or task about Cypress tests, including quick how-to questions and one pasted test to fix: stubbing API calls with cy.intercept, replacing… | [![Skillland score for cypress-testing](https://skillland.io/badge/testland/qa/cypress-testing)](https://skillland.io/skills/testland/qa/cypress-testing) |
| [playwright-agents](skills/playwright-agents/SKILL.md) | Use when a coding agent works with Playwright through playwright-cli, Playwright MCP or the planner, generator and healer Test Agents: setting them up, reviewi… | [![Skillland score for playwright-agents](https://skillland.io/badge/testland/qa/playwright-agents)](https://skillland.io/skills/testland/qa/playwright-agents) |
| [playwright-testing](skills/playwright-testing/SKILL.md) | Use for any question or task about Playwright tests, including quick how-to questions, one login or form test, and one flaky pasted test: role-based locators,… | [![Skillland score for playwright-testing](https://skillland.io/badge/testland/qa/playwright-testing)](https://skillland.io/skills/testland/qa/playwright-testing) |
| [selenium-grid-4-runner](skills/selenium-grid-4-runner/SKILL.md) | Use when cross-browser tests must run on a self-hosted Selenium Grid 4 for data residency or cost: standalone or hub-and-node, the Docker images, node registra… | [![Skillland score for selenium-grid-4-runner](https://skillland.io/badge/testland/qa/selenium-grid-4-runner)](https://skillland.io/skills/testland/qa/selenium-grid-4-runner) |
| [selenium-testing](skills/selenium-testing/SKILL.md) | Use for any question or task about Selenium WebDriver tests in Java, Python, C# or other bindings, including quick how-to questions and one pasted test to fix:… | [![Skillland score for selenium-testing](https://skillland.io/badge/testland/qa/selenium-testing)](https://skillland.io/skills/testland/qa/selenium-testing) |
| [web-e2e-overview](skills/web-e2e-overview/SKILL.md) | Use when a web app has no E2E tests yet, a team is choosing or replacing an E2E framework, or a first browser test must go green. | [![Skillland score for web-e2e-overview](https://skillland.io/badge/testland/qa/web-e2e-overview)](https://skillland.io/skills/testland/qa/web-e2e-overview) |
| [webdriverio-testing](skills/webdriverio-testing/SKILL.md) | Use for any question or task about WebdriverIO, including converting Selenium code to WDIO and one runner for web and Appium mobile tests: npm init wdio scaffo… | [![Skillland score for webdriverio-testing](https://skillland.io/badge/testland/qa/webdriverio-testing)](https://skillland.io/skills/testland/qa/webdriverio-testing) |
| [chart-render-tests](skills/chart-render-tests/SKILL.md) | Use when a dashboard renders charts that need regression tests, before a chart library upgrade or after a theme change. | [![Skillland score for chart-render-tests](https://skillland.io/badge/testland/qa/chart-render-tests)](https://skillland.io/skills/testland/qa/chart-render-tests) |
| [chromatic-visual-regression-testing](skills/chromatic-visual-regression-testing/SKILL.md) | Use when visual regression tests run on Chromatic Cloud for Storybook, Playwright or Cypress: the chromatic CLI, baselines, TurboSnap, UI Review, CI gating and… | [![Skillland score for chromatic-visual-regression-testing](https://skillland.io/badge/testland/qa/chromatic-visual-regression-testing)](https://skillland.io/skills/testland/qa/chromatic-visual-regression-testing) |
| [percy-visual-regression-testing](skills/percy-visual-regression-testing/SKILL.md) | Use when visual regression tests run on BrowserStack Percy: @percy/cli with the Playwright, Cypress, Selenium or Storybook SDK, percy exec, viewports, masks an… | [![Skillland score for percy-visual-regression-testing](https://skillland.io/badge/testland/qa/percy-visual-regression-testing)](https://skillland.io/skills/testland/qa/percy-visual-regression-testing) |
| [playwright-snapshots](skills/playwright-snapshots/SKILL.md) | Use when a project wants self-hosted visual regression tests in Playwright with no external service: toHaveScreenshot assertions, masks, clips and thresholds,… | [![Skillland score for playwright-snapshots](https://skillland.io/badge/testland/qa/playwright-snapshots)](https://skillland.io/skills/testland/qa/playwright-snapshots) |
| [storybook-visual-regression-testing](skills/storybook-visual-regression-testing/SKILL.md) | Use when a repo already has Storybook and wants a visual test per story: the hosted Chromatic addon, or the self-hosted Storybook test-runner with a postVisit… | [![Skillland score for storybook-visual-regression-testing](https://skillland.io/badge/testland/qa/storybook-visual-regression-testing)](https://skillland.io/skills/testland/qa/storybook-visual-regression-testing) |
| [visual-baseline-conventions](skills/visual-baseline-conventions/SKILL.md) | Use when planning or auditing visual regression coverage: which stories or pages get baselines, which breakpoints, masking vs thresholds, when to add or drop a… | [![Skillland score for visual-baseline-conventions](https://skillland.io/badge/testland/qa/visual-baseline-conventions)](https://skillland.io/skills/testland/qa/visual-baseline-conventions) |
| [visual-baseline-gate](skills/visual-baseline-gate/SKILL.md) | Use when visual diffs are already classified and CI needs one binding go/no-go: blocks on regressions or on intended baseline changes without sign-off from a r… | [![Skillland score for visual-baseline-gate](https://skillland.io/badge/testland/qa/visual-baseline-gate)](https://skillland.io/skills/testland/qa/visual-baseline-gate) |
| [a11y-violation-gate](skills/a11y-violation-gate/SKILL.md) | Use when a project has accessibility debt and a zero-violations gate would block every PR. | [![Skillland score for a11y-violation-gate](https://skillland.io/badge/testland/qa/a11y-violation-gate)](https://skillland.io/skills/testland/qa/a11y-violation-gate) |
| [aria-authoring-patterns](skills/aria-authoring-patterns/SKILL.md) | Use when building or reviewing a custom interactive widget with no native HTML equivalent (combobox, dialog, menu, tabs, tree and more). | [![Skillland score for aria-authoring-patterns](https://skillland.io/badge/testland/qa/aria-authoring-patterns)](https://skillland.io/skills/testland/qa/aria-authoring-patterns) |
| [axe-a11y](skills/axe-a11y/SKILL.md) | Use for any request to check accessibility automatically, including adding a scan to an existing Playwright, Cypress or unit test, or stopping missing labels a… | [![Skillland score for axe-a11y](https://skillland.io/badge/testland/qa/axe-a11y)](https://skillland.io/skills/testland/qa/axe-a11y) |
| [screen-reader-test-author](skills/screen-reader-test-author/SKILL.md) | Use when a feature needs manual screen-reader testing before sign-off: step-by-step scripts for NVDA, JAWS, VoiceOver or TalkBack with keystrokes and expected… | [![Skillland score for screen-reader-test-author](https://skillland.io/badge/testland/qa/screen-reader-test-author)](https://skillland.io/skills/testland/qa/screen-reader-test-author) |
| [wcag-color-contrast](skills/wcag-color-contrast/SKILL.md) | Use for any question about color contrast or whether colors pass WCAG, including quick checks of a few hex values and hard-to-read text: WCAG 2.2 text, large-t… | [![Skillland score for wcag-color-contrast](https://skillland.io/badge/testland/qa/wcag-color-contrast)](https://skillland.io/skills/testland/qa/wcag-color-contrast) |
| [wcag-compliance-reporter](skills/wcag-compliance-reporter/SKILL.md) | Use after an accessibility scan across many pages (pa11y-ci, axe over a sitemap, Lighthouse batch) when the team needs a shareable conformance report. | [![Skillland score for wcag-compliance-reporter](https://skillland.io/badge/testland/qa/wcag-compliance-reporter)](https://skillland.io/skills/testland/qa/wcag-compliance-reporter) |
| [wcag-keyboard-navigation](skills/wcag-keyboard-navigation/SKILL.md) | Use when building or reviewing keyboard-only support or a modal, drawer or popover's focus handling: WCAG 2.2 keyboard access, no keyboard traps, shortcuts, fo… | [![Skillland score for wcag-keyboard-navigation](https://skillland.io/badge/testland/qa/wcag-keyboard-navigation)](https://skillland.io/skills/testland/qa/wcag-keyboard-navigation) |
| [i18n-string-coverage](skills/i18n-string-coverage/SKILL.md) | Use when a product ships in several languages and untranslated text keeps slipping in. | [![Skillland score for i18n-string-coverage](https://skillland.io/badge/testland/qa/i18n-string-coverage)](https://skillland.io/skills/testland/qa/i18n-string-coverage) |
| [locale-format-validator](skills/locale-format-validator/SKILL.md) | Use when a product shows dates, numbers, currencies, times or durations to users in several locales and needs proof each locale formats them correctly (5/4/202… | [![Skillland score for locale-format-validator](https://skillland.io/badge/testland/qa/locale-format-validator)](https://skillland.io/skills/testland/qa/locale-format-validator) |
| [pseudo-localization-runner](skills/pseudo-localization-runner/SKILL.md) | Use when preparing an app for translation, checking localization infrastructure, or when pseudo-localization comes up. | [![Skillland score for pseudo-localization-runner](https://skillland.io/badge/testland/qa/pseudo-localization-runner)](https://skillland.io/skills/testland/qa/pseudo-localization-runner) |
| [rtl-rendering-tester](skills/rtl-rendering-tester/SKILL.md) | Use when an app supports right-to-left languages (Arabic, Hebrew, Persian, Urdu). | [![Skillland score for rtl-rendering-tester](https://skillland.io/badge/testland/qa/rtl-rendering-tester)](https://skillland.io/skills/testland/qa/rtl-rendering-tester) |
| [pdf-accessibility-checker](skills/pdf-accessibility-checker/SKILL.md) | Use when customer-facing PDFs must meet PDF/UA (Section 508, EU accessibility rules, public tenders) and each file must be proven tagged before release. | [![Skillland score for pdf-accessibility-checker](https://skillland.io/badge/testland/qa/pdf-accessibility-checker)](https://skillland.io/skills/testland/qa/pdf-accessibility-checker) |
| [pdf-snapshot-tester](skills/pdf-snapshot-tester/SKILL.md) | Use when generated PDFs (invoices, contracts, regulatory filings) must not shift layout, or a template, font or PDF library is changing. | [![Skillland score for pdf-snapshot-tester](https://skillland.io/badge/testland/qa/pdf-snapshot-tester)](https://skillland.io/skills/testland/qa/pdf-snapshot-tester) |
| [print-stylesheet-tests](skills/print-stylesheet-tests/SKILL.md) | Use when an app has a Print button or print stylesheet that is untested, or printed and PDF copies break in the wrong places. | [![Skillland score for print-stylesheet-tests](https://skillland.io/badge/testland/qa/print-stylesheet-tests)](https://skillland.io/skills/testland/qa/print-stylesheet-tests) |
| [chrome-extension-messaging-tests](skills/chrome-extension-messaging-tests/SKILL.md) | Use when a Chrome extension's messages reach no listener, sendResponse never fires, a port disconnects mid-test, or a web page's access must be proven. | [![Skillland score for chrome-extension-messaging-tests](https://skillland.io/badge/testland/qa/chrome-extension-messaging-tests)](https://skillland.io/skills/testland/qa/chrome-extension-messaging-tests) |
| [playwright-extension-fixtures](skills/playwright-extension-fixtures/SKILL.md) | Use when writing or debugging Playwright tests for a Chromium browser extension: the persistent-context fixture that loads the extension and finds its ID, why… | [![Skillland score for playwright-extension-fixtures](https://skillland.io/badge/testland/qa/playwright-extension-fixtures)](https://skillland.io/skills/testland/qa/playwright-extension-fixtures) |
| [add-to-homescreen-flow-tests](skills/add-to-homescreen-flow-tests/SKILL.md) | Use when a PWA's manifest, icons or install handler change, install conversions drop, or an install test is flaky. | [![Skillland score for add-to-homescreen-flow-tests](https://skillland.io/badge/testland/qa/add-to-homescreen-flow-tests)](https://skillland.io/skills/testland/qa/add-to-homescreen-flow-tests) |
| [offline-fallback-tests](skills/offline-fallback-tests/SKILL.md) | Use when choosing or changing how a PWA route behaves offline, or a 'doesn't work offline' bug needs pinning to a route. | [![Skillland score for offline-fallback-tests](https://skillland.io/badge/testland/qa/offline-fallback-tests)](https://skillland.io/skills/testland/qa/offline-fallback-tests) |
| [service-worker-lifecycle-tests](skills/service-worker-lifecycle-tests/SKILL.md) | Use when a service worker needs lifecycle tests, users are stuck on an old version after deploy, or caching and offline behavior is untested. | [![Skillland score for service-worker-lifecycle-tests](https://skillland.io/badge/testland/qa/service-worker-lifecycle-tests)](https://skillland.io/skills/testland/qa/service-worker-lifecycle-tests) |
| [web-push-tests](skills/web-push-tests/SKILL.md) | Use when a PWA ships browser web push and the subscription lifecycle needs release tests: pushManager.subscribe with VAPID keys, pushsubscriptionchange, push e… | [![Skillland score for web-push-tests](https://skillland.io/badge/testland/qa/web-push-tests)](https://skillland.io/skills/testland/qa/web-push-tests) |
| [workbox-tests](skills/workbox-tests/SKILL.md) | Use when a project uses or is adopting a Workbox service worker and its caching must stay stable across refactors or upgrades: recipe behavior, precache manife… | [![Skillland score for workbox-tests](https://skillland.io/badge/testland/qa/workbox-tests)](https://skillland.io/skills/testland/qa/workbox-tests) |

The Skillland column is each SKILL.md checked against the Agent Skills specification and vendor docs; it grades structure, not whether a skill works.

## Agents

| Agent | What it does |
| --- | --- |
| [automation-harness-bootstrapper](agents/automation-harness-bootstrapper.md) | Use proactively whenever a repo has no UI or E2E test automation yet and needs a framework skeleton: folder layout, base fixtures, a page-object or screenplay… |
| [playwright-codegen-reviewer](agents/playwright-codegen-reviewer.md) | Use proactively whenever a raw Playwright codegen or Cypress Studio recording lands in a PR. |
| [visual-baseline-curator](agents/visual-baseline-curator.md) | Use proactively whenever a project starts visual regression testing or its baseline set needs an audit. |
| [visual-diff-classifier](agents/visual-diff-classifier.md) | Use proactively whenever a Percy, Chromatic or Playwright visual build is about to be accepted. |
| [accessibility-code-critic](agents/accessibility-code-critic.md) | Use proactively whenever a UI component's source (JSX, template, CSS) needs a WCAG 2.2 review, especially custom interactive widgets. |
| [extension-test-author](agents/extension-test-author.md) | Use proactively whenever a browser extension needs a test for its background service worker, content scripts, popup or options page, messaging or storage. |
| [pwa-test-author](agents/pwa-test-author.md) | Use proactively whenever a progressive web app needs a test for its service worker lifecycle, offline fallback, Workbox caching, web push or install prompt. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-web-e2e, qa-visual-regression, qa-accessibility, qa-localization, qa-pdf-print, qa-browser-extension, qa-pwa). Report issues and send changes there. MIT licensed.
