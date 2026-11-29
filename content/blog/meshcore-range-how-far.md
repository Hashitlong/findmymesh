---
title: MeshCore range: how far it reaches and what decides it
seo_title: MeshCore range: how far it reaches and why
description: What sets MeshCore range: line of sight, antenna height, radio settings, power and repeaters. Includes a height-to-horizon table and how to check your own spot.
date: 2026-12-29
videos: 36P6zC7AB_w, Xqy5cRqZKdU
summary: There is no single range figure for MeshCore, and anyone who gives you one is guessing about your hills. Here is what actually sets it, and how to find out for your own location.
category: How-to
---

"How far does MeshCore go?" has an honest answer, and it is not a number. Two radios on hilltops can talk across a valley that two radios in basements a block apart can't cross. What follows is what decides it, in order of how much it matters.

## 1. Line of sight

MeshCore uses LoRa in the 902 to 928 MHz band. At those frequencies a signal travels in a nearly straight line. Hills, buildings and thick woods stop it or weaken it. If the two antennas can "see" each other, the link usually works. If something solid is in the way, more power rarely fixes it.

This is why every MeshCore guide says the same thing about repeaters: put them high. The MeshCore FAQ says to place a repeater high above ground, and our [repeater guide](/repeaters) collects the same advice from several U.S. groups.

## 2. Height

Even over flat ground the earth curves away. How far an antenna can see depends on how high it is. The standard rule of thumb for radio is:

distance to the horizon, in miles, is about 1.41 times the square root of the height in feet.

| Antenna height | Radio horizon |
|---|---|
| 6 ft (in your hand) | about 3.5 miles |
| 30 ft (a roof) | about 8 miles |
| 100 ft (a tower or tall building) | about 14 miles |
| 300 ft (a ridge above the valley floor) | about 24 miles |
| 1,000 ft (a mountain site) | about 45 miles |

For two stations, add their horizons together. A handheld at 6 feet talking to a repeater at 100 feet has roughly 3.5 plus 14, or about 17.5 miles, before the earth is in the way.

This is a ceiling for flat, open ground, not a promise. Terrain and buildings cut it down. Height here means height above the land around you, so a repeater on a ridge counts the whole ridge, not just its mast.

## 3. Radio settings

Every radio on a mesh has to use the same settings, so this is your group's choice, not yours. It still explains a lot.

The MeshCore FAQ lists the recommended U.S. preset as 910.525 MHz, a bandwidth of 62.5 kHz and spreading factor 7. The spreading factor is the trade-off: the FAQ compares it to two people in a noisy bar, where being far apart means talking slowly. A higher spreading factor reaches further and is slower. A lower one is faster and needs a stronger signal.

The U.S. preset sits at the faster end, with a narrow bandwidth. The FAQ's reasons are that a narrow signal fits between interference and gives a lower noise floor, and that transmissions are faster. The cost is some reach per hop, which is one more reason repeaters go up high.

## 4. Antenna, then power

A better antenna helps both ways: you are heard better and you hear better. More transmit power only helps one way. That is why Austin Mesh's advice, quoted in our repeater guide, is height first, then antenna, then power.

Power still counts. In open air, four times the power (6 dB more) roughly doubles the distance. Going from 22 dBm to 28 dBm is that kind of step. Which boards can do it, and what it costs in battery, is in [transmit power vs power draw](/board-power). The antenna side is in [915 MHz antennas for MeshCore](/blog-915-mhz-antennas-for-meshcore).

## 5. Repeaters and hops

One radio's reach is not the mesh's reach. Repeaters pass messages along, and the firmware allows up to 64 hops. The MeshCore FAQ adds that real meshes rarely get near that, because timing and conditions get harder with every hop.

So the practical question isn't "how far does my radio go," it's "can my radio reach a repeater." If it can, your messages go wherever the mesh goes.

## How to find out for your spot

- **Look at a coverage map.** Many regions have maps of where signals have actually been measured. Our [live maps page](/live-maps) lists them and labels which ones show coverage.
- **Check the terrain before you climb.** MeshPeaks draws what a spot can see on real terrain, with an elevation profile to any other point. It's on our [software page](/software).
- **Ask the people already on the air.** [Your local group](/near-me) knows which repeaters cover which neighborhoods.
- **Try it.** Send a message on a test channel and see whether it reports that a repeater heard it. [How channels work](/blog-meshcore-channels-explained).

## Sources

- MeshCore [FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md), sections 2.3, 2.5 and 5.1, read November 28, 2026
- [How to build a MeshCore repeater](/repeaters), for the placement advice and its sources
- The radio horizon rule of thumb is the standard 4/3-earth formula used in radio planning
