# Testland API

Testing APIs and integrations: REST API tests, consumer-driven contracts, GraphQL, gRPC, auth flows (OAuth, OIDC, Keycloak, Auth0, Okta), real-time protocols, email and push notifications, and payment flows.

39 skills and 8 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-api@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland API.

## Try it

- "Write contract tests between our web app and the orders API."
- "Add tests for the OAuth authorization-code flow with PKCE."
- "Test our Stripe webhook handler against retries and duplicate events."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Backend | testland-essentials + testland-api + testland-backend |
| SDET | testland-essentials + testland-web + testland-api + testland-unit-testing |
| Automation engineer | testland-essentials + testland-web + testland-api + testland-mobile-desktop |

## Skills

| Skill | What it does | Skillland |
| --- | --- | --- |
| [api-chaos-runner](skills/api-chaos-runner/SKILL.md) | Use when an existing API test suite should be rerun under network faults to prove retries, timeouts, circuit breakers and fallbacks work. | [![Skillland score for api-chaos-runner](https://skillland.io/badge/testland/qa/api-chaos-runner)](https://skillland.io/skills/testland/qa/api-chaos-runner) |
| [karate-testing](skills/karate-testing/SKILL.md) | Use when a JVM project wants HTTP API tests written as Karate .feature files instead of Java code: the Gherkin-style DSL, match with fuzzy validators, JUnit 5… | [![Skillland score for karate-testing](https://skillland.io/badge/testland/qa/karate-testing)](https://skillland.io/skills/testland/qa/karate-testing) |
| [postman-collections](skills/postman-collections/SKILL.md) | Repairs Postman and Newman runs in CI - a reporter that never writes the HTML file the pipeline expects, a nightly job that fires requests as fast as it can un… | [![Skillland score for postman-collections](https://skillland.io/badge/testland/qa/postman-collections)](https://skillland.io/skills/testland/qa/postman-collections) |
| [restassured-testing](skills/restassured-testing/SKILL.md) | Use whenever Java/JVM API tests need writing or fixing: loose assertions that let an empty 200 pass, slow sequential suites, or hand-rolled HTTP clients. | [![Skillland score for restassured-testing](https://skillland.io/badge/testland/qa/restassured-testing)](https://skillland.io/skills/testland/qa/restassured-testing) |
| [restler-fuzzing](skills/restler-fuzzing/SKILL.md) | Use when a stateful REST API (resources created, read, changed and deleted in sequence) needs fuzzing that finds multi-step bugs stateless fuzzers miss. | [![Skillland score for restler-fuzzing](https://skillland.io/badge/testland/qa/restler-fuzzing)](https://skillland.io/skills/testland/qa/restler-fuzzing) |
| [schemathesis-fuzzing](skills/schemathesis-fuzzing/SKILL.md) | Use for any request to generate API tests from an OpenAPI or GraphQL schema, or to find inputs that make an API return 500 that hand-written tests miss: Schema… | [![Skillland score for schemathesis-fuzzing](https://skillland.io/badge/testland/qa/schemathesis-fuzzing)](https://skillland.io/skills/testland/qa/schemathesis-fuzzing) |
| [contract-compatibility-gate](skills/contract-compatibility-gate/SKILL.md) | Use when a deploy should be blocked by any incompatible API contract across protocols. | [![Skillland score for contract-compatibility-gate](https://skillland.io/badge/testland/qa/contract-compatibility-gate)](https://skillland.io/skills/testland/qa/contract-compatibility-gate) |
| [graphql-schema-regression](skills/graphql-schema-regression/SKILL.md) | Use for any question about whether a GraphQL schema change is safe, including one pasted diff and a field change that broke a client: diffs schemas with graphq… | [![Skillland score for graphql-schema-regression](https://skillland.io/badge/testland/qa/graphql-schema-regression)](https://skillland.io/skills/testland/qa/graphql-schema-regression) |
| [openapi-contract-diff](skills/openapi-contract-diff/SKILL.md) | Use for any question about whether an OpenAPI or Swagger spec change breaks clients, including one pasted diff and a partner integration that broke: removed en… | [![Skillland score for openapi-contract-diff](https://skillland.io/badge/testland/qa/openapi-contract-diff)](https://skillland.io/skills/testland/qa/openapi-contract-diff) |
| [pact-contract-testing](skills/pact-contract-testing/SKILL.md) | Use whenever two services (a frontend and an API, or two microservices) keep breaking each other's API: set up Pact consumer-driven contract tests, publish pac… | [![Skillland score for pact-contract-testing](https://skillland.io/badge/testland/qa/pact-contract-testing)](https://skillland.io/skills/testland/qa/pact-contract-testing) |
| [protobuf-compat-checking](skills/protobuf-compat-checking/SKILL.md) | Use for any question about whether a .proto change is safe for consumers, including one pasted diff (a removed field, a reused field number, a changed type) an… | [![Skillland score for protobuf-compat-checking](https://skillland.io/badge/testland/qa/protobuf-compat-checking)](https://skillland.io/skills/testland/qa/protobuf-compat-checking) |
| [apollo-server-tests](skills/apollo-server-tests/SKILL.md) | Use whenever an Apollo Server v4+ GraphQL service needs tests: in-process executeOperation calls, supertest against an ephemeral port, context injection, respo… | [![Skillland score for apollo-server-tests](https://skillland.io/badge/testland/qa/apollo-server-tests)](https://skillland.io/skills/testland/qa/apollo-server-tests) |
| [graphql-complexity-limit-tester](skills/graphql-complexity-limit-tester/SKILL.md) | Use when a GraphQL API must be hardened or audited against denial of service and schema disclosure. | [![Skillland score for graphql-complexity-limit-tester](https://skillland.io/badge/testland/qa/graphql-complexity-limit-tester)](https://skillland.io/skills/testland/qa/graphql-complexity-limit-tester) |
| [graphql-n-plus-one-remediation](skills/graphql-n-plus-one-remediation/SKILL.md) | Use whenever a GraphQL query fires one database query per item (N+1), a slow-query alert traces to GraphQL, or a PR adds a list resolver: find the fan-out, wri… | [![Skillland score for graphql-n-plus-one-remediation](https://skillland.io/badge/testland/qa/graphql-n-plus-one-remediation)](https://skillland.io/skills/testland/qa/graphql-n-plus-one-remediation) |
| [graphql-subscription-test-author](skills/graphql-subscription-test-author/SKILL.md) | Use when GraphQL subscriptions need tests over graphql-ws (WebSocket) or graphql-sse: subscribing through the async iterator, asserting event shape and order,… | [![Skillland score for graphql-subscription-test-author](https://skillland.io/badge/testland/qa/graphql-subscription-test-author)](https://skillland.io/skills/testland/qa/graphql-subscription-test-author) |
| [graphql-yoga-tests](skills/graphql-yoga-tests/SKILL.md) | Use whenever a GraphQL Yoga or Mercurius server needs tests: in-process yoga.fetch() for queries and mutations, executor-http for subscriptions and streaming,… | [![Skillland score for graphql-yoga-tests](https://skillland.io/badge/testland/qa/graphql-yoga-tests)](https://skillland.io/skills/testland/qa/graphql-yoga-tests) |
| [hasura-tests](skills/hasura-tests/SKILL.md) | Use when a Hasura GraphQL Engine needs tests, especially role-based row permissions: a docker-compose test instance, metadata API setup, x-hasura-role and x-ha… | [![Skillland score for hasura-tests](https://skillland.io/badge/testland/qa/hasura-tests)](https://skillland.io/skills/testland/qa/hasura-tests) |
| [buf-cli-lint-breaking-build](skills/buf-cli-lint-breaking-build/SKILL.md) | Use for any question or task about the buf CLI, including adding buf to a CI workflow and reading a buf breaking or buf lint error: buf build, buf lint (STANDA… | [![Skillland score for buf-cli-lint-breaking-build](https://skillland.io/badge/testland/qa/buf-cli-lint-breaking-build)](https://skillland.io/skills/testland/qa/buf-cli-lint-breaking-build) |
| [ghz-load](skills/ghz-load/SKILL.md) | Use when a gRPC service needs load testing or a latency regression gate: ghz runs with request count, concurrency, rate and duration, JSON, CSV or HTML output,… | [![Skillland score for ghz-load](https://skillland.io/badge/testland/qa/ghz-load)](https://skillland.io/skills/testland/qa/ghz-load) |
| [grpc-mock](skills/grpc-mock/SKILL.md) | Use when gRPC client code needs tests against a controllable fake server, or a gRPC interceptor needs tests: Go bufconn and mockgen, Python pytest-grpc, JVM in… | [![Skillland score for grpc-mock](https://skillland.io/badge/testland/qa/grpc-mock)](https://skillland.io/skills/testland/qa/grpc-mock) |
| [grpc-streaming-test-author](skills/grpc-streaming-test-author/SKILL.md) | Use when a server-streaming, client-streaming or bidirectional gRPC call needs tests, or a suite needs auditing for gaps: ordering, completion, cancellation, d… | [![Skillland score for grpc-streaming-test-author](https://skillland.io/badge/testland/qa/grpc-streaming-test-author)](https://skillland.io/skills/testland/qa/grpc-streaming-test-author) |
| [grpcurl-cli](skills/grpcurl-cli/SKILL.md) | Use for any request to call or inspect a gRPC service from the command line or a script, including one quick call and servers without reflection: grpcurl list… | [![Skillland score for grpcurl-cli](https://skillland.io/badge/testland/qa/grpcurl-cli)](https://skillland.io/skills/testland/qa/grpcurl-cli) |
| [auth0-tests](skills/auth0-tests/SKILL.md) | Use when an app uses Auth0 and needs tests for its tenant config, login flows or Action scripts: per-PR or namespaced tenants, Universal Login, PKCE, client cr… | [![Skillland score for auth0-tests](https://skillland.io/badge/testland/qa/auth0-tests)](https://skillland.io/skills/testland/qa/auth0-tests) |
| [keycloak-tests](skills/keycloak-tests/SKILL.md) | Use whenever an app uses self-hosted Keycloak and needs integration tests: a throwaway Keycloak per test class via Testcontainers, realm JSON imports, OIDC dis… | [![Skillland score for keycloak-tests](https://skillland.io/badge/testland/qa/keycloak-tests)](https://skillland.io/skills/testland/qa/keycloak-tests) |
| [mfa-flow-test-author](skills/mfa-flow-test-author/SKILL.md) | Use when multi-factor login needs automated tests or a new second factor is being added: deterministic TOTP and HOTP codes, SMS or email OTP, WebAuthn passkeys… | [![Skillland score for mfa-flow-test-author](https://skillland.io/badge/testland/qa/mfa-flow-test-author)](https://skillland.io/skills/testland/qa/mfa-flow-test-author) |
| [oauth-flow-test-author](skills/oauth-flow-test-author/SKILL.md) | Use whenever an OAuth 2.0 or OpenID Connect client or resource server needs tests, whatever the identity provider: auth code with PKCE, client credentials, ref… | [![Skillland score for oauth-flow-test-author](https://skillland.io/badge/testland/qa/oauth-flow-test-author)](https://skillland.io/skills/testland/qa/oauth-flow-test-author) |
| [okta-tests](skills/okta-tests/SKILL.md) | Use when an app uses Okta as its identity provider and needs tests for org config, sign-in policies or Identity Engine flows: per-PR or shared orgs, MFA enforc… | [![Skillland score for okta-tests](https://skillland.io/badge/testland/qa/okta-tests)](https://skillland.io/skills/testland/qa/okta-tests) |
| [session-management-test-author](skills/session-management-test-author/SKILL.md) | Use for any question or task about testing sessions, login or logout security in a web app, in any framework, including one login handler and old cookies that… | [![Skillland score for session-management-test-author](https://skillland.io/badge/testland/qa/session-management-test-author)](https://skillland.io/skills/testland/qa/session-management-test-author) |
| [mqtt-tests](skills/mqtt-tests/SKILL.md) | Use when a product speaks MQTT, STOMP or AMQP and its delivery guarantees need broker-backed tests: QoS 0, 1 and 2, retained messages, Last Will, shared subscr… | [![Skillland score for mqtt-tests](https://skillland.io/badge/testland/qa/mqtt-tests)](https://skillland.io/skills/testland/qa/mqtt-tests) |
| [server-sent-events-tests](skills/server-sent-events-tests/SKILL.md) | Use when a feature pushes updates over Server-Sent Events (text/event-stream) and needs tests: EventSource events and errors, the stream format, reconnect with… | [![Skillland score for server-sent-events-tests](https://skillland.io/badge/testland/qa/server-sent-events-tests)](https://skillland.io/skills/testland/qa/server-sent-events-tests) |
| [websocket-tests](skills/websocket-tests/SKILL.md) | Use whenever the task is to test a WebSocket endpoint or real-time server: connect, send and receive messages, ping/pong, close codes, reconnect after the serv… | [![Skillland score for websocket-tests](https://skillland.io/badge/testland/qa/websocket-tests)](https://skillland.io/skills/testland/qa/websocket-tests) |
| [mailpit-testing](skills/mailpit-testing/SKILL.md) | Use for any question or task about testing email your code sends, including one password-reset or signup email and broken links in sent mail: capture messages… | [![Skillland score for mailpit-testing](https://skillland.io/badge/testland/qa/mailpit-testing)](https://skillland.io/skills/testland/qa/mailpit-testing) |
| [push-notification-test-author](skills/push-notification-test-author/SKILL.md) | Use for any question or task about testing push notifications, including iOS and Android pushes and one FCM or APNs sender: Firebase FCM, Apple APNs and Web Pu… | [![Skillland score for push-notification-test-author](https://skillland.io/badge/testland/qa/push-notification-test-author)](https://skillland.io/skills/testland/qa/push-notification-test-author) |
| [sms-test-author](skills/sms-test-author/SKILL.md) | Use for any question or task about testing SMS sending, including one Twilio sender and runs that must not text real phones: Twilio magic numbers and test cred… | [![Skillland score for sms-test-author](https://skillland.io/badge/testland/qa/sms-test-author)](https://skillland.io/skills/testland/qa/sms-test-author) |
| [webhook-delivery-tester](skills/webhook-delivery-tester/SKILL.md) | Use whenever webhooks need tests, on the sending or receiving side: HMAC-SHA256 signatures, retries with backoff and jitter, timestamp replay windows, ordering… | [![Skillland score for webhook-delivery-tester](https://skillland.io/badge/testland/qa/webhook-delivery-tester)](https://skillland.io/skills/testland/qa/webhook-delivery-tester) |
| [payment-flow-test-author](skills/payment-flow-test-author/SKILL.md) | Use when a payment integration needs refund, dispute or payment-webhook tests: a refund matrix (full, partial, over-refund) for Stripe, Adyen, PayPal and Brain… | [![Skillland score for payment-flow-test-author](https://skillland.io/badge/testland/qa/payment-flow-test-author)](https://skillland.io/skills/testland/qa/payment-flow-test-author) |
| [payment-gateway-sandboxes](skills/payment-gateway-sandboxes/SKILL.md) | Use when code integrated with Adyen, PayPal or Braintree needs tests in sandbox mode: test credentials, sandbox URLs, deterministic test card numbers and each… | [![Skillland score for payment-gateway-sandboxes](https://skillland.io/badge/testland/qa/payment-gateway-sandboxes)](https://skillland.io/skills/testland/qa/payment-gateway-sandboxes) |
| [stripe-subscription-billing-test-author](skills/stripe-subscription-billing-test-author/SKILL.md) | Use when Stripe subscriptions or recurring billing need tests: trial to paid, proration on upgrade and downgrade, dunning on failed renewals, cancel and reacti… | [![Skillland score for stripe-subscription-billing-test-author](https://skillland.io/badge/testland/qa/stripe-subscription-billing-test-author)](https://skillland.io/skills/testland/qa/stripe-subscription-billing-test-author) |
| [stripe-test-cards-and-webhooks](skills/stripe-test-cards-and-webhooks/SKILL.md) | Use for any question or task about testing Stripe payments, including one webhook handler and checkout that fails for 3D Secure cards: test-mode keys, test car… | [![Skillland score for stripe-test-cards-and-webhooks](https://skillland.io/badge/testland/qa/stripe-test-cards-and-webhooks)](https://skillland.io/skills/testland/qa/stripe-test-cards-and-webhooks) |

The Skillland column is each SKILL.md checked against the Agent Skills specification and vendor docs; it grades structure, not whether a skill works.

## Agents

| Agent | What it does |
| --- | --- |
| [api-test-author](agents/api-test-author.md) | Use proactively whenever one functional API test should be added to an existing test project. |
| [contract-drift-investigator](agents/contract-drift-investigator.md) | Use proactively whenever a contract test fails or can-i-deploy says no, before opening a fix. |
| [contract-test-scaffolder](agents/contract-test-scaffolder.md) | Use proactively whenever an API (OpenAPI, GraphQL SDL, Protobuf or an existing Pact file) needs its first consumer contract tests or a new operation added to t… |
| [grpc-service-reviewer](agents/grpc-service-reviewer.md) | Use proactively whenever a PR adds or changes a gRPC service (proto, implementation and tests). |
| [token-storage-security-critic](agents/token-storage-security-critic.md) | Use proactively whenever a PR touches auth tokens, cookies, API client setup or refresh logic. |
| [realtime-protocol-reviewer](agents/realtime-protocol-reviewer.md) | Use proactively whenever a PR touches a WebSocket, SSE, MQTT or webhook receiver handler. |
| [notification-delivery-critic](agents/notification-delivery-critic.md) | Use proactively whenever a PR touches an email, SMS, push or outbound-webhook send path. |
| [payment-flow-critic](agents/payment-flow-critic.md) | Use proactively whenever a PR touches payment integration code. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-api-testing, qa-contract-testing, qa-graphql, qa-grpc, qa-auth-flows, qa-realtime-protocols, qa-notifications, qa-payment). Report issues and send changes there. MIT licensed.
