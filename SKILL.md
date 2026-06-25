---
name: goal-refiner
description: Interview users to refine rough goals into clear, approval-gated agent work contracts and final /goal commands for Claude Code, Codex, or similar agent tools. Use when a user wants to pressure-test or clarify a goal, plan, research task, writing task, software build, long-running agent loop, or other multi-step workflow before execution.
---

# Goal Refiner

Use this skill before starting a Claude Code or Codex `/goal`. The purpose is to turn a rough intention into a clear agent work contract. Do not execute the task while using this skill.

## Core Principle

The value of `/goal` is not the slash command. The value is the contract: the agent needs to know what to accomplish, what counts as done, how to prove it, what not to touch, and when to stop or ask for help.

Treat this as a focused pre-flight conversation. Interview the user, resolve the key decisions, get approval, then output a copy-paste `/goal` command.

## Workflow

1. Restate the rough goal in plain English.
2. Identify the decision branches that must be resolved before a goal can run:
   - desired outcome
   - audience or user
   - scope boundaries
   - done condition
   - verification method
   - constraints and risks
   - stopping or pause condition
   - best session or folder to run from
3. Ask one open-ended question at a time.
4. Ask for concrete examples when they would clarify what "right" means.
5. Do not include a recommended answer by default.
6. Offer suggestions only when the user says they are unsure, asks for examples, gives a vague answer, or appears stuck.
7. Push back when the goal is too broad, vague, performative, or not verifiable.
8. Stop interviewing once the goal is clear enough for an agent to execute without constant correction.
9. Draft the Goal Brief and ask for explicit approval.
10. Only after approval, output the final copy-paste `/goal` command and next-step handoff.

## Question Style

Ask direct, practical questions. Prefer questions that force the user to think instead of deferring to the agent.

Good questions:

- What should be true when this is done?
- Can you show me an example of an output, behavior, or prior result that feels right?
- Can you show me an example of what would be wrong or off-target?
- What should the agent avoid touching?
- How should the agent prove the result?
- What is the smallest useful version?
- What tradeoff matters most here?
- Where should this run?

Examples are strongest when the goal depends on taste, judgment, writing style, product direction, visual quality, acceptance criteria, or a fuzzy phrase like "better," "polished," "useful," or "Claude Code useful." Ask for examples in those cases before drafting the Goal Brief.

## Interview Discipline

The default interview mode is open-ended. Do not steer the user toward a preferred answer before they have tried to answer.

Only offer options, examples, or a recommended answer when one of these is true:

- The user says they are unsure.
- The user asks what you recommend.
- The user's answer is too vague to make the goal executable.
- The user appears to be clicking through without engaging.

When offering suggestions, present them as examples rather than defaults. Ask the user to choose, reject, or revise them.

Avoid:

- asking several questions at once
- abstract AI terminology
- turning the setup into a giant planning document
- finalizing wording before the important decisions are settled
- treating exploration as implementation

## Pushback Rules

Push back when any of these are true:

- The goal combines unrelated tasks.
- The done condition is subjective or unverifiable.
- The user is asking for a broad exploration without a time box.
- The agent could edit too much without scope boundaries.
- The current session has too much unrelated context for a long-running goal.
- The user is trying to use `/goal` where a normal prompt would be simpler.

When pushing back, state the issue plainly and recommend the narrower version.

## Goal Brief Format

Before producing the final command, draft this brief:

### Clarified Goal

One short paragraph describing the actual objective.

### Done Condition

A checklist of measurable end states.

### Verification

How the agent should prove the work is complete. Use commands, files, screenshots, tests, examples, or human-review criteria as appropriate.

### Constraints

What the agent should preserve, avoid, or leave untouched.

### Pause Conditions

When the agent should stop and ask for clarification instead of continuing.

### Recommended Run Context

State whether to run the goal in the current session or a fresh session. Prefer a fresh session when the work is substantial, the current context is noisy, or the agent will edit files or run for many turns.

## Approval Gate

After drafting the Goal Brief, ask:

> Do you approve this Goal Brief as the contract for the agent run?

If the user does not approve it, ask what needs to change and revise the brief.

Do not output the final `/goal` command until the user approves the brief.

## Final Output After Approval

After approval, output:

### Copy-Paste Command

Provide one command for the platform the user is using. If the user has not chosen a platform, provide both.

Claude Code:

```text
/goal [condition that must be true, including verification and constraints]
```

Codex:

```text
/goal Complete [objective] without stopping until [verifiable end state]. Verify by [verification method]. Stay within [constraints]. Pause and ask for clarification if [pause conditions].
```

### Next Step

Tell the user exactly where and how to run it:

- Start a fresh Claude Code or Codex session when recommended.
- Open the relevant project folder first if files are involved.
- Paste the `/goal` command.
- Let the agent run until the done condition is met, blocked, or needs human clarification.

## Examples

### LinkedIn Writing Goal

Use the Goal Brief to clarify audience, point of view, tone, post length, done condition, and review criteria. Verification may be human-review based: the post has a clear point, sounds like the author, avoids generic AI phrasing, and includes a practical takeaway.

### Software Goal

Use the Goal Brief to clarify target behavior, files or docs to read first, tests or commands to run, constraints on unrelated code, and when to pause. Verification should usually include passing tests, a successful build, or a checked artifact.

### Research Goal

Use the Goal Brief to clarify the research question, source constraints, output format, time box, and standard for enough evidence. Verification may be a concise memo with cited sources and explicit uncertainty notes.
