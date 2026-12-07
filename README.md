<img src=".github/banner.png" alt="Testland QA skills: 18 non-overlapping packs for Claude" width="100%">

# Testland QA skills

[![license: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![packs](https://img.shields.io/badge/packs-18-5fbfff.svg)](#packs)
[![skills](https://img.shields.io/badge/skills-326-5fbfff.svg)](#packs)
[![built from testland/qa](https://img.shields.io/badge/built%20from-testland%2Fqa-555.svg)](https://github.com/testland/qa)
[![testland.io](https://img.shields.io/badge/web-testland.io-5fbfff.svg)](https://testland.io/plugins)
[![Cloudback backup status](https://app.cloudback.it/badge/testland/qa-skills)](https://cloudback.it)
[![Skillland score](https://skillland.io/badge/testland/qa)](https://skillland.io/skills/testland/qa)

Skills and agents for software testing and quality engineering, packaged as 18 Claude plugins. Each skill is in exactly one pack, so installing several packs never loads a skill twice.

This repository is generated from [testland/qa](https://github.com/testland/qa) on every release. Please star it there, and see [Contributing](#contributing) to report a problem or change a skill.

## Install

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-essentials@testland-qa-skills
```

## Packs

| Pack | Skills | Agents | What it covers |
| --- | --- | --- | --- |
| [Testland Essentials](testland-essentials/) | 16 | 5 | Core QA workflow for any team: test strategy and risk-based planning, test effort estimates, the test pyramid and smoke suites, definition of done, release readiness, post-mortems, and flaky-test triage. |
| [Testland Test Review and Reports](testland-test-review/) | 17 | 6 | Reviewing test code and reporting on test runs: test conventions and test code review, test framework architecture audits, suite health, coverage analysis (JaCoCo, LCOV, coverage.py), JUnit XML and Allure reports, and test run summaries. |
| [Testland Test Data and CI](testland-test-data/) | 20 | 5 | Test data, environments and CI: generated and synthetic test data, boundary and negative inputs, API stubs (MSW, WireMock), Testcontainers and Docker Compose environments, and test jobs for GitHub Actions, GitLab CI and Jenkins. |
| [Testland Backend](testland-backend/) | 21 | 6 | Testing backend services: async jobs and queues (Kafka, RabbitMQ, SQS, Celery, Sidekiq, BullMQ), idempotency, caches and CDNs, database migrations, and feature flags and A/B experiments. |
| [Testland Distributed Systems](testland-distributed/) | 18 | 5 | Testing distributed systems: race conditions, deadlocks and isolation levels, time and timezones, sagas, outbox and event sourcing, serverless functions, and distributed tracing with OpenTelemetry. |
| [Testland API](testland-api/) | 25 | 5 | Testing APIs: REST API tests and fuzzing, consumer-driven contracts and schema compatibility, GraphQL, gRPC, and real-time protocols (WebSocket, server-sent events, MQTT). |
| [Testland Auth and Payments](testland-auth-payments/) | 14 | 3 | Testing sign-in, payments and notifications: OAuth and OIDC flows, Keycloak, Auth0 and Okta, MFA and sessions, payment gateway sandboxes, Stripe webhooks and billing, and email, SMS, push and webhook delivery. |
| [Testland Security](testland-security/) | 18 | 2 | Security testing: SAST (CodeQL, Semgrep, SonarQube), DAST (ZAP, Nuclei), dependency, secret and container scanning, SBOMs and VEX, CVE reachability and triage, and coverage-guided fuzzing. |
| [Testland Compliance and Privacy](testland-compliance/) | 16 | 2 | Compliance and data protection tests: GDPR, HIPAA, PCI DSS and SOC 2 controls, audit trails, PII detection and masking, synthetic healthcare data, multi-tenant isolation, and infrastructure-as-code policy checks. |
| [Testland Web](testland-web/) | 20 | 5 | Testing web front ends: browser end-to-end tests (Playwright, Cypress, Selenium, WebdriverIO), cloud browser grids, visual regression, PDF and print output, and browser extensions. |
| [Testland Accessibility, i18n and PWA](testland-accessibility/) | 16 | 2 | Accessibility, localization and progressive web app tests: WCAG audits with axe, keyboard and screen-reader tests, color contrast, ARIA patterns, string coverage, pseudo-localization and right-to-left layouts, and service worker, offline and web push tests. |
| [Testland Unit Testing](testland-unit-testing/) | 28 | 4 | Unit and code-level testing: unit tests for JavaScript and TypeScript, Python, JVM, .NET, Go and Rust, mutation testing, property-based testing, BDD, and CLI tool tests. |
| [Testland AI](testland-ai/) | 27 | 7 | Testing AI and data systems: LLM evaluation and red-teaming, ML model tests, search relevance, AI-assisted test generation and review, and data quality checks. |
| [Testland Mobile and Desktop](testland-mobile-desktop/) | 19 | 3 | Testing native apps and devices: iOS and Android, desktop apps (Electron, WinAppDriver, FlaUI, Qt), and embedded and hardware-in-the-loop systems. |
| [Testland Games](testland-games/) | 7 | 1 | Game testing: Unity, Unreal and Godot test frameworks, gameplay recording and replay, multiplayer state coverage, performance profiling, and platform certification checks. |
| [Testland Performance](testland-performance/) | 19 | 1 | Performance, resilience and production checks: load testing, chaos and resilience drills, synthetic monitors, canary validation, and release runbooks. |
| [Testland Manual Testing](testland-manual-testing/) | 14 | 8 | Manual and exploratory testing: test design techniques, exploratory charters and sessions, bug reproduction and reports, defect tracking, and test case management. |
| [Testland Leadership](testland-leadership/) | 11 | 3 | Quality leadership and planning: QA team management and reporting, test impact analysis, code-quality gates, and shift-left reviews of specs and designs. |

## Role recipes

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

## Contributing

This repository is generated from [testland/qa](https://github.com/testland/qa) on every release, so it does not take issues or pull requests, and changes made here are overwritten. All work happens in testland/qa:

- **Report a bug or ask for a skill:** [open an issue in testland/qa](https://github.com/testland/qa/issues/new/choose).
- **Fix or improve a skill or agent:** edit it under `plugins/<plugin>/` in testland/qa and open a pull request there. Each pack's README names the plugins it is built from, and [the contributing guide](https://github.com/testland/qa/blob/main/docs/CONTRIBUTING.md) explains the review every change goes through.
- **Report a security problem:** use [private vulnerability reporting in testland/qa](https://github.com/testland/qa/security/advisories/new), not a public issue.

More at [testland.io](https://testland.io). MIT licensed.
