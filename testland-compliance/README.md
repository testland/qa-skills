# Testland Compliance and Privacy

Compliance and data protection tests: GDPR, HIPAA, PCI DSS and SOC 2 controls, audit trails, PII detection and masking, synthetic healthcare data, multi-tenant isolation, and infrastructure-as-code policy checks.

16 skills and 2 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-compliance@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland Compliance and Privacy.

## Try it

- "Write tests that prove we delete all of a user's data on a GDPR erasure request."
- "Mask the personal data in this database dump before we use it for testing."
- "Write tests proving one tenant can never read another tenant's data."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Security | testland-essentials + testland-security + testland-compliance + testland-auth-payments |

## Skills

| Skill | What it does |
| --- | --- |
| [audit-trail-test-author](skills/audit-trail-test-author/SKILL.md) | Use when audit logs need tests for HIPAA, PCI DSS, SOC 2, GDPR or another framework: the required events (logins, privilege changes, data access, admin actions… |
| [compliance-coverage-scoring](skills/compliance-coverage-scoring/SKILL.md) | Use when a named framework (GDPR, CCPA, SOC 2, HIPAA, PCI DSS, ISO 27001) and existing evidence need a per-criterion readiness score before an audit, assessor… |
| [gdpr-test-patterns](skills/gdpr-test-patterns/SKILL.md) | Use when a product processing EU or California personal data needs GDPR or CCPA/CPRA readiness tests: data subject access, erasure, portability and objection,… |
| [hipaa-test-patterns](skills/hipaa-test-patterns/SKILL.md) | Use when a product handling protected health information (PHI) needs HIPAA Security Rule readiness tests: administrative, physical and technical safeguards (ac… |
| [pci-dss-control-test-author](skills/pci-dss-control-test-author/SKILL.md) | Use whenever tests must prove payment card handling meets PCI DSS v4.0: no stored or logged CVV, full card number (PAN), track data or PIN, card data only over… |
| [soc2-evidence-collector](skills/soc2-evidence-collector/SKILL.md) | Use when preparing for a SOC 2 Type II audit or any audit that needs evidence packages from automated tests: per-criterion artifacts (CC1-CC9 and optional cate… |
| [k-anonymity-verifier](skills/k-anonymity-verifier/SKILL.md) | Use when a masked dataset must be proven to meet a k-anonymity, l-diversity or t-closeness threshold before it reaches a non-production environment. |
| [pii-masking-pipeline-builder](skills/pii-masking-pipeline-builder/SKILL.md) | Use when non-production environments need masked production data. |
| [presidio-pii-detection](skills/presidio-pii-detection/SKILL.md) | Use when existing data (datasets, logs, free text) must be scanned for personal data or redacted: Microsoft Presidio analyzer and anonymizer, built-in recogniz… |
| [synthea-healthcare-data](skills/synthea-healthcare-data/SKILL.md) | Use when testing FHIR servers, EHR integrations, claims processing or other health IT needs realistic patient records with no HIPAA exposure. |
| [cross-tenant-data-leak-tests](skills/cross-tenant-data-leak-tests/SKILL.md) | Use when designing or adding tenant isolation tests to a multi-tenant app, adding a CI leak gate, or investigating a leak. |
| [tenant-onboarding-test-author](skills/tenant-onboarding-test-author/SKILL.md) | Use when a tenant onboarding or offboarding flow is added or changed, or before a compliance review: tests for account creation, isolation from the first API c… |
| [checkov-policy](skills/checkov-policy/SKILL.md) | Use for any question or task about Checkov or scanning infrastructure code (Terraform, CloudFormation, Kubernetes, Helm, ARM, Serverless, CDK) with the broades… |
| [helm-chart-tester](skills/helm-chart-tester/SKILL.md) | Use when a Helm chart's template logic needs unit tests: helm-unittest test files per template with isKind, equal, matchRegex and snapshot assertions, plus hel… |
| [policy-as-code-runner](skills/policy-as-code-runner/SKILL.md) | Use when a team needs custom policies that off-the-shelf scanners don't cover (cost limits, required tags, security baselines) enforced in CI. |
| [trivy-config](skills/trivy-config/SKILL.md) | Use for any question or task about scanning infrastructure code for misconfigurations with one tool, including Kubernetes manifests, Terraform, CloudFormation,… |

## Agents

| Agent | What it does |
| --- | --- |
| [tenant-leak-critic](agents/tenant-leak-critic.md) | Use proactively before merging a PR that touches tenant-bearing code, or when investigating a cross-tenant leak. |
| [terraform-plan-reviewer](agents/terraform-plan-reviewer.md) | Use proactively as a PR gate on any terraform plan. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-compliance, qa-test-data-privacy, qa-multi-tenancy, qa-iac). Report issues and send changes there. MIT licensed.
