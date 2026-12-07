# Testland Games

Game testing: Unity, Unreal and Godot test frameworks, gameplay recording and replay, multiplayer state coverage, performance profiling, and platform certification checks.

7 skills and 1 agents, part of [Testland](https://testland.io).

## Install

Claude Code:

```text
/plugin marketplace add testland/qa-skills
/plugin install testland-games@testland-qa-skills
```

Claude apps: add the marketplace `testland/qa-skills` under Customize > Plugins, then install Testland Games.

## Try it

- "Set up Unity Test Framework tests for our player movement code."
- "Record a gameplay session and replay it as a regression test."
- "Write tests that cover every state of our multiplayer lobby."

## Role recipes that use this pack

| Role | Packs |
| --- | --- |
| Games | testland-essentials + testland-games |

## Skills

| Skill | What it does |
| --- | --- |
| [game-perf-profiling](skills/game-perf-profiling/SKILL.md) | Use when a game must hit a frame-time or memory budget before a milestone or platform cert, or a change needs a performance regression check. |
| [gameplay-recording-replay](skills/gameplay-recording-replay/SKILL.md) | Use when a game needs recorded play sessions as regression tests, netcode replays for spectators or esports, or reproducible bug repros for cert. |
| [godot-gut-tests](skills/godot-gut-tests/SKILL.md) | Use whenever GDScript code in a Godot project needs unit tests with GUT: install, tests extending GutTest, assertions including signals, lifecycle hooks, param… |
| [multiplayer-state-machine-coverage](skills/multiplayer-state-machine-coverage/SKILL.md) | Use before a multiplayer game goes to platform cert, where broken multiplayer is a common rejection. |
| [platform-cert-overview-reference](skills/platform-cert-overview-reference/SKILL.md) | Use when planning a game test pass or certification calendar across Xbox (XR), PlayStation (TRC), Nintendo (Lotcheck) and Steam: the six game QA test categorie… |
| [unity-test-framework](skills/unity-test-framework/SKILL.md) | Use for any question or task about testing C# code in a Unity game-engine project, even a single PlayMode test for a MonoBehaviour: Unity Test Framework EditMo… |
| [unreal-automation-system](skills/unreal-automation-system/SKILL.md) | Use whenever C++ Unreal Engine code needs tests that use the engine, editor or UMG UI: the Automation Test Framework's simple and complex tests, Automation Spe… |

## Agents

| Agent | What it does |
| --- | --- |
| [game-test-scenario-author](agents/game-test-scenario-author.md) | Use proactively whenever a Unity, Unreal or Godot game system needs a scenario test, even when no test tree exists yet. |

## Data

The pack is instructions only: Markdown skills and agents with example code. Installing it runs nothing and sends nothing anywhere; commands in the skills run only when you or Claude run them in your project.

## Source

Generated from [testland/qa](https://github.com/testland/qa) (plugins: qa-game). Report issues and send changes there. MIT licensed.
