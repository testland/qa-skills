# Testland Manual Testing

Manual and exploratory testing: test design techniques, exploratory charters and sessions, bug reproduction and reports, defect tracking, and test case management.

14 skills and 8 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-manual-testing@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland Manual Testing.

## Try it

- "Write an exploratory testing charter for the new search filters."
- "Turn these notes into a bug report with clear reproduction steps."
- "Design test cases for this form using boundary values and decision tables."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Manual tester | testland-essentials + testland-manual-testing |
| Leadership | testland-essentials + testland-leadership + testland-manual-testing |

## Skills

| Skill | What it does | Skillland |
| --- | --- | --- |
| [bug-bash-facilitator](skills/bug-bash-facilitator/SKILL.md) | Use when a team wants a coordinated bug bash before a release or after a big change instead of an ad-hoc 'everyone test for an hour'. | [![Skillland score for bug-bash-facilitator](https://skillland.io/badge/testland/qa/bug-bash-facilitator)](https://skillland.io/skills/testland/qa/bug-bash-facilitator) |
| [decision-table-test-design](skills/decision-table-test-design/SKILL.md) | Use when a spec's outcome depends on several interacting conditions (pricing, eligibility, discounts, routing rules) and needs manual test cases. | [![Skillland score for decision-table-test-design](https://skillland.io/badge/testland/qa/decision-table-test-design)](https://skillland.io/skills/testland/qa/decision-table-test-design) |
| [exploratory-charter-author](skills/exploratory-charter-author/SKILL.md) | Use when a feature has too many unknowns to script (new feature, risky refactor, bug cluster) and the team needs an exploratory test plan. | [![Skillland score for exploratory-charter-author](https://skillland.io/badge/testland/qa/exploratory-charter-author)](https://skillland.io/skills/testland/qa/exploratory-charter-author) |
| [exploratory-testing](skills/exploratory-testing/SKILL.md) | Plans and runs time-boxed exploratory testing when tester hours are scarce before a release - one tester with two free 45-minute blocks before code freeze, a h… | [![Skillland score for exploratory-testing](https://skillland.io/badge/testland/qa/exploratory-testing)](https://skillland.io/skills/testland/qa/exploratory-testing) |
| [manual-test-script-author](skills/manual-test-script-author/SKILL.md) | Use when a feature can't or shouldn't be fully automated and a human tester needs a script: UAT sign-off, regression baselines, certification, deploy smoke che… | [![Skillland score for manual-test-script-author](https://skillland.io/badge/testland/qa/manual-test-script-author)](https://skillland.io/skills/testland/qa/manual-test-script-author) |
| [state-transition-test-design](skills/state-transition-test-design/SKILL.md) | Derives human-readable manual test cases from stateful behavior: identify states, events, transitions, and guard conditions, draw the state table including inv… | [![Skillland score for state-transition-test-design](https://skillland.io/badge/testland/qa/state-transition-test-design)](https://skillland.io/skills/testland/qa/state-transition-test-design) |
| [bug-report-template](skills/bug-report-template/SKILL.md) | Use for any question or task about bug reports, including what makes a good one, turning an informal complaint or a CI failure (JUnit XML, Allure, pytest or Pl… | [![Skillland score for bug-report-template](https://skillland.io/badge/testland/qa/bug-report-template)](https://skillland.io/skills/testland/qa/bug-report-template) |
| [ci-failure-triage](skills/ci-failure-triage/SKILL.md) | Decides what kind of failure a red CI test is before anyone starts fixing it. | [![Skillland score for ci-failure-triage](https://skillland.io/badge/testland/qa/ci-failure-triage)](https://skillland.io/skills/testland/qa/ci-failure-triage) |
| [defect-escape-taxonomy](skills/defect-escape-taxonomy/SKILL.md) | Use when a defect has been confirmed in production and the team must name which class of gap let it through before deciding what to build. | [![Skillland score for defect-escape-taxonomy](https://skillland.io/badge/testland/qa/defect-escape-taxonomy)](https://skillland.io/skills/testland/qa/defect-escape-taxonomy) |
| [bug-tracker-workflow](skills/bug-tracker-workflow/SKILL.md) | Use for any question or task about a bug tracker workflow in Jira, Linear, GitHub Issues or Azure DevOps, including severity vs priority, filing bugs from fail… | [![Skillland score for bug-tracker-workflow](https://skillland.io/badge/testland/qa/bug-tracker-workflow)](https://skillland.io/skills/testland/qa/bug-tracker-workflow) |
| [confirmation-testing-workflow](skills/confirmation-testing-workflow/SKILL.md) | Procedure for proving that a claimed defect fix actually reached the build under test and actually works. | [![Skillland score for confirmation-testing-workflow](https://skillland.io/badge/testland/qa/confirmation-testing-workflow)](https://skillland.io/skills/testland/qa/confirmation-testing-workflow) |
| [tcm-case-management](skills/tcm-case-management/SKILL.md) | Use for any question or task about managing test cases in TestRail, Xray, Zephyr Scale, Allure TestOps or Qase, including organizing suites, importing cases fr… | [![Skillland score for tcm-case-management](https://skillland.io/badge/testland/qa/tcm-case-management)](https://skillland.io/skills/testland/qa/tcm-case-management) |
| [test-case-anatomy-reference](skills/test-case-anatomy-reference/SKILL.md) | Use when writing a test case template, reviewing a batch of test cases for quality, or migrating cases between tools. | [![Skillland score for test-case-anatomy-reference](https://skillland.io/badge/testland/qa/test-case-anatomy-reference)](https://skillland.io/skills/testland/qa/test-case-anatomy-reference) |
| [traceability-matrix-builder](skills/traceability-matrix-builder/SKILL.md) | Use for any question or task about a traceability matrix or requirements test coverage, including building one from a list of requirements and tests, finding r… | [![Skillland score for traceability-matrix-builder](https://skillland.io/badge/testland/qa/traceability-matrix-builder)](https://skillland.io/skills/testland/qa/traceability-matrix-builder) |

The Skillland column is each SKILL.md checked against the Agent Skills specification and vendor docs; it grades structure, not whether a skill works.

## Agents

| Agent | What it does |
| --- | --- |
| [test-script-quality-critic](agents/test-script-quality-critic.md) | Use proactively whenever manual test scripts (step tables, Gherkin, UAT scripts or checklists) need review before hand-off to testers. |
| [bug-report-from-recording](agents/bug-report-from-recording.md) | Use proactively whenever a Playwright trace.zip, HAR file, console log or screenshots from a failed run must become a bug report. |
| [bug-repro-builder](agents/bug-repro-builder.md) | Use proactively whenever a bug report should become a minimal failing test or a minimal repro repository. |
| [defect-pipeline-runner](agents/defect-pipeline-runner.md) | Use proactively for a weekly defect review of a bug backlog or tracker export. |
| [ci-defect-filer](agents/ci-defect-filer.md) | Use proactively whenever failing CI tests (JUnit XML, Allure JSON, pytest log, Playwright report) must be filed as bugs in Jira, Linear or GitHub Issues withou… |
| [defect-fix-verifier](agents/defect-fix-verifier.md) | Use proactively whenever a developer says a bug is fixed and someone must confirm it. |
| [tcm-migration-agent](agents/tcm-migration-agent.md) | Use proactively whenever test cases must move from one test management tool to another (TestRail, Xray, Zephyr Scale, Allure TestOps, Qase). |
| [test-case-quality-critic](agents/test-case-quality-critic.md) | Use proactively whenever test cases (not test code) need a quality audit, from a TestRail, Xray, Zephyr Scale, Allure TestOps or Qase repository or an export. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-manual-testing, qa-bug-repro, qa-defect-management, qa-test-management). Report issues and send changes there. MIT licensed.
