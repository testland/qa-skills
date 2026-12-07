# Testland Distributed Systems

Testing distributed systems: race conditions, deadlocks and isolation levels, time and timezones, sagas, outbox and event sourcing, serverless functions, and distributed tracing with OpenTelemetry.

18 skills and 5 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-distributed@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland Distributed Systems.

## Try it

- "Write a test that proves this lazy initialisation has no race condition."
- "Write tests for our order saga, including its compensation steps."
- "Test that our scheduling code handles the daylight saving change correctly."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Backend | testland-essentials + testland-test-data + testland-api + testland-backend + testland-distributed |

## Skills

| Skill | What it does |
| --- | --- |
| [async-ordering-tests](skills/async-ordering-tests/SKILL.md) | Test async ordering - event-loop / queue / channel ordering assertions, JS Promise microtask vs macrotask ordering, Python `asyncio.gather` vs `asyncio.wait_fo… |
| [deadlock-detection-harness](skills/deadlock-detection-harness/SKILL.md) | Use when a service that takes two or more locks hangs in production with no error, or before a release when lock order across code paths was never checked. |
| [mvcc-isolation-tests](skills/mvcc-isolation-tests/SKILL.md) | Use when two concurrent database transactions can touch the same rows (balance debits, seat bookings, stock counts), or before changing a default isolation lev… |
| [race-condition-test-author](skills/race-condition-test-author/SKILL.md) | Use when a bug only appears under load on shared in-process state (cache, counter, pool, lazy singleton), or a race needs a regression test before the fix. |
| [dst-transition-reference](skills/dst-transition-reference/SKILL.md) | Use for any question or task about daylight saving time in code or tests, including quick ones: what breaks on DST transition days, naive datetimes plus a dura… |
| [fake-clock-testing](skills/fake-clock-testing/SKILL.md) | Fake clocks / freeze time in tests across every mainstream runtime: freezegun (Python), Jest fake timers + Sinon @sinonjs/fake-timers (JS/TS), timecop (Ruby),… |
| [timezone-test-matrix-builder](skills/timezone-test-matrix-builder/SKILL.md) | Use for any question or task about which time zones, DST dates and leap-year cases to test, including bugs such as dates shown a day early or late for users in… |
| [event-sourcing-tests](skills/event-sourcing-tests/SKILL.md) | Use when an event-sourced aggregate gains or changes an event type, snapshots are added, or a CQRS read model is projected from events. |
| [outbox-pattern-test-author](skills/outbox-pattern-test-author/SKILL.md) | Use when adding or changing a transactional outbox, its relay or poller, or auditing it: tests that the DB write and event insert are atomic, events publish at… |
| [saga-transaction-tests](skills/saga-transaction-tests/SKILL.md) | Use when a business transaction spans two or more services and a mid-sequence failure must be undone, or compensation logic just changed. |
| [aws-sam-local-testing](skills/aws-sam-local-testing/SKILL.md) | Use when AWS Lambda functions with API Gateway need testing locally: sam local invoke with event payloads, start-api for a local API Gateway, start-lambda for… |
| [azure-functions-tests](skills/azure-functions-tests/SKILL.md) | Use when Azure Functions need testing before deploy: running them locally with Core Tools v4 and Azurite, unit tests for .NET isolated, Node v4 and Python v2 h… |
| [cloudflare-workers-miniflare](skills/cloudflare-workers-miniflare/SKILL.md) | Use when Cloudflare Workers code needs tests locally: Miniflare 3 (workerd-backed), wrangler dev, emulated KV, Durable Objects, R2 and D1 bindings, and in-proc… |
| [serverless-integration-test-builder](skills/serverless-integration-test-builder/SKILL.md) | Use when a serverless project (SAM, serverless.yml, Wrangler, Vercel or Netlify functions) has no integration tests yet. |
| [jaeger-trace-tests](skills/jaeger-trace-tests/SKILL.md) | Use when tests must prove a request produces the expected spans across services in a running Jaeger, Zipkin or Grafana Tempo backend. |
| [opentelemetry-trace-assertions](skills/opentelemetry-trace-assertions/SKILL.md) | Use when a service is instrumented with OpenTelemetry and alerts, SLOs or dashboards depend on span names or attributes a refactor could drop. |
| [otel-collector-config-tester](skills/otel-collector-config-tester/SKILL.md) | Use when an OpenTelemetry Collector config changes (a new receiver, processor or exporter) and must be verified before deploy. |
| [trace-spec-author](skills/trace-spec-author/SKILL.md) | Use before instrumenting a new feature, when spans have grown with no agreed shape, or after an incident where debugging stalled on missing attributes. |

## Agents

| Agent | What it does |
| --- | --- |
| [concurrency-critic](agents/concurrency-critic.md) | Use proactively whenever a PR adds or changes concurrent code: threads, goroutines or async/await. |
| [time-handling-critic](agents/time-handling-critic.md) | Use proactively whenever a PR touches dates, times, scheduling, cron, billing or timestamp serialization. |
| [saga-critic](agents/saga-critic.md) | Use proactively whenever a PR adds or changes saga orchestrators, step or compensation handlers, or event-sourcing write paths. |
| [serverless-cold-start-critic](agents/serverless-cold-start-critic.md) | Use proactively whenever a PR adds or changes AWS Lambda, Cloudflare Workers or Vercel Edge functions. |
| [trace-coverage-reviewer](agents/trace-coverage-reviewer.md) | Use proactively after an OpenTelemetry instrumentation PR or before a feature goes to production. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-concurrency, qa-time, qa-saga-cqrs, qa-serverless, qa-distributed-tracing). Report issues and send changes there. MIT licensed.
