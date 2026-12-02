---
title: "Ticket handling at 25 minutes: where the other 35 went"
date: 2026-12-02T23:55:00+03:00
draft: false
description: "Ticket handling fell from an hour to 25–30 minutes. Here is where the missing 35 went: context, access, audit, options, and what a human still decides."
tags: ["Ticket Handling", "AI Agents", "Automation", "IT Support", "ClamAV"]
---

**The Context (Business Challenge / Problem):**
A ticket used to take me about an hour; now it takes 25–30 minutes: roughly halved, 45–55%. Not a benchmark, my own estimate. The missing 30–35 minutes moved out of my head into the system.

The hour never went into the fix. First I rebuilt the context: which server, what runs on it, how the last ticket ended. Then access and a remote session, ports or a private link.

More people made it worse: more context in heads, more time on notes. Not a measurement.

**The Architecture & Work (Solution):**
The agent sits inside a closed virtual network; I open a web interface. It inventories the hardware, keeps the base current, runs a read-only audit before any change, and returns 2–3 options. I pick one.

The system records changes in two places: the agent's base files and Git, local or external. Context gets read, not remembered.

## The ClamAV case

Dovecot and Postfix, and the antivirus stopped updating. The official update source did not respond from my network. I tried a VPN; it did not help.

The agent offered three options: a mirror straight to the mail server, an intermediate mirror of my own, or no antivirus. We took the first, the fastest: about 3–4 minutes. By hand, by my estimate, at least an hour, forum included.

The tests I have seen show a far smaller cut. Here it adds up: while the agent looks for options, I take another ticket, three or four at once.

The limit is hard: tasks must not overlap, and several on one server mean watching isolation, technologies and software, or everything blends.

{{< rawhtml >}}
<div class="custom-gallery" style="display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 15px; margin: 2rem 0; align-items: start;">
  <a href="/posts/02122026_ticket_processing_hour_to_25_minutes/cover.png" target="_blank"><img src="/posts/02122026_ticket_processing_hour_to_25_minutes/cover.png" alt="'1 hour' struck out, '25-30 min' in orange: where 30-35 minutes of ticket handling went." style="width: 100%; height: auto; aspect-ratio: 4 / 5; object-fit: contain; border-radius: 8px; background: #f7f5f0; box-shadow: 0 4px 6px rgba(0,0,0,0.1);" loading="lazy"></a>
  <a href="/posts/02122026_ticket_processing_hour_to_25_minutes/slide-01.png" target="_blank"><img src="/posts/02122026_ticket_processing_hour_to_25_minutes/slide-01.png" alt="Before: '60 min'. The hour went into context, access, VPN and ports, not into the fix itself." style="width: 100%; height: auto; aspect-ratio: 4 / 5; object-fit: contain; border-radius: 8px; background: #f7f5f0; box-shadow: 0 4px 6px rgba(0,0,0,0.1);" loading="lazy"></a>
  <a href="/posts/02122026_ticket_processing_hour_to_25_minutes/slide-02.png" target="_blank"><img src="/posts/02122026_ticket_processing_hour_to_25_minutes/slide-02.png" alt="After: '25-30 min'. Agent in a closed network, inventory, read-only audit, 2-3 options, I choose." style="width: 100%; height: auto; aspect-ratio: 4 / 5; object-fit: contain; border-radius: 8px; background: #f7f5f0; box-shadow: 0 4px 6px rgba(0,0,0,0.1);" loading="lazy"></a>
  <a href="/posts/02122026_ticket_processing_hour_to_25_minutes/slide-03.png" target="_blank"><img src="/posts/02122026_ticket_processing_hour_to_25_minutes/slide-03.png" alt="ClamAV case: 3-4 min vs about 1 hour by hand. Official source and VPN crossed out, mirror chosen." style="width: 100%; height: auto; aspect-ratio: 4 / 5; object-fit: contain; border-radius: 8px; background: #f7f5f0; box-shadow: 0 4px 6px rgba(0,0,0,0.1);" loading="lazy"></a>
</div>
{{< /rawhtml >}}

**The Takeaway (Business Value):**
I kept the big picture and the direction. And the choice: a quick fix that changes the state, or a full rebuild. The agent catches small defects and related problems I miss. When the queue hits its ceiling, I change the architecture, not the speed.

Those 30–35 minutes were context, access, audit and options. They no longer live in a head. The head is for direction.
