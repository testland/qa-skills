# Testland Backend

Testing backend and distributed systems: async jobs and queues, caches, concurrency and race conditions, database migrations, distributed tracing, feature flags and experiments, sagas and CQRS, serverless functions, and time and timezones.

39 skills and 11 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-backend@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland Backend.

## Try it

- "Write a test that proves this lazy initialisation has no race condition."
- "Check this database migration for locking and data-loss risk before we run it."
- "Our background job runs twice after a retry. Write tests that catch it."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Backend | testland-essentials + testland-api + testland-backend |

## Skills

| Skill | What it does | Skillland |
| --- | --- | --- |
| [bullmq-tests](skills/bullmq-tests/SKILL.md) | Use whenever a Node.js or TypeScript service uses BullMQ and its queues or workers need tests: producers, worker processors, retries, backoff and repeat jobs,… | [![Skillland score for bullmq-tests](https://skillland.io/badge/testland/qa/bullmq-tests)](https://skillland.io/skills/testland/qa/bullmq-tests) |
| [celery-tests](skills/celery-tests/SKILL.md) | Use whenever Python Celery tasks need unit or integration tests: pytest-celery celery_app and worker fixtures, apply() for synchronous calls, why task_always_e… | [![Skillland score for celery-tests](https://skillland.io/badge/testland/qa/celery-tests)](https://skillland.io/skills/testland/qa/celery-tests) |
| [cron-job-test-author](skills/cron-job-test-author/SKILL.md) | Use when cron jobs, Kubernetes CronJobs, BullMQ repeat jobs, Sidekiq schedules or any time-based job need tests: cron expression validation, DST and leap-day e… | [![Skillland score for cron-job-test-author](https://skillland.io/badge/testland/qa/cron-job-test-author)](https://skillland.io/skills/testland/qa/cron-job-test-author) |
| [idempotency-test-author](skills/idempotency-test-author/SKILL.md) | Use whenever the same request or message could be processed twice (at-least-once queues, retries, webhook redelivery, double clicks, mobile retries) and duplic… | [![Skillland score for idempotency-test-author](https://skillland.io/badge/testland/qa/idempotency-test-author)](https://skillland.io/skills/testland/qa/idempotency-test-author) |
| [kafka-consumer-tests](skills/kafka-consumer-tests/SKILL.md) | Use whenever Kafka producers or consumers need tests, in KafkaJS, kafka-go or Spring Kafka: a real broker via Testcontainers, offset commits, consumer-group re… | [![Skillland score for kafka-consumer-tests](https://skillland.io/badge/testland/qa/kafka-consumer-tests)](https://skillland.io/skills/testland/qa/kafka-consumer-tests) |
| [rabbitmq-tests](skills/rabbitmq-tests/SKILL.md) | Use whenever RabbitMQ producers or consumers (pika, amqplib, RabbitMQ.Client, spring-amqp) need tests: work queues, pub/sub, routing, topics and RPC, publisher… | [![Skillland score for rabbitmq-tests](https://skillland.io/badge/testland/qa/rabbitmq-tests)](https://skillland.io/skills/testland/qa/rabbitmq-tests) |
| [sidekiq-tests](skills/sidekiq-tests/SKILL.md) | Use whenever Ruby Sidekiq workers need tests: the fake!, inline! and disable! testing modes, RSpec and Minitest helpers, clearing jobs between tests, and asser… | [![Skillland score for sidekiq-tests](https://skillland.io/badge/testland/qa/sidekiq-tests)](https://skillland.io/skills/testland/qa/sidekiq-tests) |
| [sqs-tests](skills/sqs-tests/SKILL.md) | Use whenever code that sends or receives AWS SQS messages needs tests: Standard vs FIFO semantics, visibility timeouts, dead-letter queues for poison messages… | [![Skillland score for sqs-tests](https://skillland.io/badge/testland/qa/sqs-tests)](https://skillland.io/skills/testland/qa/sqs-tests) |
| [cache-key-discriminator-audit](skills/cache-key-discriminator-audit/SKILL.md) | Use whenever a user saw another user's or tenant's data, or a per-user response goes through a shared cache, Redis or a CDN, or a cache key is designed or chan… | [![Skillland score for cache-key-discriminator-audit](https://skillland.io/badge/testland/qa/cache-key-discriminator-audit)](https://skillland.io/skills/testland/qa/cache-key-discriminator-audit) |
| [cdn-cache-purge-tests](skills/cdn-cache-purge-tests/SKILL.md) | Use when CDN or browser caching needs tests: purges and invalidations on Cloudflare, Fastly (surrogate keys) and CloudFront, end-to-end write, purge and fresh-… | [![Skillland score for cdn-cache-purge-tests](https://skillland.io/badge/testland/qa/cdn-cache-purge-tests)](https://skillland.io/skills/testland/qa/cdn-cache-purge-tests) |
| [redis-cache-tests](skills/redis-cache-tests/SKILL.md) | Use when Redis is the app's cache and its behavior needs tests, or when choosing a cache invalidation strategy: TTLs, cache-aside write and invalidate, evictio… | [![Skillland score for redis-cache-tests](https://skillland.io/badge/testland/qa/redis-cache-tests)](https://skillland.io/skills/testland/qa/redis-cache-tests) |
| [varnish-test-vtc-syntax](skills/varnish-test-vtc-syntax/SKILL.md) | Use when a Varnish caching layer or VCL change needs tests: varnishtest VTC files with server, client and varnish blocks, grace and saint modes, PURGE handlers… | [![Skillland score for varnish-test-vtc-syntax](https://skillland.io/badge/testland/qa/varnish-test-vtc-syntax)](https://skillland.io/skills/testland/qa/varnish-test-vtc-syntax) |
| [async-ordering-tests](skills/async-ordering-tests/SKILL.md) | Test async ordering - event-loop / queue / channel ordering assertions, JS Promise microtask vs macrotask ordering, Python `asyncio.gather` vs `asyncio.wait_fo… | [![Skillland score for async-ordering-tests](https://skillland.io/badge/testland/qa/async-ordering-tests)](https://skillland.io/skills/testland/qa/async-ordering-tests) |
| [deadlock-detection-harness](skills/deadlock-detection-harness/SKILL.md) | Use when a service that takes two or more locks hangs in production with no error, or before a release when lock order across code paths was never checked. | [![Skillland score for deadlock-detection-harness](https://skillland.io/badge/testland/qa/deadlock-detection-harness)](https://skillland.io/skills/testland/qa/deadlock-detection-harness) |
| [mvcc-isolation-tests](skills/mvcc-isolation-tests/SKILL.md) | Use when two concurrent database transactions can touch the same rows (balance debits, seat bookings, stock counts), or before changing a default isolation lev… | [![Skillland score for mvcc-isolation-tests](https://skillland.io/badge/testland/qa/mvcc-isolation-tests)](https://skillland.io/skills/testland/qa/mvcc-isolation-tests) |
| [race-condition-test-author](skills/race-condition-test-author/SKILL.md) | Use when a bug only appears under load on shared in-process state (cache, counter, pool, lazy singleton), or a race needs a regression test before the fix. | [![Skillland score for race-condition-test-author](https://skillland.io/badge/testland/qa/race-condition-test-author)](https://skillland.io/skills/testland/qa/race-condition-test-author) |
| [atlas-migrations](skills/atlas-migrations/SKILL.md) | Use for any question or task about Atlas or declarative, Terraform-style database schema management, including how it compares with Flyway and Liquibase: Atlas… | [![Skillland score for atlas-migrations](https://skillland.io/badge/testland/qa/atlas-migrations)](https://skillland.io/skills/testland/qa/atlas-migrations) |
| [flyway-migrations](skills/flyway-migrations/SKILL.md) | Use for any question or task about Flyway, including errors such as a checksum mismatch, a failed validate or an edited old migration: versioned, repeatable an… | [![Skillland score for flyway-migrations](https://skillland.io/badge/testland/qa/flyway-migrations)](https://skillland.io/skills/testland/qa/flyway-migrations) |
| [liquibase-migrations](skills/liquibase-migrations/SKILL.md) | Use for any question or task about Liquibase, including quick ones such as rolling back a changeset or adding a rollback block: changelogs and changesets in XM… | [![Skillland score for liquibase-migrations](https://skillland.io/badge/testland/qa/liquibase-migrations)](https://skillland.io/skills/testland/qa/liquibase-migrations) |
| [migration-operation-taxonomy](skills/migration-operation-taxonomy/SKILL.md) | Use for any question about whether a database migration is safe to run in production, including quick ones (is adding a NOT NULL column to a big Postgres table… | [![Skillland score for migration-operation-taxonomy](https://skillland.io/badge/testland/qa/migration-operation-taxonomy)](https://skillland.io/skills/testland/qa/migration-operation-taxonomy) |
| [jaeger-trace-tests](skills/jaeger-trace-tests/SKILL.md) | Use when tests must prove a request produces the expected spans across services in a running Jaeger, Zipkin or Grafana Tempo backend. | [![Skillland score for jaeger-trace-tests](https://skillland.io/badge/testland/qa/jaeger-trace-tests)](https://skillland.io/skills/testland/qa/jaeger-trace-tests) |
| [opentelemetry-trace-assertions](skills/opentelemetry-trace-assertions/SKILL.md) | Use when a service is instrumented with OpenTelemetry and alerts, SLOs or dashboards depend on span names or attributes a refactor could drop. | [![Skillland score for opentelemetry-trace-assertions](https://skillland.io/badge/testland/qa/opentelemetry-trace-assertions)](https://skillland.io/skills/testland/qa/opentelemetry-trace-assertions) |
| [otel-collector-config-tester](skills/otel-collector-config-tester/SKILL.md) | Use when an OpenTelemetry Collector config changes (a new receiver, processor or exporter) and must be verified before deploy. | [![Skillland score for otel-collector-config-tester](https://skillland.io/badge/testland/qa/otel-collector-config-tester)](https://skillland.io/skills/testland/qa/otel-collector-config-tester) |
| [trace-spec-author](skills/trace-spec-author/SKILL.md) | Use before instrumenting a new feature, when spans have grown with no agreed shape, or after an incident where debugging stalled on missing attributes. | [![Skillland score for trace-spec-author](https://skillland.io/badge/testland/qa/trace-spec-author)](https://skillland.io/skills/testland/qa/trace-spec-author) |
| [ab-test-validity-checklist](skills/ab-test-validity-checklist/SKILL.md) | Use when launching, auditing or governing an A/B test or online experiment design. | [![Skillland score for ab-test-validity-checklist](https://skillland.io/badge/testland/qa/ab-test-validity-checklist)](https://skillland.io/skills/testland/qa/ab-test-validity-checklist) |
| [experiment-results-interpreter](skills/experiment-results-interpreter/SKILL.md) | Use for any question about reading an A/B test or experiment result, including quick ones: is it significant, should we ship variant B, why a week-one win fade… | [![Skillland score for experiment-results-interpreter](https://skillland.io/badge/testland/qa/experiment-results-interpreter)](https://skillland.io/skills/testland/qa/experiment-results-interpreter) |
| [experiment-sdk-testing](skills/experiment-sdk-testing/SKILL.md) | Use when code instrumented with Statsig, Optimizely, Split.io (Harness FME), Amplitude Experiment or VWO needs tests. | [![Skillland score for experiment-sdk-testing](https://skillland.io/badge/testland/qa/experiment-sdk-testing)](https://skillland.io/skills/testland/qa/experiment-sdk-testing) |
| [launchdarkly-testing](skills/launchdarkly-testing/SKILL.md) | Use whenever code that reads LaunchDarkly feature flags needs tests: the TestData source for hermetic tests with no network, file-based fixtures, per-test flag… | [![Skillland score for launchdarkly-testing](https://skillland.io/badge/testland/qa/launchdarkly-testing)](https://skillland.io/skills/testland/qa/launchdarkly-testing) |
| [openfeature-sdk-testing](skills/openfeature-sdk-testing/SKILL.md) | Use whenever code that reads feature flags through OpenFeature, Unleash, Flagsmith or GrowthBook needs tests: InMemoryProvider for hermetic tests, evaluation d… | [![Skillland score for openfeature-sdk-testing](https://skillland.io/badge/testland/qa/openfeature-sdk-testing)](https://skillland.io/skills/testland/qa/openfeature-sdk-testing) |
| [event-sourcing-tests](skills/event-sourcing-tests/SKILL.md) | Use when an event-sourced aggregate gains or changes an event type, snapshots are added, or a CQRS read model is projected from events. | [![Skillland score for event-sourcing-tests](https://skillland.io/badge/testland/qa/event-sourcing-tests)](https://skillland.io/skills/testland/qa/event-sourcing-tests) |
| [outbox-pattern-test-author](skills/outbox-pattern-test-author/SKILL.md) | Use when adding or changing a transactional outbox, its relay or poller, or auditing it: tests that the DB write and event insert are atomic, events publish at… | [![Skillland score for outbox-pattern-test-author](https://skillland.io/badge/testland/qa/outbox-pattern-test-author)](https://skillland.io/skills/testland/qa/outbox-pattern-test-author) |
| [saga-transaction-tests](skills/saga-transaction-tests/SKILL.md) | Use when a business transaction spans two or more services and a mid-sequence failure must be undone, or compensation logic just changed. | [![Skillland score for saga-transaction-tests](https://skillland.io/badge/testland/qa/saga-transaction-tests)](https://skillland.io/skills/testland/qa/saga-transaction-tests) |
| [aws-sam-local-testing](skills/aws-sam-local-testing/SKILL.md) | Use when AWS Lambda functions with API Gateway need testing locally: sam local invoke with event payloads, start-api for a local API Gateway, start-lambda for… | [![Skillland score for aws-sam-local-testing](https://skillland.io/badge/testland/qa/aws-sam-local-testing)](https://skillland.io/skills/testland/qa/aws-sam-local-testing) |
| [azure-functions-tests](skills/azure-functions-tests/SKILL.md) | Use when Azure Functions need testing before deploy: running them locally with Core Tools v4 and Azurite, unit tests for .NET isolated, Node v4 and Python v2 h… | [![Skillland score for azure-functions-tests](https://skillland.io/badge/testland/qa/azure-functions-tests)](https://skillland.io/skills/testland/qa/azure-functions-tests) |
| [cloudflare-workers-miniflare](skills/cloudflare-workers-miniflare/SKILL.md) | Use when Cloudflare Workers code needs tests locally: Miniflare 3 (workerd-backed), wrangler dev, emulated KV, Durable Objects, R2 and D1 bindings, and in-proc… | [![Skillland score for cloudflare-workers-miniflare](https://skillland.io/badge/testland/qa/cloudflare-workers-miniflare)](https://skillland.io/skills/testland/qa/cloudflare-workers-miniflare) |
| [serverless-integration-test-builder](skills/serverless-integration-test-builder/SKILL.md) | Use when a serverless project (SAM, serverless.yml, Wrangler, Vercel or Netlify functions) has no integration tests yet. | [![Skillland score for serverless-integration-test-builder](https://skillland.io/badge/testland/qa/serverless-integration-test-builder)](https://skillland.io/skills/testland/qa/serverless-integration-test-builder) |
| [dst-transition-reference](skills/dst-transition-reference/SKILL.md) | Use for any question or task about daylight saving time in code or tests, including quick ones: what breaks on DST transition days, naive datetimes plus a dura… | [![Skillland score for dst-transition-reference](https://skillland.io/badge/testland/qa/dst-transition-reference)](https://skillland.io/skills/testland/qa/dst-transition-reference) |
| [fake-clock-testing](skills/fake-clock-testing/SKILL.md) | Fake clocks / freeze time in tests across every mainstream runtime: freezegun (Python), Jest fake timers + Sinon @sinonjs/fake-timers (JS/TS), timecop (Ruby),… | [![Skillland score for fake-clock-testing](https://skillland.io/badge/testland/qa/fake-clock-testing)](https://skillland.io/skills/testland/qa/fake-clock-testing) |
| [timezone-test-matrix-builder](skills/timezone-test-matrix-builder/SKILL.md) | Use for any question or task about which time zones, DST dates and leap-year cases to test, including bugs such as dates shown a day early or late for users in… | [![Skillland score for timezone-test-matrix-builder](https://skillland.io/badge/testland/qa/timezone-test-matrix-builder)](https://skillland.io/skills/testland/qa/timezone-test-matrix-builder) |

The Skillland column is each SKILL.md checked against the Agent Skills specification and vendor docs; it grades structure, not whether a skill works.

## Agents

| Agent | What it does |
| --- | --- |
| [async-job-health-critic](agents/async-job-health-critic.md) | Use proactively whenever a PR adds or changes queue producers, workers, job definitions or broker config (BullMQ, Celery, Sidekiq, SQS, RabbitMQ). |
| [cache-key-collision-detector](agents/cache-key-collision-detector.md) | Use proactively whenever a PR touches cache.set, cache.get or memoization, or one user sees another user's data. |
| [concurrency-critic](agents/concurrency-critic.md) | Use proactively whenever a PR adds or changes concurrent code: threads, goroutines or async/await. |
| [migration-blast-radius-reviewer](agents/migration-blast-radius-reviewer.md) | Use proactively before merging any database migration PR (Flyway, Liquibase, Atlas, SQLMesh). |
| [trace-coverage-reviewer](agents/trace-coverage-reviewer.md) | Use proactively after an OpenTelemetry instrumentation PR or before a feature goes to production. |
| [flag-coverage-gap-detector](agents/flag-coverage-gap-detector.md) | Use proactively after a feature flag is added or changed. |
| [sample-ratio-mismatch-detector](agents/sample-ratio-mismatch-detector.md) | Use proactively at the end of an A/B test before any ship decision, or when results look surprising. |
| [stale-flag-detector](agents/stale-flag-detector.md) | Use proactively for a monthly or quarterly feature-flag debt audit, or before a major refactor. |
| [saga-critic](agents/saga-critic.md) | Use proactively whenever a PR adds or changes saga orchestrators, step or compensation handlers, or event-sourcing write paths. |
| [serverless-cold-start-critic](agents/serverless-cold-start-critic.md) | Use proactively whenever a PR adds or changes AWS Lambda, Cloudflare Workers or Vercel Edge functions. |
| [time-handling-critic](agents/time-handling-critic.md) | Use proactively whenever a PR touches dates, times, scheduling, cron, billing or timestamp serialization. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-async-jobs, qa-cache-testing, qa-concurrency, qa-db-migrations, qa-distributed-tracing, qa-feature-flags, qa-saga-cqrs, qa-serverless, qa-time). Report issues and send changes there. MIT licensed.
