---
title: "USB-C in an RJ-45 Port: Why the Printer Did Not Print"
date: 2026-12-07T12:00:00+03:00
draft: false
description: "A user plugged a USB-C cable into the printer's RJ-45 port. The plug held, but nothing connected. What the remote checks saw, and what the visit found."
tags: ["print queue", "USB-C", "RJ-45", "Troubleshooting", "IT Support"]
image_alts:
  cover.jpg: "Bold headline \"USB-C ≠ RJ-45\" above a line drawing of a USB-C plug inside an RJ-45 jack. Caption: \"The plug held. The link didn't.\""
  slide-01.jpg: "Schematic of an RJ-45 jack with a USB-C plug inside the opening; a lever cover covers the lower part. Caption: \"The plug held. The flap hid the port.\" Also reads: \"USB-C in an RJ-45 port\" and \"Schematic, not a photo of the device\"."
  slide-02.jpg: "Large orange number 10 with the words \"jobs stuck\", beside a dashed empty frame labelled \"no device\". Text: \"Driver there. Device missing.\" Source line: \"Queue log · 05 Dec 2026\"."
  slide-03.jpg: "Checklist with three empty orange boxes: PORT (\"open the flap and look\"), CABLE (\"trace both ends\"), DEVICE (\"listed in the system?\"). Headline: \"Check the port, not the driver.\""
---

**The Context (Business Challenge / Problem):**

On 5 December at 08:57 a printer queue appeared on site. The user reported the cable was plugged in. The system disagreed: driver installed, queue created, 10 jobs waiting — 4 in the network queue, 6 in the USB one. No device anywhere.

The USB device connected at 08:57:19 and dropped at 09:01:38 — four minutes of link, then silence. The USB queue was later deleted with its six jobs; the network copy went Offline.

The cost: 5 to 7 December without printing. A 6 December scan of two subnets on ports 9100 and 631 found only known printers; the new device was in neither the results nor ARP. At 12:33 a job went to another printer, so the office was printing, just not there. On 7 December the morning summary was unchanged: no printer over USB, none on the network.

**The Architecture & Work (Solution):**

Software lined up: driver, queue, 10 jobs waiting. Physics did not.

On site, the cause was simple. The USB Type-C cable sat in the RJ-45 port, where the network cable belongs. The plug held. A levered cover hid the port, so by touch there was no difference and the cable went in blind. Electrically it shorted the RJ-45 contacts. Nothing broke: the port and the printer survived.

I opened the cover and moved the cable to the port above, into the right socket. Printing started.

What to check next time:

- Driver and queue alive, device missing from the network: check the cable.
- A four-minute USB link that drops is a bad sign.
- A port cover hides mistakes as well as sockets. Open it, do not plug by feel.

{{< gallery >}}

**The Takeaway (Business Value):**

The printer prints, the port is intact. The cost was 5 to 7 December without printing and one visit, not a hardware repair.

"Connected" is not a status. It is a check. A driver, a queue and 10 jobs prove the system is waiting. Only a person on site can prove the cable is in the right socket.
