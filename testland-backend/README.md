# Testland Backend

Testing backend services: async jobs and queues (Kafka, RabbitMQ, SQS, Celery, Sidekiq, BullMQ), idempotency, caches and CDNs, database migrations, and feature flags and A/B experiments.

21 skills and 6 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-backend@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland Backend.

## Try it

- "Check this database migration for locking and data-loss risk before we run it."
- "Our background job runs twice after a retry. Write tests that catch it."
- "Check whether this A/B test result is valid before we ship the winner."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Backend | testland-essentials + testland-test-data + testland-api + testland-backend + testland-distributed |

## Skills

| Skill | What it does |
| --- | --- |
| [bullmq-tests](skills/bullmq-tests/SKILL.md) | Use whenever a Node.js or TypeScript service uses BullMQ and its queues or workers need tests: producers, worker processors, retries, backoff and repeat jobs,… |
| [celery-tests](skills/celery-tests/SKILL.md) | Use whenever Python Celery tasks need unit or integration tests: pytest-celery celery_app and worker fixtures, apply() for synchronous calls, why task_always_e… |
| [cron-job-test-author](skills/cron-job-test-author/SKILL.md) | Use when cron jobs, Kubernetes CronJobs, BullMQ repeat jobs, Sidekiq schedules or any time-based job need tests: cron expression validation, DST and leap-day e… |
| [idempotency-test-author](skills/idempotency-test-author/SKILL.md) | Use whenever the same request or message could be processed twice (at-least-once queues, retries, webhook redelivery, double clicks, mobile retries) and duplic… |
| [kafka-consumer-tests](skills/kafka-consumer-tests/SKILL.md) | Use whenever Kafka producers or consumers need tests, in KafkaJS, kafka-go or Spring Kafka: a real broker via Testcontainers, offset commits, consumer-group re… |
| [rabbitmq-tests](skills/rabbitmq-tests/SKILL.md) | Use whenever RabbitMQ producers or consumers (pika, amqplib, RabbitMQ.Client, spring-amqp) need tests: work queues, pub/sub, routing, topics and RPC, publisher… |
| [sidekiq-tests](skills/sidekiq-tests/SKILL.md) | Use whenever Ruby Sidekiq workers need tests: the fake!, inline! and disable! testing modes, RSpec and Minitest helpers, clearing jobs between tests, and asser… |
| [sqs-tests](skills/sqs-tests/SKILL.md) | Use whenever code that sends or receives AWS SQS messages needs tests: Standard vs FIFO semantics, visibility timeouts, dead-letter queues for poison messages… |
| [cache-key-discriminator-audit](skills/cache-key-discriminator-audit/SKILL.md) | Use whenever a user saw another user's or tenant's data, or a per-user response goes through a shared cache, Redis or a CDN, or a cache key is designed or chan… |
| [cdn-cache-purge-tests](skills/cdn-cache-purge-tests/SKILL.md) | Use when CDN or browser caching needs tests: purges and invalidations on Cloudflare, Fastly (surrogate keys) and CloudFront, end-to-end write, purge and fresh-… |
| [redis-cache-tests](skills/redis-cache-tests/SKILL.md) | Use when Redis is the app's cache and its behavior needs tests, or when choosing a cache invalidation strategy: TTLs, cache-aside write and invalidate, evictio… |
| [varnish-test-vtc-syntax](skills/varnish-test-vtc-syntax/SKILL.md) | Use when a Varnish caching layer or VCL change needs tests: varnishtest VTC files with server, client and varnish blocks, grace and saint modes, PURGE handlers… |
| [atlas-migrations](skills/atlas-migrations/SKILL.md) | Use for any question or task about Atlas or declarative, Terraform-style database schema management, including how it compares with Flyway and Liquibase: Atlas… |
| [flyway-migrations](skills/flyway-migrations/SKILL.md) | Use for any question or task about Flyway, including errors such as a checksum mismatch, a failed validate or an edited old migration: versioned, repeatable an… |
| [liquibase-migrations](skills/liquibase-migrations/SKILL.md) | Use for any question or task about Liquibase, including quick ones such as rolling back a changeset or adding a rollback block: changelogs and changesets in XM… |
| [migration-operation-taxonomy](skills/migration-operation-taxonomy/SKILL.md) | Use for any question about whether a database migration is safe to run in production, including quick ones (is adding a NOT NULL column to a big Postgres table… |
| [ab-test-validity-checklist](skills/ab-test-validity-checklist/SKILL.md) | Use when launching, auditing or governing an A/B test or online experiment design. |
| [experiment-results-interpreter](skills/experiment-results-interpreter/SKILL.md) | Use for any question about reading an A/B test or experiment result, including quick ones: is it significant, should we ship variant B, why a week-one win fade… |
| [experiment-sdk-testing](skills/experiment-sdk-testing/SKILL.md) | Use when code instrumented with Statsig, Optimizely, Split.io (Harness FME), Amplitude Experiment or VWO needs tests. |
| [launchdarkly-testing](skills/launchdarkly-testing/SKILL.md) | Use whenever code that reads LaunchDarkly feature flags needs tests: the TestData source for hermetic tests with no network, file-based fixtures, per-test flag… |
| [openfeature-sdk-testing](skills/openfeature-sdk-testing/SKILL.md) | Use whenever code that reads feature flags through OpenFeature, Unleash, Flagsmith or GrowthBook needs tests: InMemoryProvider for hermetic tests, evaluation d… |

## Agents

| Agent | What it does |
| --- | --- |
| [async-job-health-critic](agents/async-job-health-critic.md) | Use proactively whenever a PR adds or changes queue producers, workers, job definitions or broker config (BullMQ, Celery, Sidekiq, SQS, RabbitMQ). |
| [cache-key-collision-detector](agents/cache-key-collision-detector.md) | Use proactively whenever a PR touches cache.set, cache.get or memoization, or one user sees another user's data. |
| [migration-blast-radius-reviewer](agents/migration-blast-radius-reviewer.md) | Use proactively before merging any database migration PR (Flyway, Liquibase, Atlas, SQLMesh). |
| [flag-coverage-gap-detector](agents/flag-coverage-gap-detector.md) | Use proactively after a feature flag is added or changed. |
| [sample-ratio-mismatch-detector](agents/sample-ratio-mismatch-detector.md) | Use proactively at the end of an A/B test before any ship decision, or when results look surprising. |
| [stale-flag-detector](agents/stale-flag-detector.md) | Use proactively for a monthly or quarterly feature-flag debt audit, or before a major refactor. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-async-jobs, qa-cache-testing, qa-db-migrations, qa-feature-flags). Report issues and send changes there. MIT licensed.
