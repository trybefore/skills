---
name: chestertons-fence
description: Find out why code exists before you remove it, and record why surprising decisions were made. Load it yourself, because the user does not ask for it. Load before you remove, revert, replace or work around code, config, a check, a test, a dependency pin or a workaround that you did not write in this session. Also load when a design or plan makes a decision that is hard to reverse, surprising or the result of a real trade-off.
---

# Chesterton's Fence

Do not remove a fence until you know why somebody built it.

Code that looks strange is often there for a reason that the code does not show. Examples are a retry loop, a check that seems useless, a pinned version, a sleep or an odd config value. If you remove it without the reason, the old bug can come back.

## Before you remove or change

This applies to code, config, checks, tests, dependency pins and workarounds that you did not write in this session.

1. Read the comments near the code.
2. Read the ADRs in `docs/adr/` for the area, if the folder exists.
3. Find the commit that added the code. Use `git log -L <start>,<end>:<file>` or `git blame -L <start>,<end> <file>`.
4. Read that commit message. Read the PR or issue that it refers to.
5. Search the tests for the behavior that the code protects.

Then do one of these:

- **You found the reason, and it no longer applies.** Remove the code. State the old reason and why it no longer applies in the commit message.
- **You found the reason, and it still applies.** Keep the code. If the reason is not clear from the code, add a short comment.
- **You did not find the reason.** Stop and ask the user before you remove it. Tell the user what you examined.

## Record surprising decisions

An ADR (architecture decision record) tells a future reader why a decision was made. It is the reason that the steps above look for.

Write an ADR only when all three conditions are true:

1. **Hard to reverse.** A change of mind later has a real cost.
2. **Surprising without context.** A future reader will ask "why did they do it this way?"
3. **A real trade-off.** There were real alternatives, and the choice had specific reasons.

If one condition is false, do not write an ADR.

Do not ask the user first. Write the ADR, commit it with the change, and tell the user in one line. The user can then ask you to remove it.

Good subjects for an ADR:
- A deliberate departure from the obvious path, for example manual SQL in place of an ORM
- A constraint that the code does not show, for example a compliance rule or a partner API limit
- A technology choice with lock-in, for example the database or the auth provider
- A boundary decision, for example which module owns which data

### Format

Put ADRs in `docs/adr/`, numbered in sequence: `0001-slug.md`, `0002-slug.md`. To find the next number, find the highest number in the folder and add one. Create the folder only when you write the first ADR.

```md
# <Short title of the decision>

<1-3 sentences: the context, the decision and the reason.>
```

One paragraph is enough. Add a section only when it gives real value:
- **Status** (`proposed`, `accepted`, `deprecated` or `superseded by ADR-NNNN`), when the decision can change
- **Considered options**, when a rejected option will come up again
- **Consequences**, when an effect is not obvious
