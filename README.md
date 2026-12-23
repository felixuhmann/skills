# Skills for agentic engineering

Two skills for taking a customer conversation to an implementation plan. Use them together or start with an existing issue.

| Skill | Input | Output |
| --- | --- | --- |
| [meeting-notes](skills/meeting-notes/SKILL.md) | Transcript, recording or Wispr Flow link | Decisions, actions by owner, proposed stories and linked issues |
| [plan-feature](skills/plan-feature/SKILL.md) | User story or issue and the project source | A [diagram-first plan](skills/plan-feature/references/feature-plan.md) with acceptance checks and a final documentation review |

## Install

Run this in the project where you want to use the skills.

```sh
npx skills add felixuhmann/skills
```

Select the skills and agents you use. Meeting integrations and tracker access are optional. A pasted transcript and a draft issue work too.

## Try it

Invoke each skill explicitly. Use `$meeting-notes` and `$plan-feature` in Codex, or `/meeting-notes` and `/plan-feature` in Claude Code.

> Use `$meeting-notes` on today's booking call. Update the existing story and draft the issue changes here.

Suppose the team considered a ten-minute cancellation grace period, then decided to keep the original cutoff. The notes preserve that decision. The story records what happens when someone taps Cancel twice.

> Use `$plan-feature` on the approved cancellation story. Check how the app releases seats and plan a fix for repeated taps.

The plan identifies where a seat is released and how to prove a retry releases it only once. The existing cutoff becomes a regression check.

Keep the meeting record in an approved location, the current behavior in the requirements, and the implementation plan on the issue. Rerunning either skill should update the same records.
