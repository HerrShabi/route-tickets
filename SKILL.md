---
name: route-tickets
description: Tag each ticket with the model that should do it and whether it needs a person, then work through them in one batch per model to cut costs. Run after splitting work into tickets.
disable-model-invocation: true
---

# Route Tickets

Give every ticket the cheapest model that will do it well, then run the tickets in one batch per model.

Two tiers: **strong** (for example Opus) and **fast** (for example Sonnet). Write the model's real name in the ticket.

## 1. Tag

Read each open ticket and add two lines near its top (or two labels on a hosted tracker):

```
Model: <name>
Needs a person: no | <what the person has to do>
```

Choose **strong** if any of these is true:

- The cause is unknown: crashes, race conditions, "sometimes" bugs.
- It needs a design decision that other tickets will build on.
- A mistake would be costly or hard to undo: data, migrations, security.
- You cannot write down how to check that it is done.

Choose **fast** when the ticket says what to build, follows a pattern already in the codebase, and has a check that can pass or fail.

When unsure, choose strong.

**Needs a person** is a separate question from the model: a login, a purchase or download, a taste judgement, a hands-on test.

## 2. Show the plan

List the tickets in three groups: strong, fast, and waiting on a person. Give each a one-line reason. Respect blocking order: if a fast ticket blocks a strong one, say so and propose the order. Wait for the user to approve or change tags.

## 3. Run one batch per model

1. Do every unblocked strong ticket that needs no person.
2. Verify and record each one in its ticket as you finish it.
3. Write a handover note: what is done, what is left for the next batch, and anything the next model must not touch.
4. Ask the user to switch model (for example with `/model`), and stop.
5. Do the fast batch, starting from the handover note.
6. Run the expensive end steps once, after the last batch: full test run, build, release.

## Rules

- A fast ticket that turns out harder than tagged (two failed attempts, or a design question appears) gets re-tagged strong, with a note on what was tried. Leave it for the next strong batch.
- Do only the current batch's tickets. List new problems you find as new, tagged tickets.
- The user's own tags win over this rubric.
