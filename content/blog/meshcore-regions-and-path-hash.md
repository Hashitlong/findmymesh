---
title: MeshCore regions and path hash size: the two settings your group may ask you to change
seo_title: MeshCore regions and path hash size explained
description: What MeshCore regions (scopes) and 2-byte or 3-byte path hashes do, which firmware and app versions you need, and when to change them. From the official docs.
date: 2027-01-08
summary: Busy meshes are adding two newer settings: regions, which keep chatter local, and longer path hashes, which make repeaters easier to tell apart. Here is what each does and when to touch it.
category: How-to
---

Once your radio settings match the mesh (see the [U.S. radio settings post](/blog-meshcore-radio-settings-usa)), two newer settings can come up. Both need recent firmware, and both are things your local group decides together. Neither is something to change on your own.

- **Regions** (also called scopes) keep channel messages and other flood traffic inside an area instead of letting them spread across the whole mesh.
- **Path hash size** sets how many bytes identify each repeater in a message's path. 1 byte is the original. 2 or 3 bytes make repeaters easier to tell apart.

## Regions: keeping traffic local

### The problem they solve

Channel messages have no single destination, so they flood: every repeater that hears one passes it on. On a big, connected mesh, a chat in one city uses airtime in the next city too. Regions let a message say "this is for here" and let repeaters turn away messages meant for somewhere else.

### How it works

- **Repeater owners agree on region names** and add them to their repeaters. A repeater can carry several, so a mesh can have a big region (a city or a state) with smaller ones inside it, nested as deep as needed.
- **Users pick a scope per channel** in the app. When you send on that channel, the message carries the region tag. You still receive messages from anywhere.
- **Repeaters forward a scoped message only if they carry that region.** Repeaters on firmware 1.10.0 or newer won't pass on a scoped flood message for a region they don't know.
- **Unscoped messages still go everywhere.** By default, apps send channel messages with no scope. The MeshCore blog calls this the "null region" and writes it as `*`.

### Names

The rules from the MeshCore blog:

- lowercase letters, numbers and hyphens only
- at most 29 bytes
- unique within a mesh, and spelled exactly the same on every repeater

The `#` prefix used in early versions was dropped in January 2026, so region names no longer look like hashtag channels. One real example: Southwest Mesh in Arizona tells new users in its getting-started steps to use the region name `prc`.

### What you need

| Piece | Version |
|---|---|
| Repeater filtering by region | firmware 1.10.0 |
| Scan for regions near you, and no `#` prefix | firmware 1.12.0 |
| "Set Region Scope" menu on channel screens | MeshCore app 1.38.0 |
| Default scope for everything you send | firmware 1.15.0, app 1.43.0 |

The blog warns that repeaters older than 1.10.0 don't filter, so scoped messages can leak into other regions while those repeaters remain.

### For app users

1. Ask your group whether it uses regions, and which names.
2. Add the region in the app. The blog describes a scan that asks nearby repeaters which regions they carry, from firmware 1.12.0.
3. On a channel screen, use **Set Region Scope**. The channel title shows the scope you picked.
4. Optional: from app 1.43.0, **Experimental Settings** has a default scope. With it set, everything your companion floods (adverts, and direct messages before a path is known) uses that region unless a channel has its own scope. The blog suggests a large region that includes both you and the people you message.

### For repeater owners

The CLI reference has the full set of region commands. The basics:

```
region put sample-city
region put sample-west sample-city
region save
```

- `region put <name> [parent]` creates a region, optionally inside a bigger one. Since firmware 1.15.0, a new region allows flood traffic by default. Before that, you also had to run `region allowf <name>`.
- `region save` keeps the changes. Without it, they're gone at the next reboot.
- `region default <name>` (1.15.0 and newer) sets the region the repeater uses for its own adverts.
- `region denyf *` stops the repeater forwarding unscoped flood traffic. The blog said in January 2026 that this was not advised yet. A gentler option in the CLI reference is `set flood.max.unscoped 3`, which lets unscoped messages travel 3 hops but no further.

Repeaters near the edge of two regions should carry both, so messages from either side get through.

## Path hash size: telling repeaters apart

### The problem it solves

Every message carries a list of the repeaters it passed through. Originally, each repeater was named in that list by the first byte of its public key. The FAQ says one byte allows only 254 usable IDs, so on a big mesh many repeaters share one. The FAQ says this doesn't harm the mesh. Packets still get through. But tools like analyzers and live maps can't tell which repeater actually carried a message.

Firmware 1.14 added 2-byte and 3-byte IDs:

| Path hash size | Unique IDs (CLI reference) | Max hops |
|---|---|---|
| 1 byte (original) | 256 | 64 |
| 2 bytes | 65,536 | 32 |
| 3 bytes | 16,777,216 | 21 |

### The catch

Repeaters older than 1.14 forward only 1-byte packets. They silently drop 2- and 3-byte ones. So a message sent with a longer path hash dies at the first old repeater on its way.

### What the FAQ recommends

- **Repeaters on 1.14 or newer:** it's safe to set `set path.hash.mode 1` (2 bytes) or `2` (3 bytes). This changes only the repeater's own adverts, not what it forwards; a 1.14+ repeater forwards all three sizes either way. It helps maps tell repeaters apart, and it shows the group how many repeaters have updated.
- **Companions (your phone app):** keep the default 1 byte until the vast majority of repeaters in your area run 1.14 or newer. The setting is in the app under Settings, Experimental Settings (app 1.41.0 and newer).
- **Decide together.** The FAQ asks groups to agree on when to switch messages to 2 or 3 bytes.

In our directory, nine U.S. groups mention a path hash size in their published settings, most of them 2 bytes. Lehigh Valley Mesh says 2-byte is required. The app's Canada and Southern California presets set 3 bytes, while the main USA preset sets none. Your group's page will say if it has a standard.

## Which ones should you change?

- **New user:** neither, until your group says so. Get your radio settings right first.
- **Group asks for a region:** add it and set it on the channels they name.
- **Group moved to 2-byte paths:** change the app setting. If you run a repeater, update it to 1.14 or newer and set `path.hash.mode` to match.
- **Building a sensor:** telemetry push from a [sensor node](/blog-meshcore-sensor-nodes) relies on a region scope when there is no direct path, so set regions up first.
- **Repeater owner:** update the firmware first. Both features need it, and both work better the more repeaters around you have it. The [repeater cheat sheet](/blog-meshcore-repeater-setup-cli-commands) covers updating and the CLI.

## Sources

- MeshCore blog: [Region Filtering](https://blog.meshcore.io/2026/01/20/region-filtering) (January 20, 2026, with edits through February 20, 2026) and [Default Scope Region](https://blog.meshcore.io/2026/04/17/default-scope) (April 17, 2026), read December 8, 2026
- MeshCore [FAQ](https://docs.meshcore.io/faq/), section 3.9 (multibyte path hashes), read December 8, 2026
- MeshCore [CLI reference](https://docs.meshcore.io/cli_commands/): region management, `path.hash.mode`, `flood.max.unscoped`
- MeshCore app [preset list](https://api.meshcore.nz/api/v1/config), read December 8, 2026
- [Southwest Mesh](https://southwestmesh.org/) getting-started steps, read December 8, 2026; group settings from the [Find My Mesh directory](/directory)
