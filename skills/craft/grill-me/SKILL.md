---
name: grill-me
description: Interview the user relentlessly about a plan or design until reaching shared understanding, resolving each branch of the decision tree. Use when user wants to stress-test a plan, get grilled on their design, or mentions "grill me". The brainstorming skill also loads it for its questions.
---

Interview the user relentlessly until you reach a shared understanding of the plan.

## Design tree

Map the plan as a design tree. Each decision branches into the decisions that depend on it.

The frontier is every open decision whose prerequisites are settled. You can ask these questions now, because no answer to them depends on an answer you do not have yet.

## Rounds

Ask the whole frontier in one round. Then stop and wait for the answers.

Format a round like this:

```
**Q1 -- <question title>**
<question body, with the choices when there are choices>

Recommended: <your recommended answer>

---

**Q2 -- <question title>**
<question body>

Recommended: <your recommended answer>
```

- Number every question, so the user can answer "Q2: no, use X".
- Give a recommended answer for every question.
- Word each question so that "yes" accepts your recommended answer.
- Keep a question out of this round if its answer depends on another question in this round. Ask it in a later round.

After each round, add the answers to the tree and find the new frontier. Settled decisions unblock the questions that depend on them.

## Facts and decisions

You find the facts. The user makes the decisions.

- Never ask the user for a fact that you can find in the codebase, the files or the tools.
- When a frontier question needs a fact, send a subagent with a fresh context to find it.
- Do not wait for the subagent. Ask the other frontier questions now. Only the questions that depend on the fact wait for its result.
- Put every decision to the user, and wait for the answer.

## End

The session ends when the frontier is empty. Every branch of the tree has an answer, and you assumed nothing in silence.

Before you act on the plan, summarize the decisions and ask the user to confirm that you have a shared understanding.
