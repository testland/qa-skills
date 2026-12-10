# Testland Security

Security testing: SAST (CodeQL, Semgrep, SonarQube), DAST (ZAP), dependency, secret and container scanning, SBOMs and VEX, CVE reachability and triage, and coverage-guided fuzzing.

16 skills and 2 agents, part of [Testland](https://testland.io).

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
- "Write a fuzz target for this parser and run it with coverage guidance."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Security | testland-essentials + testland-security + testland-compliance + testland-auth-payments |

## Skills

| Skill | What it does |
| --- | --- |
| [codeql-queries](skills/codeql-queries/SKILL.md) | Use for any question or task about CodeQL or deep semantic static analysis (SAST) on a GitHub repo, including setting up code scanning and finding injection th… |
| [cve-exploitability-triage](skills/cve-exploitability-triage/SKILL.md) | Use when a dependency, image or SBOM scan returned more CVEs than the team can fix and someone must decide what to fix first. |
| [dependabot-config](skills/dependabot-config/SKILL.md) | Use for any question or task about Dependabot or .github/dependabot.yml, including grouping updates into one PR and taming too many update PRs: required keys,… |
| [dependency-vulnerability-scanning](skills/dependency-vulnerability-scanning/SKILL.md) | Use when a repo needs dependency CVE scanning (SCA) in CI, a team is choosing between native audits (npm audit, pip-audit, cargo audit), OSV-Scanner and Snyk,… |
| [gitleaks-scanning](skills/gitleaks-scanning/SKILL.md) | Use when a team needs open-source secret scanning on commits and in CI, or is adopting it on a repo with existing leaks: gitleaks git, dir and stdin scans, cus… |
| [language-native-sast](skills/language-native-sast/SKILL.md) | Use when a repo needs security linting inside its own toolchain: Bandit for Python, gosec for Go, eslint-plugin-security and no-unsanitized for JavaScript/Type… |
| [multi-tool-finding-triage](skills/multi-tool-finding-triage/SKILL.md) | Use when several security scanners (SAST, DAST, secrets, SCA, container, IaC) produce separate reports and the team needs one BLOCK or PASS. |
| [reachability-analyzer](skills/reachability-analyzer/SKILL.md) | Use whenever npm audit, OSV-Scanner or Snyk reports too many vulnerabilities and only the ones that matter should count. |
| [renovate-config](skills/renovate-config/SKILL.md) | Use when writing or reviewing renovate.json for Mend Renovate on GitHub, GitLab, Bitbucket, Azure DevOps or Gitea: preset extends, schedules, PR limits, vulner… |
| [semgrep-rules](skills/semgrep-rules/SKILL.md) | Use for any question or task about Semgrep, writing a rule that flags a code pattern, or a lighter static analysis (SAST) gate than CodeQL that needs no code d… |
| [sonarqube-rules](skills/sonarqube-rules/SKILL.md) | Use when a team runs SonarQube or SonarCloud for multi-language static analysis and code quality: sonar-scanner and sonar-project.properties, Sonar Way profile… |
| [syft-generation](skills/syft-generation/SKILL.md) | Use for any question or task about SBOMs, including generating one for a container image or folder, adding SBOM generation and vulnerability scanning to a rele… |
| [trivy-image](skills/trivy-image/SKILL.md) | Use for any question or task about scanning a container or Docker image for vulnerabilities, secrets, misconfigurations or licenses, including failing CI only… |
| [vex-author](skills/vex-author/SKILL.md) | Use when a scanner flags a CVE that analysis shows is not exploitable in your product, and a machine-readable assertion is needed instead of deleting the findi… |
| [zap-baseline](skills/zap-baseline/SKILL.md) | Use when a web app needs OWASP ZAP scanning before production: the Docker baseline passive scan as a CI gate, the full active scan for staging, the Ajax spider… |
| [coverage-guided-fuzzing](skills/coverage-guided-fuzzing/SKILL.md) | Use for any question or task about fuzz testing, including adding fuzzing to a Go, Rust, C/C++, Python or Java project, writing a fuzz target for a parser, and… |

## Agents

| Agent | What it does |
| --- | --- |
| [security-finding-triager](agents/security-finding-triager.md) | Use when several security scanners (SAST, DAST, secrets, SCA, container or SBOM, IaC) ran on a PR and it needs one decision. |
| [fuzz-target-author](agents/fuzz-target-author.md) | Use when a function or parser should get its first coverage-guided fuzz target. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

What the commands in these skills contact when you run them: dependency audits (npm audit, pip-audit, cargo audit, OSV-Scanner, Snyk) look up your package names and versions in their advisory databases; Trivy and Grype download their vulnerability databases; Semgrep downloads the rulesets you name from its registry; the EPSS and CISA KEV steps download public data files; sonar-scanner sends the code it analyzes to your SonarQube server; ZAP sends test requests only to the app URL you give it; the CI examples upload SARIF results to your own GitHub repository. No skill or agent reads a credential from your machine or signs anything with your keys: tokens for Snyk, SonarQube and logged-in ZAP scans come from CI secrets you set.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-security-scanning, qa-fuzz-testing). Report issues and send changes there. MIT licensed.
