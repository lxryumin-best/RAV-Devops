---
title: "AI forgot where I stopped: a session ends with a commit"
date: 2026-12-03T21:00:00+03:00
draft: false
description: "3–4 AI sessions a night, and an empty head by morning. The rule: a session closes only with a commit and a short summary. A dashboard counts the unclosed ones."
tags: ["AI Agents", "Automation", "Context Management", "Git"]
---

**The Context (Business Challenge / Problem):**
A night of work ran through 3–4 AI sessions. By morning my head was empty: I could not recall what any of them was about. I needed at least to know where I stopped.

The context lived in chat. Nothing recorded that a session had closed. An unfinished session just sat there, and you could not tell whether the work was done. Mornings went into rebuilding yesterday's conversation instead of working.

**The Architecture & Work (Solution):**
The rule: a session is not closed until there is a commit and a short summary. The commit happens automatically. I confirm the close: I will not type `/close`, I will say it inside the session.

The summary stays plain: what was done and how. An unclosed session returns to the work list. Maybe someone simply forgot to close it.

This is a rule of fixation, not memory. The AI does not remember better, but a trace remains, and it can be read.

## Dashboard and summaries

Next come daily and weekly summaries, so I can return to the week, not only to yesterday. The dashboard shows the total number of sessions, the unclosed ones, and open Vikunja tickets.

Vikunja stays the ticket archive. The lists are still separate, and I do not mix sessions with tickets: otherwise you end up splitting attention between two places. They will probably merge later.

The dashboard is an MVP on Docker, reachable from the LAN only. First I need to know whether it is needed at all.

**The Takeaway (Business Value):**
I wrote the rule down the same day. Whether it holds over months is untested.

The decision to close a session stays with the person. The commit, the counters and the return of unclosed sessions belong to the system.

A decision that is not written into a commit and a short summary does not exist by morning. Memory is a property of the system, not of character.
