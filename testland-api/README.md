# Testland API

Testing APIs: REST API tests and fuzzing, consumer-driven contracts and schema compatibility, GraphQL, gRPC, and real-time protocols (WebSocket, server-sent events, MQTT).

25 skills and 5 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-api@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland API.

## Try it

- "Write contract tests between our web app and the orders API."
- "Find the N+1 queries in our GraphQL resolvers and write tests that catch them."
- "Write tests for our gRPC streaming endpoint."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Backend | testland-essentials + testland-test-data + testland-api + testland-backend + testland-distributed |
| SDET | testland-essentials + testland-test-review + testland-test-data + testland-web + testland-api + testland-unit-testing |
| Automation engineer | testland-essentials + testland-test-review + testland-web + testland-api + testland-mobile-desktop |

## Skills

| Skill | What it does |
| --- | --- |
| [api-chaos-runner](skills/api-chaos-runner/SKILL.md) | Use when an existing API test suite should be rerun under network faults to prove retries, timeouts, circuit breakers and fallbacks work. |
| [karate-testing](skills/karate-testing/SKILL.md) | Use when a JVM project wants HTTP API tests written as Karate .feature files instead of Java code: the Gherkin-style DSL, match with fuzzy validators, JUnit 5… |
| [postman-collections](skills/postman-collections/SKILL.md) | Repairs Postman and Newman runs in CI - a reporter that never writes the HTML file the pipeline expects, a nightly job that fires requests as fast as it can un… |
| [restassured-testing](skills/restassured-testing/SKILL.md) | Use whenever Java/JVM API tests need writing or fixing: loose assertions that let an empty 200 pass, slow sequential suites, or hand-rolled HTTP clients. |
| [restler-fuzzing](skills/restler-fuzzing/SKILL.md) | Use when a stateful REST API (resources created, read, changed and deleted in sequence) needs fuzzing that finds multi-step bugs stateless fuzzers miss. |
| [schemathesis-fuzzing](skills/schemathesis-fuzzing/SKILL.md) | Use for any request to generate API tests from an OpenAPI or GraphQL schema, or to find inputs that make an API return 500 that hand-written tests miss: Schema… |
| [contract-compatibility-gate](skills/contract-compatibility-gate/SKILL.md) | Use when a deploy should be blocked by any incompatible API contract across protocols. |
| [graphql-schema-regression](skills/graphql-schema-regression/SKILL.md) | Use for any question about whether a GraphQL schema change is safe, including one pasted diff and a field change that broke a client: diffs schemas with graphq… |
| [openapi-contract-diff](skills/openapi-contract-diff/SKILL.md) | Use for any question about whether an OpenAPI or Swagger spec change breaks clients, including one pasted diff and a partner integration that broke: removed en… |
| [pact-contract-testing](skills/pact-contract-testing/SKILL.md) | Use whenever two services (a frontend and an API, or two microservices) keep breaking each other's API: set up Pact consumer-driven contract tests, publish pac… |
| [protobuf-compat-checking](skills/protobuf-compat-checking/SKILL.md) | Use for any question about whether a .proto change is safe for consumers, including one pasted diff (a removed field, a reused field number, a changed type) an… |
| [apollo-server-tests](skills/apollo-server-tests/SKILL.md) | Use whenever an Apollo Server v4+ GraphQL service needs tests: in-process executeOperation calls, supertest against an ephemeral port, context injection, respo… |
| [graphql-complexity-limit-tester](skills/graphql-complexity-limit-tester/SKILL.md) | Use when a GraphQL API must be hardened or audited against denial of service and schema disclosure. |
| [graphql-n-plus-one-remediation](skills/graphql-n-plus-one-remediation/SKILL.md) | Use whenever a GraphQL query fires one database query per item (N+1), a slow-query alert traces to GraphQL, or a PR adds a list resolver: find the fan-out, wri… |
| [graphql-subscription-test-author](skills/graphql-subscription-test-author/SKILL.md) | Use when GraphQL subscriptions need tests over graphql-ws (WebSocket) or graphql-sse: subscribing through the async iterator, asserting event shape and order,… |
| [graphql-yoga-tests](skills/graphql-yoga-tests/SKILL.md) | Use whenever a GraphQL Yoga or Mercurius server needs tests: in-process yoga.fetch() for queries and mutations, executor-http for subscriptions and streaming,… |
| [hasura-tests](skills/hasura-tests/SKILL.md) | Use when a Hasura GraphQL Engine needs tests, especially role-based row permissions: a docker-compose test instance, metadata API setup, x-hasura-role and x-ha… |
| [buf-cli-lint-breaking-build](skills/buf-cli-lint-breaking-build/SKILL.md) | Use for any question or task about the buf CLI, including adding buf to a CI workflow and reading a buf breaking or buf lint error: buf build, buf lint (STANDA… |
| [ghz-load](skills/ghz-load/SKILL.md) | Use when a gRPC service needs load testing or a latency regression gate: ghz runs with request count, concurrency, rate and duration, JSON, CSV or HTML output,… |
| [grpc-mock](skills/grpc-mock/SKILL.md) | Use when gRPC client code needs tests against a controllable fake server, or a gRPC interceptor needs tests: Go bufconn and mockgen, Python pytest-grpc, JVM in… |
| [grpc-streaming-test-author](skills/grpc-streaming-test-author/SKILL.md) | Use when a server-streaming, client-streaming or bidirectional gRPC call needs tests, or a suite needs auditing for gaps: ordering, completion, cancellation, d… |
| [grpcurl-cli](skills/grpcurl-cli/SKILL.md) | Use for any request to call or inspect a gRPC service from the command line or a script, including one quick call and servers without reflection: grpcurl list… |
| [mqtt-tests](skills/mqtt-tests/SKILL.md) | Use when a product speaks MQTT, STOMP or AMQP and its delivery guarantees need broker-backed tests: QoS 0, 1 and 2, retained messages, Last Will, shared subscr… |
| [server-sent-events-tests](skills/server-sent-events-tests/SKILL.md) | Use when a feature pushes updates over Server-Sent Events (text/event-stream) and needs tests: EventSource events and errors, the stream format, reconnect with… |
| [websocket-tests](skills/websocket-tests/SKILL.md) | Use whenever the task is to test a WebSocket endpoint or real-time server: connect, send and receive messages, ping/pong, close codes, reconnect after the serv… |

## Agents

| Agent | What it does |
| --- | --- |
| [api-test-author](agents/api-test-author.md) | Use proactively whenever one functional API test should be added to an existing test project. |
| [contract-drift-investigator](agents/contract-drift-investigator.md) | Use proactively whenever a contract test fails or can-i-deploy says no, before opening a fix. |
| [contract-test-scaffolder](agents/contract-test-scaffolder.md) | Use proactively whenever an API (OpenAPI, GraphQL SDL, Protobuf or an existing Pact file) needs its first consumer contract tests or a new operation added to t… |
| [grpc-service-reviewer](agents/grpc-service-reviewer.md) | Use proactively whenever a PR adds or changes a gRPC service (proto, implementation and tests). |
| [realtime-protocol-reviewer](agents/realtime-protocol-reviewer.md) | Use proactively whenever a PR touches a WebSocket, SSE, MQTT or webhook receiver handler. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-api-testing, qa-contract-testing, qa-graphql, qa-grpc, qa-realtime-protocols). Report issues and send changes there. MIT licensed.
