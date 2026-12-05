# Testland Leadership

Quality leadership and planning: QA team management and reporting, test impact analysis, code-quality gates, and shift-left reviews of specs and designs.

13 skills and 3 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-leadership@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland Leadership.

## Try it

- "Write this week's quality status digest for the leadership team."
- "Which tests should run for this change? Use test impact analysis."
- "Review this spec for testability before the team starts building."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Leadership | testland-essentials + testland-leadership + testland-manual-testing |

## Skills

| Skill | What it does | Skillland |
| --- | --- | --- |
| [exec-quality-narrative](skills/exec-quality-narrative/SKILL.md) | Use before a QBR, board update or exec review when quality data exists (digests, KPIs, DORA metrics, escaped defects, OKR grades) but the story does not. | [![Skillland score for exec-quality-narrative](https://skillland.io/badge/testland/qa/exec-quality-narrative)](https://skillland.io/skills/testland/qa/exec-quality-narrative) |
| [qa-hiring-kit](skills/qa-hiring-kit/SKILL.md) | Use when opening a QA, SDET, automation, test lead or quality manager role or running any part of the hiring loop: job description, interview questions, a comp… | [![Skillland score for qa-hiring-kit](https://skillland.io/badge/testland/qa/qa-hiring-kit)](https://skillland.io/skills/testland/qa/qa-hiring-kit) |
| [quality-status-digest](skills/quality-status-digest/SKILL.md) | Use when a weekly quality review, sprint check-in or quarterly portfolio review is due and the numbers already exist in CI, the tracker and the quarantine list. | [![Skillland score for quality-status-digest](https://skillland.io/badge/testland/qa/quality-status-digest)](https://skillland.io/skills/testland/qa/quality-status-digest) |
| [skill-matrix-author](skills/skill-matrix-author/SKILL.md) | Use when a QA manager needs to know what the team can do today versus what its projects demand, before quarterly planning, a training budget decision or openin… | [![Skillland score for skill-matrix-author](https://skillland.io/badge/testland/qa/skill-matrix-author)](https://skillland.io/skills/testland/qa/skill-matrix-author) |
| [regression-suite-selector](skills/regression-suite-selector/SKILL.md) | Use when the regression suite is so large that PR-time CI is the bottleneck. | [![Skillland score for regression-suite-selector](https://skillland.io/badge/testland/qa/regression-suite-selector)](https://skillland.io/skills/testland/qa/regression-suite-selector) |
| [test-removal-criteria](skills/test-removal-criteria/SKILL.md) | Use when a suite has outgrown its value and someone is about to delete tests. | [![Skillland score for test-removal-criteria](https://skillland.io/badge/testland/qa/test-removal-criteria)](https://skillland.io/skills/testland/qa/test-removal-criteria) |
| [knip-dead-code](skills/knip-dead-code/SKILL.md) | Use after a feature or route is deleted and the project still compiles, or when package.json has dependencies nobody can explain. | [![Skillland score for knip-dead-code](https://skillland.io/badge/testland/qa/knip-dead-code)](https://skillland.io/skills/testland/qa/knip-dead-code) |
| [lizard-complexity](skills/lizard-complexity/SKILL.md) | Use for any question or task about measuring or limiting code complexity, including cyclomatic complexity across several languages and functions that have grow… | [![Skillland score for lizard-complexity](https://skillland.io/badge/testland/qa/lizard-complexity)](https://skillland.io/skills/testland/qa/lizard-complexity) |
| [madge-deps](skills/madge-deps/SKILL.md) | Use for any question or task about circular imports or dependency cycles in JavaScript or TypeScript, including an import that is undefined at runtime even tho… | [![Skillland score for madge-deps](https://skillland.io/badge/testland/qa/madge-deps)](https://skillland.io/skills/testland/qa/madge-deps) |
| [sonarqube-maintainability-gate](skills/sonarqube-maintainability-gate/SKILL.md) | Use when a team wants maintainability and technical-debt ratings to gate PRs, or a SonarQube project reports numbers nobody tied to a gate. | [![Skillland score for sonarqube-maintainability-gate](https://skillland.io/badge/testland/qa/sonarqube-maintainability-gate)](https://skillland.io/skills/testland/qa/sonarqube-maintainability-gate) |
| [non-functional-requirement-extractor](skills/non-functional-requirement-extractor/SKILL.md) | Use when a PRD, design doc or product brief must be turned into testable non-functional requirements. | [![Skillland score for non-functional-requirement-extractor](https://skillland.io/badge/testland/qa/non-functional-requirement-extractor)](https://skillland.io/skills/testland/qa/non-functional-requirement-extractor) |
| [spec-testability-heuristics](skills/spec-testability-heuristics/SKILL.md) | Use when a user story, acceptance criterion, PRD section, API contract or PR description is about to go to implementation and someone needs to know which sente… | [![Skillland score for spec-testability-heuristics](https://skillland.io/badge/testland/qa/spec-testability-heuristics)](https://skillland.io/skills/testland/qa/spec-testability-heuristics) |
| [stride-threat-modeling](skills/stride-threat-modeling/SKILL.md) | Use when a design, story or architecture sketch touching login, user data, payments, file uploads or an external integration is about to be built with no threa… | [![Skillland score for stride-threat-modeling](https://skillland.io/badge/testland/qa/stride-threat-modeling)](https://skillland.io/skills/testland/qa/stride-threat-modeling) |

The Skillland column is each SKILL.md checked against the Agent Skills specification and vendor docs; it grades structure, not whether a skill works.

## Agents

| Agent | What it does |
| --- | --- |
| [qa-manager](agents/qa-manager.md) | Use proactively for a weekly quality status digest or when a manager asks where quality stands this sprint. |
| [regression-suite-curator](agents/regression-suite-curator.md) | Use proactively for a quarterly suite review or a test-debt sprint when the regression suite has grown faster than its value. |
| [code-quality-critic](agents/code-quality-critic.md) | Use proactively before merging a refactor PR or releasing a new module, when SonarQube, Qlty, Lizard, Madge or Knip reports need one decision. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-team-management, qa-test-impact-analysis, qa-code-quality, qa-shift-left). Report issues and send changes there. MIT licensed.
