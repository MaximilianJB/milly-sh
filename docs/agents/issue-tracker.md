# Issue tracker

Use Linear for MILLYSH issues and specs. Keep private ticket details out of this public repository.

File issues directly with the MillyOS team (`MILLY`). Leave the project unset unless the user specifies one or a parent issue already belongs to one. If the team cannot be verified, ask before filing. If Linear is unavailable, return a draft and say what remains unpublished.

## Working with issues

- Fetch a ticket by Linear ID or URL. Read its description, comments, parent spec, and blockers.
- Before publishing, check for an existing issue. Keep the goal, scope, and acceptance criteria together in one issue per spec.
- For work with multiple steps, create a sub-issue for each independently verifiable outcome. A small change can stay in one issue.
- Use Linear's blocking relationships for prerequisites. Apply [triage labels](./triage-labels.md) to each ticket individually.
- Record the result and verification on the ticket. Check the spec's acceptance criteria before marking it complete.

## Wayfinding operations

Use a parent issue labelled `wayfinder:map` and one sub-issue per question. Label each with `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling`, or `wayfinder:task`. Keep these separate from triage labels.

In map order, take the first open, unassigned question with no unresolved blockers. Assign it to the person driving the work. Record the answer, close the ticket, and link the answer under `Decisions so far` in the map.
