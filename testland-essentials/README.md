# Testland Essentials

Core QA workflow for any team: test strategy and risk-based planning, test effort estimates, the test pyramid and smoke suites, definition of done, release readiness, post-mortems, and flaky-test triage.

16 skills and 4 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-essentials@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland Essentials.

## Try it

- "This test fails one run in ten on CI. Find the cause and propose a fix."
- "Write a risk-based test plan for the checkout redesign."
- "Write a definition of done for our team's user stories."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Starter (any tester) | testland-essentials + testland-test-review + testland-test-data |
| Frontend | testland-essentials + testland-test-review + testland-web + testland-accessibility |
| Backend | testland-essentials + testland-test-data + testland-api + testland-backend + testland-distributed |
| SDET | testland-essentials + testland-test-review + testland-test-data + testland-web + testland-api + testland-unit-testing |
| Automation engineer | testland-essentials + testland-test-review + testland-web + testland-api + testland-mobile-desktop |
| Mobile and desktop | testland-essentials + testland-mobile-desktop |
| Games | testland-essentials + testland-games |
| Performance | testland-essentials + testland-performance |
| Security | testland-essentials + testland-security + testland-compliance + testland-auth-payments |
| AI and ML | testland-essentials + testland-ai |
| Manual tester | testland-essentials + testland-manual-testing |
| Leadership | testland-essentials + testland-leadership + testland-test-review + testland-manual-testing |

## Skills

| Skill | What it does |
| --- | --- |
| [attack-surface-test-checklist](skills/attack-surface-test-checklist/SKILL.md) | Use when a pull request, release branch or feature is about to be security tested and needs a targeted test list. |
| [definition-of-done](skills/definition-of-done/SKILL.md) | Use for any question or task about a Definition of Done, including what one should include, checking a PR or story against it, and stories marked done that bou… |
| [e2e-suite-budget](skills/e2e-suite-budget/SKILL.md) | Use when CI is slow or dominated by end-to-end tests, flaky failures are rising, or for a quarterly suite review. |
| [framework-choice-advisor](skills/framework-choice-advisor/SKILL.md) | Use for any question about which test automation framework or QA tool to pick, including quick ones such as Playwright or Cypress for a new app, or a stack for… |
| [post-mortem-author](skills/post-mortem-author/SKILL.md) | Use for any question or task about incident post-mortems or incident reviews, including how to write a blameless one or reviews that keep turning into blame: a… |
| [risk-matrix](skills/risk-matrix/SKILL.md) | Use for any question or task about risk-based testing or deciding what to test first when there is no time to test everything: a risk matrix or register with l… |
| [smoke-suite-gate](skills/smoke-suite-gate/SKILL.md) | Use when a team needs a fast per-deploy gate: a smoke suite of 5-15 critical journeys (login, checkout, payment, main read path) that runs in under 5 minutes a… |
| [test-case-from-live-feature](skills/test-case-from-live-feature/SKILL.md) | Use when a feature has no story, acceptance criteria or docs, only a running app, recording, screenshot or verbal brief, and it needs test cases. |
| [test-case-ideation-from-story](skills/test-case-ideation-from-story/SKILL.md) | Use for any question or task about turning a user story, ticket or spec into test cases, including one-line stories whose gaps QA finds only after coding. |
| [test-effort-estimation](skills/test-effort-estimation/SKILL.md) | Use when an epic or release is split into testable areas and someone must commit test capacity. |
| [test-pyramid-balancer](skills/test-pyramid-balancer/SKILL.md) | Use for any question or task about the balance of unit, integration and E2E tests, including a healthy ratio, a suite that is mostly UI tests, or slow CI cause… |
| [test-strategy-author](skills/test-strategy-author/SKILL.md) | Use for any question or task about a test strategy or master test plan, including what one contains or teams that test inconsistently so nobody knows what was… |
| [flake-axis-bisection](skills/flake-axis-bisection/SKILL.md) | Use when one test is known to fail intermittently and reading its code has not explained why. |
| [flake-dashboard-author](skills/flake-dashboard-author/SKILL.md) | Use for any question or task about tracking flaky-test rates or test reliability over time, including a weekly or monthly test-health report for management: a… |
| [flake-pattern-reference](skills/flake-pattern-reference/SKILL.md) | Use when a test fails only some of the time and a re-run goes green: only in CI and never on a laptop, only at night or in another time zone, only when test fi… |
| [flaky-test-quarantine](skills/flaky-test-quarantine/SKILL.md) | Builds a quarantine workflow for flaky tests - marks the test with the framework's skip/fixme/retry annotation, records the failure-rate observation and a bise… |

## Agents

| Agent | What it does |
| --- | --- |
| [quality-coach](agents/quality-coach.md) | Use proactively during PR review or before a story is marked done. |
| [release-readiness-checker](agents/release-readiness-checker.md) | Use proactively whenever someone asks if all release conditions are met before a release starts. |
| [e2e-flake-bisector](agents/e2e-flake-bisector.md) | Use proactively whenever an end-to-end test is flaky and the trigger is unknown. |
| [regression-bisector](agents/regression-bisector.md) | Use proactively whenever a test that used to pass now fails every time on trunk, or a k6 or Lighthouse run shows a performance regression with no known cause. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

What the commands in these skills contact when you run them: the release-readiness and quality-coach agents run read-only `gh` commands (`gh issue list`, `gh pr view`, `gh run list`) that use your own GitHub CLI login to read your repository's issues, pull requests and CI runs; the bisector agents run your project's own test commands (Playwright, Jest, Cypress, k6, Lighthouse CI), which reach only the URLs your tests and configs name; the quarantine report example opens issues in your own repository with the workflow's built-in token. Dashboards in Grafana or Datadog are set up by you in their own UI. No skill or agent signs in to a vendor account or reads a credential from your machine.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-process, qa-flake-triage). Report issues and send changes there. MIT licensed.
