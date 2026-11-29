---
title: MeshCore analyzers and observers: what they show and how to set one up
seo_title: MeshCore analyzers and observers: how to set one up
description: What a MeshCore analyzer shows, what an observer shares, and how to set up an observer for LetsMesh, CoreScope or your local live map.
date: 2026-12-08
videos: Vq86mr8kTR0, 8ABGCAx8Oig
summary: An analyzer is a website that shows what your mesh is doing. An observer is the radio that feeds it. Here is what each one does, what it shares, and what it takes to run one.
category: How-to
---

A MeshCore radio only knows what it hears. An analyzer puts together what many radios heard, so you can see where a message went, which repeaters carried it, and where it died. The radios that report in are called observers.

## The short version

- An **observer** is an ordinary MeshCore radio plugged into an always-on computer. A small program reads every packet the radio hears and uploads it over the internet. (New terms? See the [glossary](/glossary).)
- An **analyzer** is the website that collects those uploads and draws them: live maps, packet lists, repeater statistics.
- The upload uses MQTT, a common messaging system for small devices. If someone asks "which MQTT server does your map use," this is what they mean.

Nothing about this changes how the mesh itself works. Radios still talk to each other by radio. The observer only listens and reports.

## What an analyzer shows you

- **Live traffic.** Messages drawn as lines hopping between repeaters, as they happen.
- **Packet traces.** One message followed across every observer that heard it, with signal strength at each.
- **Repeater health.** Which repeaters are being heard, how often, and by whom.
- **Path problems.** Repeaters that share the same ID byte, and places where messages stop.

That last one is why groups ask for more observers. An area with repeaters but no observer is dark on every live map, and nobody can see why a message didn't get through there.

## The analyzers you'll run into

**LetsMesh Analyzer** (analyzer.letsmesh.net). A shared, hosted analyzer that many U.S. groups point their observers at. Its onboarding page says observers can be repeaters, room servers or companions, that an observer can share as little as adverts only, and that it can stop sharing at any time.

**CoreScope.** An open-source analyzer a group hosts itself. It has a live map with replay of the last 24 hours, a packet feed, per-node statistics and an observer status page. Several groups in [our live maps list](/live-maps) run it.

**meshcore-mqtt-live-map.** An open-source live traffic map with animated routes. Many of the regional maps we list are built on it.

## What an observer shares, and what it can't

An observer uploads the packets it hears. That includes adverts, which carry a node's name and, if the owner set one, its location. It also includes channel traffic. Messages on the public channel and on hashtag channels can be read by anyone with the channel key, and analyzers such as CoreScope decode and display them. Treat those channels as public, because they are.

Direct messages are end-to-end encrypted. An observer can report that an encrypted packet went by. It can't read it.

## What you need to run one

1. **A MeshCore radio** that can stay plugged in. A repeater in a good spot is the usual choice, since it already hears a lot.
2. **An always-on computer.** The meshcoretomqtt project recommends a Raspberry Pi (Zero, 2, 3 or 4) or a similar Linux or Mac machine. It needs Python 3.11 or newer.
3. **Firmware with packet logging turned on.** The meshcoretomqtt instructions call for a repeater build with packet logging enabled, which is a build option and may not be in the standard download. Ask your group which build they use.
4. **Your area's three-letter code.** Observers tag their uploads with an airport-style code such as SEA or SFO, so analyzers can sort traffic by region. Your group will tell you which one to use.

## Setting it up

1. **Ask your local group first.** They'll tell you which analyzer and server they use, the region code, and which firmware build. [Find your group](/near-me).
2. **Flash and configure the radio** as a normal repeater with your region's radio settings. [How to flash](/blog-how-to-flash-meshcore-firmware).
3. **Connect it by USB** to the Pi or computer.
4. **Install meshcoretomqtt.** The project has a one-line installer that sets up a background service and walks you through choosing a server. It includes ready-made settings for the LetsMesh servers.
5. **Check that you appear.** Open the analyzer and look for your node in its observer list.

If you'd rather join the LetsMesh analyzer directly, its [onboarding page](https://analyzer.letsmesh.net/observer/onboard) has separate instructions for repeaters, room servers and companions. You have to accept its usage notice before it shows them.

## Running your own analyzer

If your area has no map at all, CoreScope and meshcore-mqtt-live-map are both free to host. Both are on our [software page](/software) with the other mapping tools. You'll need a small server and someone willing to keep it running. Once it's up, [tell us](/add) and we'll list it on the live maps page.

## Sources

- [LetsMesh observer onboarding page](https://analyzer.letsmesh.net/observer/onboard), viewed November 28, 2026
- [meshcoretomqtt](https://github.com/Cisien/meshcoretomqtt)
- [CoreScope](https://github.com/Kpa-clawbot/CoreScope)
- [meshcore-mqtt-live-map](https://github.com/yellowcooln/meshcore-mqtt-live-map)
- [MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md)
