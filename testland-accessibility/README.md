# Testland Accessibility, i18n and PWA

Accessibility, localization and progressive web app tests: WCAG audits with axe, keyboard and screen-reader tests, color contrast, ARIA patterns, string coverage, pseudo-localization and right-to-left layouts, and service worker, offline and web push tests.

16 skills and 2 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-accessibility@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland Accessibility, i18n and PWA.

## Try it

- "Audit this page for WCAG 2.2 accessibility issues and write tests for them."
- "Check our German and Arabic builds for missing strings and broken layouts."
- "Test that our app still works offline after the service worker installs."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Frontend | testland-essentials + testland-test-review + testland-web + testland-accessibility |

## Skills

| Skill | What it does |
| --- | --- |
| [a11y-violation-gate](skills/a11y-violation-gate/SKILL.md) | Use when a project has accessibility debt and a zero-violations gate would block every PR. |
| [aria-authoring-patterns](skills/aria-authoring-patterns/SKILL.md) | Use when building or reviewing a custom interactive widget with no native HTML equivalent (combobox, dialog, menu, tabs, tree and more). |
| [axe-a11y](skills/axe-a11y/SKILL.md) | Use for any request to check accessibility automatically, including adding a scan to an existing Playwright, Cypress or unit test, or stopping missing labels a… |
| [screen-reader-test-author](skills/screen-reader-test-author/SKILL.md) | Use when a feature needs manual screen-reader testing before sign-off: step-by-step scripts for NVDA, JAWS, VoiceOver or TalkBack with keystrokes and expected… |
| [wcag-color-contrast](skills/wcag-color-contrast/SKILL.md) | Use for any question about color contrast or whether colors pass WCAG, including quick checks of a few hex values and hard-to-read text: WCAG 2.2 text, large-t… |
| [wcag-compliance-reporter](skills/wcag-compliance-reporter/SKILL.md) | Use after an accessibility scan across many pages (pa11y-ci, axe over a sitemap, Lighthouse batch) when the team needs a shareable conformance report. |
| [wcag-keyboard-navigation](skills/wcag-keyboard-navigation/SKILL.md) | Use when building or reviewing keyboard-only support or a modal, drawer or popover's focus handling: WCAG 2.2 keyboard access, no keyboard traps, shortcuts, fo… |
| [i18n-string-coverage](skills/i18n-string-coverage/SKILL.md) | Use when a product ships in several languages and untranslated text keeps slipping in. |
| [locale-format-validator](skills/locale-format-validator/SKILL.md) | Use when a product shows dates, numbers, currencies, times or durations to users in several locales and needs proof each locale formats them correctly (5/4/202… |
| [pseudo-localization-runner](skills/pseudo-localization-runner/SKILL.md) | Use when preparing an app for translation, checking localization infrastructure, or when pseudo-localization comes up. |
| [rtl-rendering-tester](skills/rtl-rendering-tester/SKILL.md) | Use when an app supports right-to-left languages (Arabic, Hebrew, Persian, Urdu). |
| [add-to-homescreen-flow-tests](skills/add-to-homescreen-flow-tests/SKILL.md) | Use when a PWA's manifest, icons or install handler change, install conversions drop, or an install test is flaky. |
| [offline-fallback-tests](skills/offline-fallback-tests/SKILL.md) | Use when choosing or changing how a PWA route behaves offline, or a 'doesn't work offline' bug needs pinning to a route. |
| [service-worker-lifecycle-tests](skills/service-worker-lifecycle-tests/SKILL.md) | Use when a service worker needs lifecycle tests, users are stuck on an old version after deploy, or caching and offline behavior is untested. |
| [web-push-tests](skills/web-push-tests/SKILL.md) | Use when a PWA ships browser web push and the subscription lifecycle needs release tests: pushManager.subscribe with VAPID keys, pushsubscriptionchange, push e… |
| [workbox-tests](skills/workbox-tests/SKILL.md) | Use when a project uses or is adopting a Workbox service worker and its caching must stay stable across refactors or upgrades: recipe behavior, precache manife… |

## Agents

| Agent | What it does |
| --- | --- |
| [accessibility-code-critic](agents/accessibility-code-critic.md) | Use proactively whenever a UI component's source (JSX, template, CSS) needs a WCAG 2.2 review, especially custom interactive widgets. |
| [pwa-test-author](agents/pwa-test-author.md) | Use proactively whenever a progressive web app needs a test for its service worker lifecycle, offline fallback, Workbox caching, web push or install prompt. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-accessibility, qa-localization, qa-pwa). Report issues and send changes there. MIT licensed.
