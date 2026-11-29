---
title: MeshCore repeater setup and CLI commands: a cheat sheet
seo_title: MeshCore repeater setup and CLI commands cheat sheet
description: MeshCore repeater setup commands in order, the full CLI command list by job, the default admin and guest passwords, and what only works over USB.
date: 2026-12-11
videos: axMCA7GTvt0, P1np2ykf6ww, rbx5Htf1mqk
summary: The commands you need to set up a MeshCore repeater, in the order to run them, then the rest grouped by job. Includes the default passwords and the settings that only work over USB.
category: How-to
---

A MeshCore repeater has no app screen of its own. You set it up by typing commands, or by using a web page that sends the same commands for you. This is the list, checked against the official CLI reference on November 28, 2026. The same commands work on room servers unless noted.

## Three ways to reach the command line

1. **USB, with a form.** Open config.meshcore.io, or click Repeater Setup on the flasher. It gives you fields for the common settings.
2. **USB, with a console.** Click Console on flasher.meshcore.io and type commands directly. A few commands only work this way. They're marked "USB only" below.
3. **Over the mesh.** In the MeshCore app, find the repeater in your contacts, log in with the admin password and open the command line. This works from anywhere the mesh reaches, but only after the radio settings are right.

You can't connect to a repeater over Bluetooth. Only companion firmware does that.

## First-time setup, in order

Run these over USB before the repeater goes anywhere.

```
set radio 910.525,62.5,7,5
set name Elm St Water Tower
set lat 35.5849
set lon -80.8101
password choose-your-own
set owner.info Your name or callsign|how to reach you
reboot
```

What each one does:

- `set radio` sets frequency (MHz), bandwidth (kHz), spreading factor and coding rate, in that order. The values shown are the U.S. recommended preset. Use what [your local group](/near-me) publishes if it's different. It needs a reboot to apply.
- `set name` is what people see. Name it for where it is. Names can be up to 23 bytes when a location is set, 31 without.
- `set lat` and `set lon` are optional, in decimal degrees. They let the repeater appear on maps.
- `password` changes the admin password. See the next section.
- `set owner.info` adds contact details. A `|` becomes a new line. Needs firmware 1.12 or newer.
- `reboot` restarts it so the radio settings take effect. It sends no reply.

After it comes back up, run `get radio` to confirm, then `advert` so the mesh learns about it.

## The default passwords

| Password | Default |
|---|---|
| Admin, on repeaters and room servers | `password` |
| Guest, on a repeater | blank |
| Guest, on a room server (the password people use to join) | `hello`, per the MeshCore FAQ |

Change the admin password with `password <new_password>` and the guest password with `set guest.password <password>`.

Anyone who knows the admin password can change your repeater's settings over the air. Change it before you deploy. The command echoes the new password back so you can check it. Write it down somewhere that isn't the repeater.

## Check on a repeater

| Command | What it shows |
|---|---|
| `ver` | Firmware version |
| `board` | Hardware name |
| `get radio` | Current frequency, bandwidth, spreading factor, coding rate |
| `get tx` | Transmit power in dBm |
| `neighbors` | Repeaters it has heard directly (the 8 most recent) |
| `discover.neighbors` | Looks for direct (zero-hop) neighbors |
| `clock` | Its current time, in UTC |
| `get public.key` | Its public key |
| `stats-core` | Battery, uptime, queue length. USB only |
| `stats-radio` | Noise floor, last signal readings, airtime. USB only |
| `stats-packets` | Packets received and sent. USB only |

## Adverts and the clock

| Command | What it does |
|---|---|
| `advert` | Sends an advert that other repeaters pass along |
| `advert.zerohop` | Sends an advert to direct neighbors only |
| `get flood.advert.interval` | How often it sends a flood advert on its own, in hours |
| `set flood.advert.interval <hours>` | Changes that, from 3 to 168 hours |
| `clock sync` | Sets the repeater's clock from the device you're connected with |

## Power and radio tuning

| Command | What it does |
|---|---|
| `set tx <dbm>` | Sets the LoRa chip's power, 1 to 22 dBm |
| `powersaving on` / `off` | Lets a repeater sleep between transmissions. Off by default. Repeaters only |
| `set agc.reset.interval 4` | The FAQ's fix for a repeater gone "deaf" from nearby interference |
| `tempradio <freq>,<bw>,<sf>,<cr>,<minutes>` | Tries different radio settings for a set time, then reverts. Not saved across a reboot |

Be careful with `set tx`. It sets the chip's power, not the final output. Boards with a built-in amplifier put out far more than the number you type, and the MeshCore docs warn that the wrong value can damage some of them or break the law where you live. Look up your board before raising it.

## Traffic control

Most people never need these. Your local group may ask you to set one or two.

| Command | What it does |
|---|---|
| `set repeat on` / `off` | Whether it relays at all. On by default for repeaters |
| `set flood.max <hops>` | Maximum hops for flood messages, up to 64 |
| `set flood.max.advert <hops>` | Maximum hops for adverts. Default 8 |
| `set path.hash.mode <0, 1 or 2>` | Size of the ID in this repeater's own adverts: 1, 2 or 3 bytes. Firmware 1.14 or newer |
| `set loop.detect <off, minimal, moderate or strict>` | Drops packets that appear to be looping. Firmware 1.14 or newer |
| `set dutycycle <percent>` | Caps airtime. Firmware 1.15 or newer |
| `region ...` | Region rules that limit how far regional traffic spreads. Use your group's instructions for these |

On path hash: analyzers are the websites that map a mesh's traffic ([how they work](/blog-meshcore-analyzers-and-observers)). The FAQ says it's safe to set repeaters on firmware 1.14 or newer to mode 1 or 2, and that longer IDs help analyzers tell repeaters apart. It only affects the repeater's own adverts, not what it forwards.

## Updates and the destructive ones

| Command | What it does |
|---|---|
| `start ota` | Puts the repeater in over-the-air update mode. [How to update](/blog-how-to-flash-meshcore-firmware) |
| `reboot` | Restarts. No reply is sent |
| `poweroff` or `shutdown` | Turns it off. No reply is sent |
| `get prv.key` | Shows the private key. USB only. Don't share it |
| `erase` | Factory reset. USB only. Wipes everything, including its identity |

Think twice before sending `poweroff` to a repeater on a tower. You can't send it a command to turn back on.

## Things that trip people up

- **Radio settings need a reboot.** `set radio` does nothing until you restart.
- **Set the radio before anything else.** Until the frequency matches your mesh, you can't reach the repeater over the air.
- **Saving a setting can turn off local adverts.** A new install sends a short-range advert every 2 minutes. The CLI reference says saving any setting resets that to off. To keep them, set a value yourself: `set advert.interval 60` (60 to 240 minutes).
- **A room server can repeat, but shouldn't.** `set repeat on` works on a room server, but the FAQ recommends running repeaters and room servers on separate devices.

## Sources

- MeshCore [CLI reference](https://github.com/meshcore-dev/MeshCore/blob/main/docs/cli_commands.md) and [FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md), read November 28, 2026
- [How to build a MeshCore repeater](/repeaters), our longer guide on placement, power and security
