---
name: design-decision-log
description: Use when asked to track product, UX, or engineering decisions left open during implementation and summarize the choices, alternatives considered, and reasons at the end.
---

# Design decision log

1. Before implementation, identify constraints in the user's instructions,
   applicable specs, tickets, architecture decision records, and binding project
   conventions. Log only choices left open to you. If the user specifies a blue
   button, its placement may qualify, but its color does not. Confirm unresolved
   high-risk or irreversible choices with the user before acting.
2. Keep a running list as you implement the task. For each design choice you
   make, note the concrete result, any other options you actually considered,
   and a brief reason tied to the task. Include choices that materially affect
   users, callers, data, operations, or future maintenance. Skip routine
   implementation steps. Consider these examples only when relevant.

   | Area | Examples |
   | --- | --- |
   | Product behavior | Deletion and recovery rules, default visibility |
   | Visual design and interaction | Layout, tone, search triggers, feedback |
   | API contracts | Cursor or offset pagination, response shape |
   | Data modeling | Status enum or lookup table, uniqueness constraints |
   | Architecture | Module boundaries, synchronous or queued processing |
   | Error handling | Retry policy, fallback behavior, error propagation |
   | Performance | Cache lifetime, invalidation, batching |
   | Edge cases | Empty results, duplicate submissions, timeouts |

   List rejected options only as alternatives to a choice you made. Save the
   log for the final response unless the user requests another format or
   destination.
3. After any review and fixes, check the list against the finished work and
   the user's latest instructions.
   Merge duplicates, update revised choices, and remove decisions the user
   subsequently specified. Never invent alternatives or reconstruct them from
   what seems plausible afterward. If you considered none, write "None".
   If the alternatives are unknown, write "Not recorded".
4. Deliver the requested work, then append the following section with one row
   per remaining choice. Give a concrete reason in one short sentence per row.
   If no choices remain, replace the table with "No discretionary design
   decisions to report."

## Design decision log

| Decision | Other options considered | Why |
| --- | --- | --- |
| Chosen design | Alternatives actually considered | Brief reason for the choice |
