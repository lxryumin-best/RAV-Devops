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

{{< rawhtml >}}
<div class="custom-gallery" style="display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 15px; margin: 2rem 0; align-items: start;">
  <a href="/posts/03122026_session_without_commit/cover.png" target="_blank"><img src="/posts/03122026_session_without_commit/cover.png" alt='Cream background. Large orange numerals "3–4" over the words "sessions a night", then a black headline: "By morning — no memory of it." A pale orange strip at the bottom reads "A session ends with a commit."' style="width: 100%; height: auto; aspect-ratio: 4 / 5; object-fit: contain; border-radius: 8px; background: #f7f5f0; box-shadow: 0 4px 6px rgba(0,0,0,0.1);" loading="lazy"></a>
  <a href="/posts/03122026_session_without_commit/slide-01.png" target="_blank"><img src="/posts/03122026_session_without_commit/slide-01.png" alt='Headline "Commit is automatic. Closing is mine." A grey panel labelled SYSTEM holds the word "Commit" with the note "written for every session, no manual step". An arrow leads to an orange outlined panel labelled HUMAN holding "Closing" with the note "confirmed by me, in words, not a command". Below: "No commit — the session stays open."' style="width: 100%; height: auto; aspect-ratio: 4 / 5; object-fit: contain; border-radius: 8px; background: #f7f5f0; box-shadow: 0 4px 6px rgba(0,0,0,0.1);" loading="lazy"></a>
  <a href="/posts/03122026_session_without_commit/slide-02.png" target="_blank"><img src="/posts/03122026_session_without_commit/slide-02.png" alt='A large orange "2" beside the words "answers, no filler". Two ruled rows follow: "What was done" with the note "the change itself", and "How it was done" with the note "the path that got there". The last line reads "No filler in the note."' style="width: 100%; height: auto; aspect-ratio: 4 / 5; object-fit: contain; border-radius: 8px; background: #f7f5f0; box-shadow: 0 4px 6px rgba(0,0,0,0.1);" loading="lazy"></a>
  <a href="/posts/03122026_session_without_commit/slide-03.png" target="_blank"><img src="/posts/03122026_session_without_commit/slide-03.png" alt='Headline "What the dashboard counts". Three stacked counter cards: "Total sessions", "Unclosed sessions" (highlighted in orange, note "unclosed means: go back to it"), and "Open tickets · Vikunja". Under them: "Sessions and tickets stay apart for now." Footer: "MVP on Docker · LAN only · counts, not a product".' style="width: 100%; height: auto; aspect-ratio: 4 / 5; object-fit: contain; border-radius: 8px; background: #f7f5f0; box-shadow: 0 4px 6px rgba(0,0,0,0.1);" loading="lazy"></a>
</div>
{{< /rawhtml >}}

**The Takeaway (Business Value):**
I wrote the rule down the same day. Whether it holds over months is untested.

The decision to close a session stays with the person. The commit, the counters and the return of unclosed sessions belong to the system.

A decision that is not written into a commit and a short summary does not exist by morning. Memory is a property of the system, not of character.
