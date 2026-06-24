# Goal Refiner

Goal Refiner helps turn a rough intention into a clear, approval-gated work contract for an AI agent tool.

It is designed for agent workflows where the task may take multiple steps and needs a clear contract before execution: what to accomplish, what counts as done, how to verify the result, what to avoid touching, and when to stop and ask for help.

Goal Refiner is tool-agnostic. It can be used with Codex, Claude Code, or any agent environment that benefits from a precise goal statement before work begins.

## What It Does

Goal Refiner runs a short pre-flight interview before an agent starts work.

It helps clarify:

- the real objective
- the smallest useful scope
- the done condition
- the verification method
- constraints and risks
- files, folders, or systems the agent should avoid
- pause conditions for uncertainty or blocked work

The output is a copy-paste goal prompt or `/goal` command that the user approves before running.

## When To Use It

Use Goal Refiner when a request is bigger than a simple one-shot prompt.

Good fits include:

- software changes that should stay within clear boundaries
- research tasks that need source or time-box constraints
- writing tasks that need audience, tone, and review criteria
- long-running agent loops
- project cleanup or migration work
- any task where "done" needs to be measurable

For small, obvious requests, a normal prompt is usually simpler.

## How It Works

1. Restate the rough goal in plain English.
2. Ask focused questions to resolve missing decisions.
3. Push back when the goal is too broad, vague, or hard to verify.
4. Draft a Goal Brief.
5. Ask for explicit approval.
6. Produce a final copy-paste goal prompt or `/goal` command only after approval.

The important part is not the command syntax. The important part is the work contract.

## Example

Rough request:

```text
Improve the onboarding flow.
```

Goal Refiner would question and clarify scope, success criteria, files to inspect, what not to change, and how the agent should verify the result.

Example output:

```text
Complete a focused improvement pass on the onboarding flow without changing unrelated screens.
Done means the first-run path has clearer copy, fewer ambiguous choices, and preserves the existing visual system.
Verify by running the existing test/build command and summarizing the changed files.
Pause and ask for clarification before changing authentication, billing, or database behavior.
```

That prompt can then be adapted to the syntax of the agent tool you are using.

## Install / Use

Add this skill to an agent environment that supports reusable skills or instruction bundles, then invoke it before starting a long-running goal.

For open Agent Skills-compatible tools such as Claude Code and Codex, install the skill as a folder named `goal-refiner` containing `SKILL.md`:

```text
goal-refiner/
`-- SKILL.md
```

The folder name should match the `name` field in `SKILL.md`.

The core instruction file is:

```text
SKILL.md
```

## Repository Structure

```text
.
|-- SKILL.md
|-- LICENSE
|-- README.md
```

## License

MIT. See [LICENSE](LICENSE).
