# Testland Web

Testing web front ends: browser end-to-end tests (Playwright, Cypress, Selenium, WebdriverIO), cloud browser grids, visual regression, PDF and print output, and browser extensions.

21 skills and 5 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-web@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland Web.

## Try it

- "Set up Playwright end-to-end tests for our sign-up flow."
- "Add visual regression checks to our component library."
- "Write tests for the messages between our Chrome extension's popup and its background script."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Frontend | testland-essentials + testland-test-review + testland-web + testland-accessibility |
| SDET | testland-essentials + testland-test-review + testland-test-data + testland-web + testland-api + testland-unit-testing |
| Automation engineer | testland-essentials + testland-test-review + testland-web + testland-api + testland-mobile-desktop |

## Skills

| Skill | What it does |
| --- | --- |
| [browser-matrix-strategy-reference](skills/browser-matrix-strategy-reference/SKILL.md) | Use when deciding which browsers, OS versions and devices to test: a three-tier matrix built from traffic data, quarterly re-tier reviews, a published support… |
| [cloud-grid-e2e](skills/cloud-grid-e2e/SKILL.md) | Use when E2E tests must run on real browsers and devices in BrowserStack Automate, Sauce Labs or LambdaTest: credentials, the WebDriver hub URL and vendor capa… |
| [cypress-testing](skills/cypress-testing/SKILL.md) | Use for any question or task about Cypress tests, including quick how-to questions and one pasted test to fix: stubbing API calls with cy.intercept, replacing… |
| [playwright-agents](skills/playwright-agents/SKILL.md) | Use when a coding agent works with Playwright through playwright-cli, Playwright MCP or the planner, generator and healer Test Agents: setting them up, reviewi… |
| [playwright-testing](skills/playwright-testing/SKILL.md) | Use for any question or task about Playwright tests, including quick how-to questions, one login or form test, and one flaky pasted test: role-based locators,… |
| [selenium-grid-4-runner](skills/selenium-grid-4-runner/SKILL.md) | Use when cross-browser tests must run on a self-hosted Selenium Grid 4 for data residency or cost: standalone or hub-and-node, the Docker images, node registra… |
| [selenium-testing](skills/selenium-testing/SKILL.md) | Use for any question or task about Selenium WebDriver tests in Java, Python, C# or other bindings, including quick how-to questions and one pasted test to fix:… |
| [web-e2e-overview](skills/web-e2e-overview/SKILL.md) | Use when a web app has no E2E tests yet, a team is choosing or replacing an E2E framework, or a first browser test must go green. |
| [webdriverio-testing](skills/webdriverio-testing/SKILL.md) | Use for any question or task about WebdriverIO, including converting Selenium code to WDIO and one runner for web and Appium mobile tests: npm init wdio scaffo… |
| [chart-render-tests](skills/chart-render-tests/SKILL.md) | Use when a dashboard renders charts that need regression tests, before a chart library upgrade or after a theme change. |
| [chromatic-visual-regression-testing](skills/chromatic-visual-regression-testing/SKILL.md) | Use when visual regression tests run on Chromatic Cloud for Storybook, Playwright or Cypress: the chromatic CLI, baselines, TurboSnap, UI Review, CI gating and… |
| [percy-visual-regression-testing](skills/percy-visual-regression-testing/SKILL.md) | Use when visual regression tests run on BrowserStack Percy: @percy/cli with the Playwright, Cypress, Selenium or Storybook SDK, percy exec, viewports, masks an… |
| [playwright-snapshots](skills/playwright-snapshots/SKILL.md) | Use when a project wants self-hosted visual regression tests in Playwright with no external service: toHaveScreenshot assertions, masks, clips and thresholds,… |
| [storybook-visual-regression-testing](skills/storybook-visual-regression-testing/SKILL.md) | Use when a repo already has Storybook and wants a visual test per story: the hosted Chromatic addon, or the self-hosted Storybook test-runner with a postVisit… |
| [visual-baseline-conventions](skills/visual-baseline-conventions/SKILL.md) | Use when planning or auditing visual regression coverage: which stories or pages get baselines, which breakpoints, masking vs thresholds, when to add or drop a… |
| [visual-baseline-gate](skills/visual-baseline-gate/SKILL.md) | Use when visual diffs are already classified and CI needs one binding go/no-go: blocks on regressions or on intended baseline changes without sign-off from a r… |
| [chrome-extension-messaging-tests](skills/chrome-extension-messaging-tests/SKILL.md) | Use when a Chrome extension's messages reach no listener, sendResponse never fires, a port disconnects mid-test, or a web page's access must be proven. |
| [playwright-extension-fixtures](skills/playwright-extension-fixtures/SKILL.md) | Use when writing or debugging Playwright tests for a Chromium browser extension: the persistent-context fixture that loads the extension and finds its ID, why… |
| [pdf-accessibility-checker](skills/pdf-accessibility-checker/SKILL.md) | Use when customer-facing PDFs must meet PDF/UA (Section 508, EU accessibility rules, public tenders) and each file must be proven tagged before release. |
| [pdf-snapshot-tester](skills/pdf-snapshot-tester/SKILL.md) | Use when generated PDFs (invoices, contracts, regulatory filings) must not shift layout, or a template, font or PDF library is changing. |
| [print-stylesheet-tests](skills/print-stylesheet-tests/SKILL.md) | Use when an app has a Print button or print stylesheet that is untested, or printed and PDF copies break in the wrong places. |

## Agents

| Agent | What it does |
| --- | --- |
| [automation-harness-bootstrapper](agents/automation-harness-bootstrapper.md) | Use proactively whenever a repo has no UI or E2E test automation yet and needs a framework skeleton: folder layout, base fixtures, a page-object or screenplay… |
| [playwright-codegen-reviewer](agents/playwright-codegen-reviewer.md) | Use proactively whenever a raw Playwright codegen or Cypress Studio recording lands in a PR. |
| [visual-baseline-curator](agents/visual-baseline-curator.md) | Use proactively whenever a project starts visual regression testing or its baseline set needs an audit. |
| [visual-diff-classifier](agents/visual-diff-classifier.md) | Use proactively whenever a Percy, Chromatic or Playwright visual build is about to be accepted. |
| [extension-test-author](agents/extension-test-author.md) | Use proactively whenever a browser extension needs a test for its background service worker, content scripts, popup or options page, messaging or storage. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-web-e2e, qa-visual-regression, qa-browser-extension, qa-pdf-print). Report issues and send changes there. MIT licensed.
