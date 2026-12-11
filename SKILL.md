---
name: spec-driven
description: Constitution, then one small slice at a time, then build from the agreed spec.
disable-model-invocation: true
---

# Spec-driven

A **constitution** is three files: `specs/mission.md`, `specs/tech-stack.md`, `specs/roadmap.md`.

A **slice** is the next open roadmap phase. It is one visible outcome, with `requirements.md`, `plan.md`, and `validation.md` in `specs/YYYY-MM-DD-slug/`.

Talk, and write the spec files, in the user's language. When specs already exist, match their language.

## Start

Write under the project the user is working in. If this workspace is not that project, ask which folder to use and stop until they answer.

Look at `specs/`. Follow the one branch that matches the user.

- No constitution → **Constitution**.
- Constitution exists, and the user wants the next slice or has only activated this skill → **Slice**.
- The user changes a decision → **Revise**.
- The user wants this slice built → **Build**.
- The user says the slice is finished → **Close**.

If they only activate the skill, name the branch you are taking and start it.

## Constitution

Write the three files only after these answers are in the conversation:

1. Who it is for, and what success looks like.
2. Stack choices they already care about, and whether you should recommend the rest.
3. The first slices, in order. Each slice is one thing they can see working.

If an answer is missing, ask the missing ones in a single message and stop. Use the structured question tool when it exists.

Then write:

- `specs/mission.md` — who, what it does, what success is.
- `specs/tech-stack.md` — layer, choice, why, plus a short later list.
- `specs/roadmap.md` — phases in order. Each phase has a name, `status: open`, and one outcome line.

Done when all three files exist and every section comes from an answer.

## Slice

Read the constitution. Take the first phase with `status: open`. If that outcome is more than one visible result, split it in the roadmap first and say what you split.

Write the slice only after these answers are in the conversation:

1. What is in, what is out, and which decisions are already made.
2. The task groups, in order.
3. The checks that show the slice is done.

If an answer is missing, ask the missing ones in a single message and stop.

Create `specs/YYYY-MM-DD-slug/` with today's date and an English kebab-case slug:

- `requirements.md` — scope, decisions, context.
- `plan.md` — numbered task groups with checkboxes.
- `validation.md` — checks a person can run and observe.

Done when the three files match the answers and the roadmap phase they belong to.

## Revise

Put the new decision in the spec that owns it: mission, tech stack, roadmap, or the open slice. Update every other spec file that would contradict it. Tell the user what changed. Change code only in **Build**, after the specs agree.

## Build

Build the open slice from `plan.md`, task group by task group. Tick a task when it is done. When a decision changes while building, return to **Revise** before more code.

Done when every plan task is ticked and every validation check has been run, with the result stated.

## Close

Mark that roadmap phase `status: done`. Stop. The next slice starts when the user asks.
