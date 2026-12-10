# Testland Auth and Payments

Testing sign-in, payments and notifications: OAuth and OIDC flows, Keycloak, MFA and sessions, payment flows and webhook signatures, and email, push and webhook delivery.

8 skills and 3 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-auth-payments@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland Auth and Payments.

## Try it

- "Add tests for the OAuth authorization-code flow with PKCE."
- "Test our Stripe webhook handler against retries and duplicate events."
- "Check that our password-reset email is sent and its link works."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Security | testland-essentials + testland-security + testland-compliance + testland-auth-payments |

## Skills

| Skill | What it does |
| --- | --- |
| [keycloak-tests](skills/keycloak-tests/SKILL.md) | Use whenever an app uses self-hosted Keycloak and needs integration tests: a throwaway Keycloak per test class via Testcontainers, realm JSON imports, OIDC dis… |
| [mfa-flow-test-author](skills/mfa-flow-test-author/SKILL.md) | Use when multi-factor login needs automated tests or a new second factor is being added: deterministic TOTP and HOTP codes, SMS or email OTP, WebAuthn passkeys… |
| [oauth-flow-test-author](skills/oauth-flow-test-author/SKILL.md) | Use whenever an OAuth 2.0 or OpenID Connect client or resource server needs tests, whatever the identity provider: auth code with PKCE, client credentials, ref… |
| [session-management-test-author](skills/session-management-test-author/SKILL.md) | Use for any question or task about testing sessions, login or logout security in a web app, in any framework, including one login handler and old cookies that… |
| [payment-flow-test-author](skills/payment-flow-test-author/SKILL.md) | Use when a payment integration needs refund, dispute or payment-webhook tests: a refund matrix (full, partial, over-refund) for Stripe, Adyen, PayPal and Brain… |
| [mailpit-testing](skills/mailpit-testing/SKILL.md) | Use for any question or task about testing email your code sends, including one password-reset or signup email and broken links in sent mail: capture messages… |
| [push-notification-test-author](skills/push-notification-test-author/SKILL.md) | Use for any question or task about testing push notifications, including iOS and Android pushes and one FCM or APNs sender: Firebase FCM, Apple APNs and Web Pu… |
| [webhook-delivery-tester](skills/webhook-delivery-tester/SKILL.md) | Use whenever webhooks need tests, on the sending or receiving side: HMAC-SHA256 signatures, retries with backoff and jitter, timestamp replay windows, ordering… |

## Agents

| Agent | What it does |
| --- | --- |
| [token-storage-security-critic](agents/token-storage-security-critic.md) | Use proactively whenever a PR touches auth tokens, cookies, API client setup or refresh logic. |
| [payment-flow-critic](agents/payment-flow-critic.md) | Use proactively whenever a PR touches payment integration code. |
| [notification-delivery-critic](agents/notification-delivery-critic.md) | Use proactively whenever a PR touches an email, SMS, push or outbound-webhook send path. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-auth-flows, qa-payment, qa-notifications). Report issues and send changes there. MIT licensed.
