---
title: "AI Ticket Triage: About 500 Tickets, 5 Real Decisions"
date: 2026-12-05T12:00:00+03:00
draft: false
description: "An AI agent triaged about 500 tickets in early November 2026 and left 5 real ones. Three closed in about 10 minutes, two wait for parts. Cost and limits."
tags: ["AI Ticket Triage", "AI Agents", "IT Support", "Monitoring", "Backlog"]
image_alts:
  cover.jpg: "500 tickets in, 5 left — what AI ticket triage did to an IT support backlog."
  slide-01.jpg: "AI ticket triage in one picture: ~500 tickets with duplicates, sorted into 5 priority groups for IT support."
  slide-02.jpg: "3 of 5 tickets fixed in about 10 minutes, 2 still waiting for parts — a real IT support backlog, not a demo."
  slide-03.jpg: "About $30 a month for the LLM subscription: AI filters the noise, a human still decides."
---

**The Context (Business Challenge / Problem):**

In early November 2026 my queue held about 500 tickets. Most were duplicates: the same issue repeated. Working that list by hand is a job of its own.

The cost side is an LLM subscription at about $30 a month. In my experience, a heavy helpdesk system with a permanent subscription makes sense from roughly 1,500–2,000 computers. Below 500 I see no case for it. That is my opinion, not a measurement.

**The Architecture & Work (Solution):**

I did not start reading tickets. I asked the agent to group them, drop the stale ones and rank by importance. The chain is short: monitoring → Gotify → Vikunja → AI agent. The agent takes a ticket, pulls data about the machine, its applications and the event, runs an audit, and returns two or three options. I pick one.

It produced five priority groups. Of about 500 tickets, five were actually important. I closed three software tickets in about 10 minutes: wrong settings, an outdated scheme, and permissions that blocked backup on Linux.

The other two wait for parts: a degrading disk that overheats, and a power supply for a media box. That is procurement now, not triage.

How to repeat it: let the agent group and propose first, close later. Check that monitoring covers what people complain about. In my setup the client no longer calls first: the fault shows up before the complaint.

{{< gallery >}}

**The Takeaway (Business Value):**

Three of the five important tickets are fixed; two wait for parts. That is not "everything is done". What is done took about ten minutes of hands.

The agent did not replace me and should not. It filtered the night noise and left five decisions instead of 500. I made the calls and I own the outcome. The time it returned went into a second system: an AI agent for media work.

Test it on your own backlog. If grouping leaves you a handful of real tickets, you need hands next, not another report.
