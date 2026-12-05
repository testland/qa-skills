# Testland Security

Security testing and compliance: SAST, DAST, dependency, secret and SBOM scanning, infrastructure-as-code checks, fuzzing, compliance controls, test-data privacy, and multi-tenant isolation tests.

34 skills and 4 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-security@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland Security.

## Try it

- "Add dependency vulnerability scanning to our CI and tell me which findings matter."
- "Scan this repo's history for leaked secrets and set up a pre-commit check."
- "Write tests proving one tenant can never read another tenant's data."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Security | testland-essentials + testland-security |

## Skills

| Skill | What it does | Skillland |
| --- | --- | --- |
| [codeql-queries](skills/codeql-queries/SKILL.md) | Use for any question or task about CodeQL or deep semantic static analysis (SAST) on a GitHub repo, including setting up code scanning and finding injection th… | [![Skillland score for codeql-queries](https://skillland.io/badge/testland/qa/codeql-queries)](https://skillland.io/skills/testland/qa/codeql-queries) |
| [cve-exploitability-triage](skills/cve-exploitability-triage/SKILL.md) | Use when a dependency, image or SBOM scan returned more CVEs than the team can fix and someone must decide what to fix first. | [![Skillland score for cve-exploitability-triage](https://skillland.io/badge/testland/qa/cve-exploitability-triage)](https://skillland.io/skills/testland/qa/cve-exploitability-triage) |
| [dependabot-config](skills/dependabot-config/SKILL.md) | Use for any question or task about Dependabot or .github/dependabot.yml, including grouping updates into one PR and taming too many update PRs: required keys,… | [![Skillland score for dependabot-config](https://skillland.io/badge/testland/qa/dependabot-config)](https://skillland.io/skills/testland/qa/dependabot-config) |
| [dependency-vulnerability-scanning](skills/dependency-vulnerability-scanning/SKILL.md) | Use when a repo needs dependency CVE scanning (SCA) in CI, a team is choosing between native audits (npm audit, pip-audit, cargo audit), OSV-Scanner and Snyk,… | [![Skillland score for dependency-vulnerability-scanning](https://skillland.io/badge/testland/qa/dependency-vulnerability-scanning)](https://skillland.io/skills/testland/qa/dependency-vulnerability-scanning) |
| [gitleaks-scanning](skills/gitleaks-scanning/SKILL.md) | Use when a team needs open-source secret scanning on commits and in CI, or is adopting it on a repo with existing leaks: gitleaks git, dir and stdin scans, cus… | [![Skillland score for gitleaks-scanning](https://skillland.io/badge/testland/qa/gitleaks-scanning)](https://skillland.io/skills/testland/qa/gitleaks-scanning) |
| [language-native-sast](skills/language-native-sast/SKILL.md) | Use when a repo needs security linting inside its own toolchain: Bandit for Python, gosec for Go, eslint-plugin-security and no-unsanitized for JavaScript/Type… | [![Skillland score for language-native-sast](https://skillland.io/badge/testland/qa/language-native-sast)](https://skillland.io/skills/testland/qa/language-native-sast) |
| [multi-tool-finding-triage](skills/multi-tool-finding-triage/SKILL.md) | Use when several security scanners (SAST, DAST, secrets, SCA, container, IaC) produce separate reports and the team needs one BLOCK or PASS. | [![Skillland score for multi-tool-finding-triage](https://skillland.io/badge/testland/qa/multi-tool-finding-triage)](https://skillland.io/skills/testland/qa/multi-tool-finding-triage) |
| [nuclei-dast](skills/nuclei-dast/SKILL.md) | Use when a team runs ProjectDiscovery Nuclei for template-based web scanning, alongside or beyond ZAP: choosing templates by path, tag or severity, rate limits… | [![Skillland score for nuclei-dast](https://skillland.io/badge/testland/qa/nuclei-dast)](https://skillland.io/skills/testland/qa/nuclei-dast) |
| [reachability-analyzer](skills/reachability-analyzer/SKILL.md) | Use whenever npm audit, OSV-Scanner or Snyk reports too many vulnerabilities and only the ones that matter should count. | [![Skillland score for reachability-analyzer](https://skillland.io/badge/testland/qa/reachability-analyzer)](https://skillland.io/skills/testland/qa/reachability-analyzer) |
| [renovate-config](skills/renovate-config/SKILL.md) | Use when writing or reviewing renovate.json for Mend Renovate on GitHub, GitLab, Bitbucket, Azure DevOps or Gitea: preset extends, schedules, PR limits, vulner… | [![Skillland score for renovate-config](https://skillland.io/badge/testland/qa/renovate-config)](https://skillland.io/skills/testland/qa/renovate-config) |
| [secrets-rotation-runner](skills/secrets-rotation-runner/SKILL.md) | Use for any question or task about a leaked secret, API key or token found in code or git history, including what to do next and whether scrubbing history is e… | [![Skillland score for secrets-rotation-runner](https://skillland.io/badge/testland/qa/secrets-rotation-runner)](https://skillland.io/skills/testland/qa/secrets-rotation-runner) |
| [semgrep-rules](skills/semgrep-rules/SKILL.md) | Use for any question or task about Semgrep, writing a rule that flags a code pattern, or a lighter static analysis (SAST) gate than CodeQL that needs no code d… | [![Skillland score for semgrep-rules](https://skillland.io/badge/testland/qa/semgrep-rules)](https://skillland.io/skills/testland/qa/semgrep-rules) |
| [sonarqube-rules](skills/sonarqube-rules/SKILL.md) | Use when a team runs SonarQube or SonarCloud for multi-language static analysis and code quality: sonar-scanner and sonar-project.properties, Sonar Way profile… | [![Skillland score for sonarqube-rules](https://skillland.io/badge/testland/qa/sonarqube-rules)](https://skillland.io/skills/testland/qa/sonarqube-rules) |
| [syft-generation](skills/syft-generation/SKILL.md) | Use for any question or task about SBOMs, including generating one for a container image or folder, adding SBOM generation and vulnerability scanning to a rele… | [![Skillland score for syft-generation](https://skillland.io/badge/testland/qa/syft-generation)](https://skillland.io/skills/testland/qa/syft-generation) |
| [trivy-image](skills/trivy-image/SKILL.md) | Use for any question or task about scanning a container or Docker image for vulnerabilities, secrets, misconfigurations or licenses, including failing CI only… | [![Skillland score for trivy-image](https://skillland.io/badge/testland/qa/trivy-image)](https://skillland.io/skills/testland/qa/trivy-image) |
| [vex-author](skills/vex-author/SKILL.md) | Use when a scanner flags a CVE that analysis shows is not exploitable in your product, and a machine-readable assertion is needed instead of deleting the findi… | [![Skillland score for vex-author](https://skillland.io/badge/testland/qa/vex-author)](https://skillland.io/skills/testland/qa/vex-author) |
| [zap-baseline](skills/zap-baseline/SKILL.md) | Use when a web app needs OWASP ZAP scanning before production: the Docker baseline passive scan as a CI gate, the full active scan for staging, the Ajax spider… | [![Skillland score for zap-baseline](https://skillland.io/badge/testland/qa/zap-baseline)](https://skillland.io/skills/testland/qa/zap-baseline) |
| [audit-trail-test-author](skills/audit-trail-test-author/SKILL.md) | Use when audit logs need tests for HIPAA, PCI DSS, SOC 2, GDPR or another framework: the required events (logins, privilege changes, data access, admin actions… | [![Skillland score for audit-trail-test-author](https://skillland.io/badge/testland/qa/audit-trail-test-author)](https://skillland.io/skills/testland/qa/audit-trail-test-author) |
| [compliance-coverage-scoring](skills/compliance-coverage-scoring/SKILL.md) | Use when a named framework (GDPR, CCPA, SOC 2, HIPAA, PCI DSS, ISO 27001) and existing evidence need a per-criterion readiness score before an audit, assessor… | [![Skillland score for compliance-coverage-scoring](https://skillland.io/badge/testland/qa/compliance-coverage-scoring)](https://skillland.io/skills/testland/qa/compliance-coverage-scoring) |
| [gdpr-test-patterns](skills/gdpr-test-patterns/SKILL.md) | Use when a product processing EU or California personal data needs GDPR or CCPA/CPRA readiness tests: data subject access, erasure, portability and objection,… | [![Skillland score for gdpr-test-patterns](https://skillland.io/badge/testland/qa/gdpr-test-patterns)](https://skillland.io/skills/testland/qa/gdpr-test-patterns) |
| [hipaa-test-patterns](skills/hipaa-test-patterns/SKILL.md) | Use when a product handling protected health information (PHI) needs HIPAA Security Rule readiness tests: administrative, physical and technical safeguards (ac… | [![Skillland score for hipaa-test-patterns](https://skillland.io/badge/testland/qa/hipaa-test-patterns)](https://skillland.io/skills/testland/qa/hipaa-test-patterns) |
| [pci-dss-control-test-author](skills/pci-dss-control-test-author/SKILL.md) | Use whenever tests must prove payment card handling meets PCI DSS v4.0: no stored or logged CVV, full card number (PAN), track data or PIN, card data only over… | [![Skillland score for pci-dss-control-test-author](https://skillland.io/badge/testland/qa/pci-dss-control-test-author)](https://skillland.io/skills/testland/qa/pci-dss-control-test-author) |
| [soc2-evidence-collector](skills/soc2-evidence-collector/SKILL.md) | Use when preparing for a SOC 2 Type II audit or any audit that needs evidence packages from automated tests: per-criterion artifacts (CC1-CC9 and optional cate… | [![Skillland score for soc2-evidence-collector](https://skillland.io/badge/testland/qa/soc2-evidence-collector)](https://skillland.io/skills/testland/qa/soc2-evidence-collector) |
| [checkov-policy](skills/checkov-policy/SKILL.md) | Use for any question or task about Checkov or scanning infrastructure code (Terraform, CloudFormation, Kubernetes, Helm, ARM, Serverless, CDK) with the broades… | [![Skillland score for checkov-policy](https://skillland.io/badge/testland/qa/checkov-policy)](https://skillland.io/skills/testland/qa/checkov-policy) |
| [helm-chart-tester](skills/helm-chart-tester/SKILL.md) | Use when a Helm chart's template logic needs unit tests: helm-unittest test files per template with isKind, equal, matchRegex and snapshot assertions, plus hel… | [![Skillland score for helm-chart-tester](https://skillland.io/badge/testland/qa/helm-chart-tester)](https://skillland.io/skills/testland/qa/helm-chart-tester) |
| [policy-as-code-runner](skills/policy-as-code-runner/SKILL.md) | Use when a team needs custom policies that off-the-shelf scanners don't cover (cost limits, required tags, security baselines) enforced in CI. | [![Skillland score for policy-as-code-runner](https://skillland.io/badge/testland/qa/policy-as-code-runner)](https://skillland.io/skills/testland/qa/policy-as-code-runner) |
| [trivy-config](skills/trivy-config/SKILL.md) | Use for any question or task about scanning infrastructure code for misconfigurations with one tool, including Kubernetes manifests, Terraform, CloudFormation,… | [![Skillland score for trivy-config](https://skillland.io/badge/testland/qa/trivy-config)](https://skillland.io/skills/testland/qa/trivy-config) |
| [k-anonymity-verifier](skills/k-anonymity-verifier/SKILL.md) | Use when a masked dataset must be proven to meet a k-anonymity, l-diversity or t-closeness threshold before it reaches a non-production environment. | [![Skillland score for k-anonymity-verifier](https://skillland.io/badge/testland/qa/k-anonymity-verifier)](https://skillland.io/skills/testland/qa/k-anonymity-verifier) |
| [pii-masking-pipeline-builder](skills/pii-masking-pipeline-builder/SKILL.md) | Use when non-production environments need masked production data. | [![Skillland score for pii-masking-pipeline-builder](https://skillland.io/badge/testland/qa/pii-masking-pipeline-builder)](https://skillland.io/skills/testland/qa/pii-masking-pipeline-builder) |
| [presidio-pii-detection](skills/presidio-pii-detection/SKILL.md) | Use when existing data (datasets, logs, free text) must be scanned for personal data or redacted: Microsoft Presidio analyzer and anonymizer, built-in recogniz… | [![Skillland score for presidio-pii-detection](https://skillland.io/badge/testland/qa/presidio-pii-detection)](https://skillland.io/skills/testland/qa/presidio-pii-detection) |
| [synthea-healthcare-data](skills/synthea-healthcare-data/SKILL.md) | Use when testing FHIR servers, EHR integrations, claims processing or other health IT needs realistic patient records with no HIPAA exposure. | [![Skillland score for synthea-healthcare-data](https://skillland.io/badge/testland/qa/synthea-healthcare-data)](https://skillland.io/skills/testland/qa/synthea-healthcare-data) |
| [cross-tenant-data-leak-tests](skills/cross-tenant-data-leak-tests/SKILL.md) | Use when designing or adding tenant isolation tests to a multi-tenant app, adding a CI leak gate, or investigating a leak. | [![Skillland score for cross-tenant-data-leak-tests](https://skillland.io/badge/testland/qa/cross-tenant-data-leak-tests)](https://skillland.io/skills/testland/qa/cross-tenant-data-leak-tests) |
| [tenant-onboarding-test-author](skills/tenant-onboarding-test-author/SKILL.md) | Use when a tenant onboarding or offboarding flow is added or changed, or before a compliance review: tests for account creation, isolation from the first API c… | [![Skillland score for tenant-onboarding-test-author](https://skillland.io/badge/testland/qa/tenant-onboarding-test-author)](https://skillland.io/skills/testland/qa/tenant-onboarding-test-author) |
| [coverage-guided-fuzzing](skills/coverage-guided-fuzzing/SKILL.md) | Use for any question or task about fuzz testing, including adding fuzzing to a Go, Rust, C/C++, Python or Java project, writing a fuzz target for a parser, and… | [![Skillland score for coverage-guided-fuzzing](https://skillland.io/badge/testland/qa/coverage-guided-fuzzing)](https://skillland.io/skills/testland/qa/coverage-guided-fuzzing) |

The Skillland column is each SKILL.md checked against the Agent Skills specification and vendor docs; it grades structure, not whether a skill works.

## Agents

| Agent | What it does |
| --- | --- |
| [security-finding-triager](agents/security-finding-triager.md) | Use proactively whenever several security scanners (SAST, DAST, secrets, SCA, container or SBOM, IaC) ran on a PR and it needs one decision. |
| [terraform-plan-reviewer](agents/terraform-plan-reviewer.md) | Use proactively as a PR gate on any terraform plan. |
| [tenant-leak-critic](agents/tenant-leak-critic.md) | Use proactively before merging a PR that touches tenant-bearing code, or when investigating a cross-tenant leak. |
| [fuzz-target-author](agents/fuzz-target-author.md) | Use proactively whenever a function or parser should get its first coverage-guided fuzz target. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-security-scanning, qa-compliance, qa-iac, qa-test-data-privacy, qa-multi-tenancy, qa-fuzz-testing). Report issues and send changes there. MIT licensed.
