---
title: "Why it's called ping: blame the sonar"
description: "In December 1983, Mike Muuss wrote ping in a single evening, after a remark made at a meeting in Norway. Its name comes from sonar, not from an acronym."
date: 2026-11-27
draft: false
summary: "A remark heard at a DARPA meeting in Norway, a program of about a thousand lines written in one evening, and a name borrowed from sonar. The acronym 'Packet InterNet Groper' came later."
tags: ["Friday Fun Fact", "Networking", "History", "Unix"]
---

**`ping` is one of the best-known networking commands. Its author described it as a little thousand-line hack, written in an evening.**

## A remark in Norway

In July 1983, Mike Muuss attended a DARPA meeting in Norway. Another attendee, David Mills, described work he had done on his Fuzzball systems: measuring the latency of a network path with timed ICMP Echo packets. Muuss was working at the US Army's Ballistic Research Laboratory, now the US Army Research Laboratory.

## A December evening

In December 1983, Muuss noticed odd behavior on his laboratory's IP network. He remembered Mills's remark and quickly coded `ping` for BSD Unix, built around a raw ICMP socket.

The very first `ping` wasn't much use: a colleague, Chuck Kennedy, had already found and fixed the faulty hardware before Muuss could send his first packet.

## A name borrowed from sonar

Muuss named it after the sound a sonar makes, by analogy with echolocation: you send a pulse and listen for the echo. During his studies he had done a lot of sonar and radar modeling. Here, the ICMP Echo request plays the pulse, the reply plays the echo, and the round-trip time gives the "distance" to the machine.

The acronym "Packet InterNet Groper" came afterwards. Muuss says that, from his point of view, `ping` is not an acronym, but he had heard that Mills offered that expansion, so perhaps they were both right.

## What to take from it

- **A `ping` that answers doesn't prove the service works.** It shows the machine answers ICMP, not that the website or the database does.
- **A `ping` that fails doesn't prove the machine is down.** A firewall may simply block ICMP.
- **A tool written in one evening can last more than forty years.**

Mike Muuss died in a road accident on 20 November 2000, aged 42.

## Sources

- Mike Muuss, [« The Story of the PING Program »](https://ftp.arl.mil/mike/ping.html)
- Wikipedia, [« Ping (networking utility) »](https://en.wikipedia.org/wiki/Ping_%28networking_utility%29)
- Wikipedia, [« Mike Muuss »](https://en.wikipedia.org/wiki/Mike_Muuss)
- FOLDOC, [« ping »](https://foldoc.org/ping)
