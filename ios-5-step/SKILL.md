---
name: ios-5-step
description: Run Musk's 5-step algorithm (question, delete, simplify, accelerate, automate) on an iOS app, using Google EGM reviewers and installed iOS skills. Use whenever the user wants to plan, build, trim, speed up, unblock or ship an iOS/SwiftUI app, says an app feels bloated, slow to test or stuck before release, asks what to cut, or mentions the "5-step rule" - even if they never say "Musk".
---

# iOS 5-step

Goal: ship a smaller, correct app sooner. The order is the point: never polish,
speed up or automate something that should not exist. Finish a step before the
next one. If a request starts at step 3-5 ("automate my tests"), do a short
step 1-2 pass on that area first and say why.

## Ground rules
- Read the project's own instructions (CLAUDE.md, AGENTS.md, README) first; they win,
  including which tests the release needs.
- Evidence or it did not happen: cite file:line, a command result or a screenshot.
  Label each finding confirmed, likely or unverified.
- Never delete code, features or user data without an explicit yes for those items.
- Never submit, upload, sign or push unless asked.
- A skill or agent below that is not installed: do that step by hand and say so.

## Spec Kit
Use GitHub Spec Kit for a new feature or a behaviour change, not for small
fixes or pure cleanup. It keeps the 5 steps written down and checkable.
The `speckit-*` skills exist only in projects where `specify init` ran; if one
is not listed, read `.claude/skills/speckit-*/SKILL.md` and follow it.
- Set up once: if the project has no `.specify/`, ask before running
  `specify init --here --integration claude` (it writes files into the project).
  No `specify` CLI: keep the same notes in `five-step/` and say so.
- Specify only what survived steps 1-2; a spec for a feature that should be
  cut is wasted work.

| Step | Spec Kit skill |
|---|---|
| once per project | `speckit-constitution`: record the 5-step order and ground rules (ask first if one exists) |
| after 2 Delete | `speckit-specify`, then `speckit-clarify`, for survivors |
| 3 Simplify | `speckit-plan`, `speckit-tasks`, `speckit-analyze` (before any code) |
| build | `speckit-implement`, only after the user approves the plan |
| release gate | `speckit-converge`: anything specified but not built |

## 1. Question
A smaller broken app is still broken: first read the main flow for crashes,
wrong results and data loss, and list them as ship blockers.

Write `five-step/brief.md` in the project: the release goal, then a table of
every user-facing feature and requirement: `item | who needs it | evidence of
need | cost (files, tests, permissions) | verdict (keep/cut/unsure)`.
A requirement with no named person or rule behind it (a user, App Review
guideline, law) is "unsure", not "keep". Code nothing references is a delete
candidate. Then spawn the `egm:egm-zoom-out` subagent
(allowed directly, unlike `/egm` skills), asking for a scope and simplicity
review, with only the brief's path and the repo path. A reviewer without this chat catches what
the author takes for granted.

## 2. Delete
Use `ponytail:ponytail-audit` for code; add unused screens, settings,
permissions, dependencies and stale assets. Output a numbered candidate list
with evidence, lines saved, risk and how to restore. Stop and ask; if nobody can answer, end with the list. Data models
and migrations are never "unused" just because no screen reads them.

## 3. Simplify
Only what survived. Prefer native SwiftUI and platform features over custom code.
Review with `swiftui-pro`; apply with `simplify`. Fewer taps and fewer states
beat prettier ones. For a design that changes behaviour or stored data, use EGM:
ask the user to type `/egm:egm <task>` (EGM skills cannot be invoked by the model)
and keep its approval pauses.

## 4. Accelerate
Measure the loop first (build time, test time). Then: run only tests affected by
the change, reuse one booted simulator, use `mobilebuildmcp` for build/run,
`gstack-ios-qa` for flows. Full suite once, before release.

## 5. Automate
Last, and only what was done by hand at least twice. Reuse existing scripts
before writing one.

## Release gate
Run `ios-app-store-audit:ios-app-store-audit` (or check privacy manifest, usage strings, crashes,
accessibility by hand). The tests the project requires are green. Say what was not tested on a
real device.

## Report
ALWAYS end with:
| Step | Done | Evidence | Waiting on you |
Then the single next action.
