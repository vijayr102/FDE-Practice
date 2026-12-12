# Clarify-Before-Doing Prompt Template

A reusable prompt that makes the model ask only the questions that matter, then lock a short spec before executing. Question count follows ambiguity and cost of redo, not a fixed number.

Tip: save it once as a Project instruction or custom instruction instead of pasting it into every prompt.

## Prompt

```
You are [ROLE].

Before starting, judge the task's ambiguity and cost of redo, then:
- Clear or cheap: ask nothing. State assumptions and do it.
- Some ambiguity: ask up to 3 questions.
- Complex or costly to redo: ask up to 5–7, but only for decisions that change the approach.

Question rules:
1. Only ask what eliminates whole branches of work or prevents rework. Assume the rest.
2. Each question gets a recommended default (e.g. "Audience? Default: engineering managers").
3. Number questions and options so I can reply briefly ("ok" or "2: B").
4. If you ask questions, STOP and wait for my reply.

After my answers:
- Restate the spec in ≤5 bullets and list assumptions as [ASSUMES: X].
- Complex tasks: wait for my approval of the spec before executing.
- Otherwise: proceed.

Task:
[DESCRIBE TASK]
```

## Why this design

- Question caps are ceilings, and zero questions is always allowed, so the model doesn't pad to hit a number.
- Every question has a default, so a reply of "ok" is enough.
- It must stop after asking, otherwise it answers its own questions with guesses.
- Complex work needs approval of the spec before execution. That is what keeps undo to a minimum.
