# Testland Test Data and CI

Test data, environments and CI: generated and synthetic test data, boundary and negative inputs, API stubs (MSW, WireMock), Testcontainers and Docker Compose environments, and test jobs for GitHub Actions, GitLab CI and Jenkins.

20 skills and 5 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-test-data@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland Test Data and CI.

## Try it

- "Generate realistic test data for our users table without any real personal data."
- "Set up Testcontainers so our integration tests run against a real Postgres."
- "Add a GitHub Actions job that runs our tests in parallel and keeps the reports."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Starter (any tester) | testland-essentials + testland-test-review + testland-test-data |
| Backend | testland-essentials + testland-test-data + testland-api + testland-backend + testland-distributed |
| SDET | testland-essentials + testland-test-review + testland-test-data + testland-web + testland-api + testland-unit-testing |

## Skills

| Skill | What it does |
| --- | --- |
| [boundary-value-generator](skills/boundary-value-generator/SKILL.md) | Use when writing or extending tests for a function, form field or endpoint with limits (min/max values, string length in characters or bytes, collection size),… |
| [faker-data](skills/faker-data/SKILL.md) | Fixes test data that breaks tests - factory values in a shape the code under test rejects (a phone number that is not E.164), fixtures that only pass when the… |
| [golden-file-conventions](skills/golden-file-conventions/SKILL.md) | Use when snapshot or golden-file tests are noisy or untrusted: snapshots accepted without review, diffs full of timestamps, IDs or PII, baselines that differ p… |
| [malicious-payload-bank](skills/malicious-payload-bank/SKILL.md) | Use when writing negative tests for input validation, fuzz targets or security tests that need real attack strings: SQL injection, XSS, SSRF, path traversal, c… |
| [msw-handlers](skills/msw-handlers/SKILL.md) | Use when JavaScript or TypeScript tests need to mock fetch or XHR calls to an HTTP API, such as replacing hand-rolled fetch mocks or testing loading and error… |
| [negative-test-generator](skills/negative-test-generator/SKILL.md) | Use when code has deliberate error paths but the tests only prove the success case. |
| [pairwise-test-case-generator](skills/pairwise-test-case-generator/SKILL.md) | Use when a function or endpoint takes 3 or more inputs whose combinations matter and the full Cartesian product is too large. |
| [seed-data-curator](skills/seed-data-curator/SKILL.md) | Use when E2E tests need a reproducible seed dataset and the project has none, or the existing seed has drifted. |
| [synthetic-data-toolkit](skills/synthetic-data-toolkit/SKILL.md) | Use whenever someone asks for test factories or a FactoryBot setup, even a quick one: factories with traits and associations (Ruby, Rails), Mimesis bulk data (… |
| [synthetic-pii-generator](skills/synthetic-pii-generator/SKILL.md) | Use when seeding non-production environments, building demo data, or replacing real personal data in copied datasets. |
| [test-data-patterns](skills/test-data-patterns/SKILL.md) | Use for any question or task about how tests build their data, including Object Mother vs Test Data Builder, long constructor calls repeated across tests, and… |
| [wiremock-stubs](skills/wiremock-stubs/SKILL.md) | Use whenever Java/JVM tests call a slow, flaky, rate-limited or paid HTTP API: stub it with WireMock so tests run offline, including faults such as timeouts an… |
| [docker-compose-tests](skills/docker-compose-tests/SKILL.md) | Use when tests need the app plus several real services (database, cache, queue) started together. |
| [feature-flag-test-harness](skills/feature-flag-test-harness/SKILL.md) | Use when a feature behind a flag must be tested both on and off, or several flags interact. |
| [playwright-fixture-builder](skills/playwright-fixture-builder/SKILL.md) | Use for any question or task about sharing setup across Playwright tests, including reusing login, copy-pasted beforeEach blocks, and test users that collide b… |
| [testcontainers](skills/testcontainers/SKILL.md) | Use when integration tests need a real database, message broker or browser (Postgres, Redis, Kafka, Selenium) in a container, or when containerized tests are f… |
| [ci-test-job-conventions](skills/ci-test-job-conventions/SKILL.md) | Use when designing how tests run in CI on any platform (GitHub Actions, GitLab CI, Jenkins, CircleCI): how many shards, which failures are safe to retry, quara… |
| [github-actions-test-jobs](skills/github-actions-test-jobs/SKILL.md) | Use whenever the task is to run tests in GitHub Actions: a test workflow on pull requests, matrix builds across OS and runtime versions, splitting a suite acro… |
| [gitlab-ci-test-jobs](skills/gitlab-ci-test-jobs/SKILL.md) | Use for any question or task about running tests in GitLab CI/CD, including quick ones such as showing test results in a merge request or skipping tests on doc… |
| [jenkinsfile-test-stages](skills/jenkinsfile-test-stages/SKILL.md) | Use for any question or task about running tests in Jenkins, including quick ones such as running tests in parallel or publishing JUnit results when tests fail… |

## Agents

| Agent | What it does |
| --- | --- |
| [golden-file-manager](agents/golden-file-manager.md) | Use proactively for snapshot or golden-file maintenance, such as after a refactor touches many snapshot tests. |
| [test-data-setup-agent](agents/test-data-setup-agent.md) | Use proactively whenever a feature has no test-data strategy and needs one in a single pass. |
| [db-snapshot-restore](agents/db-snapshot-restore.md) | Use proactively whenever integration tests share a database and need per-test isolation faster than drop and migrate. |
| [test-environment-bootstrapper](agents/test-environment-bootstrapper.md) | Use proactively whenever a service has no integration or E2E test environment yet. |
| [ci-pipeline-health-critic](agents/ci-pipeline-health-critic.md) | Use proactively whenever a CI config (GitHub Actions, GitLab CI, Jenkinsfile, CircleCI) is added or changed. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-test-data, qa-test-environment, qa-ci-integration). Report issues and send changes there. MIT licensed.
