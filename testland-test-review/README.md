# Testland Test Review and Reports

Reviewing test code and reporting on test runs: test conventions and test code review, test framework architecture audits, suite health, coverage analysis (JaCoCo, LCOV, coverage.py), JUnit XML and Allure reports, and test run summaries.

17 skills and 6 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-test-review@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland Test Review and Reports.

## Try it

- "Review this test file against our test conventions and list what to fix."
- "Audit our test framework's architecture and list the biggest problems."
- "Summarize this JUnit XML report: what failed, and which failures look related?"

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Starter (any tester) | testland-essentials + testland-test-review + testland-test-data |
| Frontend | testland-essentials + testland-test-review + testland-web + testland-accessibility |
| SDET | testland-essentials + testland-test-review + testland-test-data + testland-web + testland-api + testland-unit-testing |
| Automation engineer | testland-essentials + testland-test-review + testland-web + testland-api + testland-mobile-desktop |
| Leadership | testland-essentials + testland-leadership + testland-test-review + testland-manual-testing |

## Skills

| Skill | What it does |
| --- | --- |
| [object-model-patterns](skills/object-model-patterns/SKILL.md) | Use for any question or task about structuring UI test code, including quick ones such as Page Objects vs Screenplay or refactoring raw selector calls into an… |
| [test-code-conventions](skills/test-code-conventions/SKILL.md) | Pure-reference catalog of test-code conventions: AAA structure (Arrange / Act / Assert), per-test single-responsibility, descriptive naming (`{sut}_{scenario}_… |
| [test-design-scorecard](skills/test-design-scorecard/SKILL.md) | Use for any question or task about giving feedback on someone's tests or measuring a team's test quality over time, such as coaching a junior engineer on one P… |
| [test-framework-architecture-audit](skills/test-framework-architecture-audit/SKILL.md) | Use for any question or task about reviewing a test automation framework's structure, such as before a big refactor or after years of growth without review, wh… |
| [test-framework-blueprint](skills/test-framework-blueprint/SKILL.md) | Use when designing a test automation framework from scratch or re-architecting one that grew organically. |
| [test-isolation-patterns](skills/test-isolation-patterns/SKILL.md) | Pure reference catalog of test-isolation and fixture-lifecycle patterns - the four-phase test pattern (Meszaros), fixture scope (per-test / per-describe / shar… |
| [test-suite-health-audit](skills/test-suite-health-audit/SKILL.md) | Use for any question or task about whether a test suite is healthy, including a verdict from numbers such as test counts, E2E share, flake rates, CI time and l… |
| [allure-reports](skills/allure-reports/SKILL.md) | Use when a team wants richer test reports than JUnit XML: steps, attachments, per-test history, retries and severity or feature labels. |
| [coverage-diff-reporter](skills/coverage-diff-reporter/SKILL.md) | Use when a pull request needs readable coverage feedback rather than one total. |
| [coverage-py-analysis](skills/coverage-py-analysis/SKILL.md) | Use for any question or task about Python code coverage with pytest or unittest, including quick how-to questions, a CI gate on a minimum, and coverage that dr… |
| [currents-integration](skills/currents-integration/SKILL.md) | Use for any question about seeing Playwright flakiness, slowest tests or pass-rate trends across CI runs, or which tool tracks them. |
| [jacoco-analysis](skills/jacoco-analysis/SKILL.md) | Use for any question or task about Java, Kotlin, Scala or Groovy code coverage on Gradle or Maven, including a build that should fail below a minimum or a cove… |
| [junit-xml-analysis](skills/junit-xml-analysis/SKILL.md) | Explains CI test numbers that disagree with what the suite actually did - a 'slowest tests' list dominated by the wrong suite, a release gate or dashboard read… |
| [lcov-analysis](skills/lcov-analysis/SKILL.md) | Use for any question or task about LCOV .info or Cobertura XML coverage files, including reading one or finding which files fail a line gate. |
| [test-coverage-targeter](skills/test-coverage-targeter/SKILL.md) | Use when a team can write only a handful of new tests and must pick which uncovered code matters most, or when some modules lose coverage while the total looks… |
| [test-management-sync](skills/test-management-sync/SKILL.md) | Use when CI test results must flow into TestRail, Xray for Jira or Zephyr Scale without manual copying. |
| [test-run-summary-author](skills/test-run-summary-author/SKILL.md) | Use whenever someone asks to write a test-run summary, release test status or Slack post from test results, even from a few numbers: pass, fail and skip counts… |

## Agents

| Agent | What it does |
| --- | --- |
| [e2e-selector-quality-critic](agents/e2e-selector-quality-critic.md) | Use proactively whenever Playwright, Cypress, Selenium or WebdriverIO tests may rely on brittle selectors. |
| [framework-architecture-auditor](agents/framework-architecture-auditor.md) | Use proactively for a quarterly or pre-refactor review of a whole test framework. |
| [test-code-critic](agents/test-code-critic.md) | Use proactively whenever test files (*.spec.*, *.test.*, tests/) change in a PR. |
| [test-suite-health-auditor](agents/test-suite-health-auditor.md) | Use proactively whenever a team wants an outside read on a whole test suite's health. |
| [daily-test-suite-aggregator](agents/daily-test-suite-aggregator.md) | Use proactively whenever yesterday's test results from several suites (unit, integration, E2E, contract, performance, accessibility) and environments need one… |
| [release-quality-report-agent](agents/release-quality-report-agent.md) | Use proactively whenever a release candidate needs a go or no-go recommendation for a QA manager or head of engineering. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-test-review, qa-test-reporting). Report issues and send changes there. MIT licensed.
