---
name: plan-feature
description: Turn an approved user story, requirement or issue into an implementation plan tied to the existing code, with a check for each acceptance criterion. Use when planning a feature, scoping a PR or breaking down a larger change before coding.
disable-model-invocation: true
---

# Plan a feature

Write one plan that another engineer can pick up in a fresh worktree. Keep it on the issue. Stop before implementation.

## Establish the behavior

Read the story, linked decisions, issue discussion and existing plan. Treat approved requirements as the source of product behavior. A meeting suggestion can explain a decision without expanding scope.

Describe what the user can do today, what should change and what must keep working. Find a concrete example that would distinguish two plausible interpretations. If the answer changes the plan, ask the most consequential question first and recommend an answer. Continue with independent parts. Label any unapproved plan as a proposal.

## Walk the existing path

Trace one real user action from its entry point to its observable outcome. Read the relevant code, tests, architecture rules and project verification skill. Check the target branch and any prerequisite PRs.

- Find the closest working example. Check shared components, installed libraries and public module interfaces before proposing new code.
- Name the files and interfaces that need to change, what each owns and what can stay private. Distinguish proposed paths from existing ones.
- Call out migrations, permissions, concurrent writes and failure recovery where they affect the outcome. If the code is unavailable, state what remains unverified.

## Choose the smallest useful change

Start with the narrowest end-to-end behavior someone can demonstrate. Add the remaining cases in dependency order. Keep a single PR when the change is cohesive. Split only where each part can be reviewed and verified independently. State the base and dependency for each part.

Use a Mermaid flowchart for a branching user journey or a sequence diagram when the order of calls matters. Keep proposals in the issue. Include a task to update the user flow beside the story or the technical diagram in `docs/architecture/` when the change lands. Skip diagrams that repeat the prose.

## Make the plan testable

For each acceptance criterion, specify the starting state, action, observable result and the check that proves it. Derive the expected value independently of the implementation. Include a nearby case that should remain unchanged.

> A registration request succeeds but the browser loses the response. Drop the response **after** the database write, retry, then sign in. Verify that exactly one account exists. Dropping the request before the write exercises a different failure.

Use the repository's actual check commands and feature verification skill. Say when a changed journey requires updating the verifier. Specify the screenshot, short recording or persisted result a reviewer should inspect. Distinguish planned checks from results already observed.

## Leave one plan

Update the existing implementation plan on the issue when authorized. Preserve unrelated text, completed work and human decisions. Otherwise return the proposed issue text. Avoid separate Markdown files for individual tasks.

Lead with the story ID, expected behavior and exclusions. Follow with the ordered changes, affected paths, checks and any unresolved decisions. For larger features, the resulting issue should be enough input for PStack's `/poteto-mode` in a fresh worktree.
