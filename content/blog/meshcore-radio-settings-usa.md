---
title: MeshCore radio settings in the USA: frequency, bandwidth, SF and CR, and what 28 local groups actually use
seo_title: MeshCore radio settings for the USA: what groups use
description: The U.S. MeshCore preset is 910.525 MHz, 62.5 kHz, SF7, CR5. What each setting means, and what the 28 U.S. groups that publish their settings use.
date: 2027-01-05
summary: Your radio can't hear the mesh unless its settings match. Here is the U.S. preset, what each number does, and the settings 28 local groups publish, including the few that differ.
category: How-to
---

Two MeshCore radios only hear each other if their radio settings match: frequency, bandwidth, spreading factor and coding rate. Get one wrong and your radio sits there hearing nothing, with no error message to tell you why.

## The short version

- The MeshCore app's **USA** preset is **910.525 MHz, 62.5 kHz bandwidth, spreading factor 7, coding rate 5**.
- Of the 28 U.S. groups in our directory that publish their settings, **25 use 910.525 MHz, 62.5 kHz and SF7**. Most of them use CR5.
- Three groups use something else. If you live near one of them, the default preset won't work for you.
- Always check what [your local group](/near-me) publishes before you change anything.

## What the four settings mean

**Frequency (910.525 MHz).** The channel everyone talks on. It sits in the 902 to 928 MHz band that U.S. LoRa radios use.

**Bandwidth (62.5 kHz).** How wide a slice of the band each transmission uses. The MeshCore FAQ says many regions moved to this "narrow" setting in October 2025, replacing the original wider, slower setup. Narrower signals fit between interference in the band, see a lower noise floor and get a better signal-to-noise ratio.

**Spreading factor (SF7).** How slowly each bit is sent. The FAQ compares it to two people talking in a noisy bar: far apart, you talk slowly (SF10); close together, you talk fast (SF7). Each step down roughly doubles how much data fits in the same airtime, but the signal gets easier to drown out.

**Coding rate (CR5).** How much error-correction data is added to each message. CR5 means 4/5: for every 4 bits of message, 5 are sent. CR8 means 4/8, which is twice the overhead but recovers from more corruption. The FAQ's advice: use CR5 for good, stable links, and try CR7 or CR8 if a link is weak and drops in and out. Some group pages write these as "4/5" instead of "5". It's the same thing.

Frequency, bandwidth and spreading factor have to match the mesh exactly. Coding rate is the one groups mix: three of the groups below publish CR5 for companions and CR8 for repeaters on the same mesh. If yours publishes one value, use it.

## What 28 U.S. groups actually use

We list radio settings for a group only when its own website, docs or organizer confirms them. In December 2026, 28 of the 102 groups in the directory had confirmed settings.

| Settings | Groups | Who |
|---|---|---|
| 910.525 MHz / 62.5 kHz / SF7 / CR5 | 18 | Most groups, from Alabama to Washington |
| Same, but CR5 for companions and CR8 for repeaters or weak links | 3 | TennMesh, VAMesh, MeshCore TX |
| 910.525 MHz / 62.5 kHz / SF7 / **CR7** | 2 | Southwest Mesh (AZ), Four States Mesh Radio (TX/AR) |
| 910.525 MHz / 62.5 kHz / SF7 / **CR8** | 2 | Nebraska Mesh, WNY MeshCore (NY) |
| **911.0 MHz** / 62.5 kHz / SF7 / CR5 | 1 | NV Mesh (Nevada) |
| 910.525 MHz / **500 kHz / SF10** / CR5 | 1 | Lehigh Valley Mesh (PA/NJ) |
| **919.500 MHz / 500 kHz / SF10** / CR5 | 1 | Philly Mesh (PA) |

What stands out:

- **Frequency, bandwidth and SF are close to universal.** 25 of 28 groups match the app preset on all three.
- **Coding rate varies more.** Seven groups use or recommend CR7 or CR8 for some or all radios.
- **Eastern Pennsylvania is different.** Philly Mesh and Lehigh Valley Mesh both use 500 kHz bandwidth with SF10, and Philly is on a different frequency. A radio on the national preset won't hear either one.
- **Nine groups also mention path hash size**, a newer setting for how repeaters are identified in a message's path. The next post in this series covers it.

Every group's settings are on its page in the [directory](/directory) and on [your state's page](/states).

## Other presets in the app

The MeshCore app gets its preset list from a server, so the list can change without an app update. When we read it in December 2026, it had two U.S. entries and one for Canada:

- **USA**: 910.525 MHz / SF7 / 62.5 kHz / CR5
- **USA - Southern California**: 927.875 MHz / SF7 / 62.5 kHz / CR5, with 3-byte path hashes
- **Canada**: the same radio settings as USA, with 3-byte path hashes

The MeshCore docs call these presets suggestions. You can set anything your radio and the law allow, but a setting nobody else uses means nobody hears you.

## How to set them

**On a companion (phone app):** open the radio settings and pick the preset, or type the four values in. The [flashing guide](/blog-how-to-flash-meshcore-firmware) walks through this right after the flash.

**On a repeater or room server:** use the command line, over USB or remotely. The CLI reference format is `set radio <freq>,<bw>,<sf>,<cr>`. For the U.S. preset that's:

```
set radio 910.525,62.5,7,5
```

The reference says this needs a reboot to apply. It also lists the firmware's built-in default as 869.618 MHz, which is a European frequency. A freshly flashed repeater that you never configured is on the wrong side of the world. More commands are in the [repeater cheat sheet](/blog-meshcore-repeater-setup-cli-commands).

**To test without committing:** `tempradio <freq>,<bw>,<sf>,<cr>,<minutes>` changes the settings for a set number of minutes and then goes back. It's handy for checking a neighboring mesh before you switch for good.

## If you still hear nothing

1. **Check all four numbers** against your group's page. One digit off is enough.
2. **Check the coding rate** if your group uses CR7 or CR8.
3. **Reboot the repeater** after `set radio`.
4. **Send an advert** and ask in your group's chat whether anyone saw it.
5. **Check the map.** [map.meshcore.io](https://map.meshcore.io) and the [live maps](/live-maps) show whether there are repeaters near you at all.

## Sources

- MeshCore [FAQ](https://docs.meshcore.io/faq/), sections 2.3 (frequencies and the narrow presets) and 5.1 (BW, SF and CR), read December 8, 2026
- MeshCore [radio presets](https://docs.meshcore.io/radio_presets/) page and the app's [preset list](https://api.meshcore.nz/api/v1/config), read December 8, 2026
- MeshCore [CLI reference](https://docs.meshcore.io/cli_commands/): `set radio`, `tempradio`
- Group settings: each group's own website, docs or organizer, as cited on its page in the [Find My Mesh directory](/directory), last checked between November and December 2026
