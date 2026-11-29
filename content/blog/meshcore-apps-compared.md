---
title: MeshCore apps compared: phone, web, desktop, T-Deck and command line
seo_title: MeshCore apps compared: phone, web, desktop and CLI
description: Every way to use MeshCore compared: the official phone, web and desktop app, T-Deck firmware and the command line. What each costs and what it needs.
date: 2026-12-15
videos: hdri8JJZtAw, PeThXmxLE4k
summary: There is one official app, and it runs almost everywhere. Here is what it does on each platform, what costs money, and when you'd want the T-Deck firmware or a command line instead.
category: How-to
---

A MeshCore radio does the radio work. Something else has to show you the messages. For most people that is the official app on a phone, but it isn't the only choice, and a few of the differences matter before you buy a radio.

## The short version

| You want | Use | Needs |
|---|---|---|
| To message from your phone | The official MeshCore app | A radio with Companion Bluetooth firmware |
| To message from a computer | The same app for Windows, Mac or Linux, or the web app | A companion radio, by Bluetooth or USB |
| No phone at all | T-Deck firmware | A LILYGO T-Deck or similar device with its own screen |
| A terminal, scripts or automation | meshcore-cli | A companion radio and Python |
| To manage a repeater | The official app's remote management, or a USB cable | The repeater's admin password |

## The official app

The MeshCore app is written by Liam Cottle. One app covers Android, iPhone, iPad, Windows, Mac, Linux and the web.

- **Phones and tablets:** on Google Play and the App Store. It connects to your radio over Bluetooth.
- **Windows, Mac and Linux:** downloads are linked from meshcore.io.
- **Web:** runs in a browser at app.meshcore.nz, with nothing to install.

It does everything a companion needs: contacts, direct messages, channels, room servers, the map, radio settings, and remote management of repeaters and room servers over the mesh.

**What costs money.** The MeshCore FAQ describes the phone app as freemium. Messaging is free. On Android and iPhone, remote management of repeaters and room servers has a wait timer that a one-time in-app purchase removes. The FAQ says the Windows and Mac versions are fully unlocked and free.

**Is it open source?** No. The MeshCore firmware is open source under the MIT license, but the FAQ says the official app is not. An older web client by the same author is open source, though its own page says it is no longer updated.

## Which firmware goes with which app

The app only talks to a radio running companion firmware, and there are two kinds:

- **Companion Bluetooth** for phones. This is the one most people want.
- **Companion USB** for a radio that stays cabled to a computer. It can't use Bluetooth.

The MeshCore FAQ's first answer to "my radio isn't showing up over Bluetooth" is that it was flashed with the USB version. [How to flash the right one](/blog-how-to-flash-meshcore-firmware).

## T-Deck firmware: no phone needed

Devices with their own screen and keyboard, such as the LILYGO T-Deck, can run firmware that is the whole app. You read and type on the device itself.

The FAQ says this firmware is free to download and use for messaging, repeaters and room servers. An optional unlock, listed at $10 per device, adds deeper map zoom and remote server administration. Like the phone app, it is not open source.

If you want a radio that works with the phone off or dead, this is the route. Our [gear page](/gear-i-use) covers the T-Deck Plus.

## meshcore-cli: the command line

meshcore-cli is an official, open-source tool that talks to a companion radio from a terminal, over Bluetooth, TCP or serial. It installs with one command:

```
pipx install meshcore-cli
```

It has an interactive mode for chatting and for logging in to repeaters, and every command can also be run from a script. It also has a repeater mode for working on a repeater over a serial cable. If you want to automate anything, start here.

## Community tools worth knowing

None of these replace the official app for everyday messaging. They add things it doesn't do. Each is run by volunteers, not by the MeshCore project.

- **MeshMonitor:** a web dashboard for watching the nodes on a mesh.
- **Remote Terminal for MeshCore:** a remote client with packet capture, bots and MQTT.
- **MeshCore Insights:** a desktop dashboard with a live map and node analysis.
- **MeshCoreScanner:** an iPhone app that maps repeater coverage as you drive.
- **MeshCore Signal Tester:** an Android signal monitor with signal charts.
- **meshcore-ha:** the Home Assistant integration.

All of them are linked from our [software page](/software), which we recheck every month.

## What to pick

- **One radio and a phone:** flash Companion Bluetooth and install the official app. Nothing else is needed.
- **A radio that lives on your desk:** the desktop app or the web app.
- **A go-bag radio that works alone:** a T-Deck with its own firmware.
- **Running repeaters:** the official app for remote management, plus a USB cable and the [command cheat sheet](/blog-meshcore-repeater-setup-cli-commands) for first-time setup.

## Sources

- [MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md), sections 1.1, 2.2, 4.9, 5.7 and 5.15, read November 28, 2026
- [meshcore-cli](https://github.com/meshcore-dev/meshcore-cli) and the older [MeshCore Web client](https://github.com/liamcottle/meshcore-web)
- [meshcore.io](https://meshcore.io/)
