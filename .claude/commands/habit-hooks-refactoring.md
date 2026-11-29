---
description: Refactor with Habit Hooks, one file at a time, each in its own sub-agent
argument-hint: <file> [more files]
disable-model-invocation: true
---

Follow `docs/habit-hooks/refactoring.process.md`.

Files to start from: $ARGUMENTS
With no file given, start from `src/main/java/com/lexler/kata/routingrules/RoutingRules.java`.

Work on one file at a time, in the order they appear in "Files to start from". Start a sub-agent for each file with this prompt, and wait for it to finish before starting the next:

```
Read docs/habit-hooks/refactoring.process.md and follow it, starting from <file>.
```

With more than one file, add this to each prompt:

```
Fix only findings in <file> and in the files you create. You are done when habit-hooks --all shows none of those left, or only ones you decided to leave.
```
