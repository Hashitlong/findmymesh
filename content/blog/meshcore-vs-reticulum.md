---
title: MeshCore vs Reticulum: a messaging mesh and a networking stack
seo_title: MeshCore vs Reticulum: which off-grid network fits you
description: MeshCore vs Reticulum compared from each project's own docs: what each is built for, the hardware it runs on, how it routes, and which one fits your use.
date: 2026-12-22
videos: 2YdCtrmKgWk
summary: People compare them because both do off-grid messaging over LoRa. They are built for different jobs. Here is what each project says about itself, side by side.
category: Comparisons
---

MeshCore and Reticulum both let you send encrypted messages over LoRa radios with no internet. That is where the overlap ends. One is firmware for a text-messaging mesh. The other is a general networking stack that happens to run over LoRa, among many other things. This comparison uses each project's own documentation.

## What each one is

**MeshCore** is firmware that runs on the LoRa radio itself. Its README describes it as lightweight multi-hop packet routing for embedded devices, and places it between Meshtastic, which it calls casual, and Reticulum, which it credits with advanced networking. You flash a radio, pair a phone, and message.

**Reticulum** describes itself as a cryptography-based networking stack for building local and wide-area networks from readily available hardware. It is a complete network stack that does not need IP. Messaging is one application that runs on top of it.

## Side by side

| | MeshCore | Reticulum |
|---|---|---|
| What it is | Firmware for LoRa radios | A networking stack; the reference version is written in Python |
| Where it runs | On the radio | On a computer, phone or single-board computer, with a radio attached |
| Radio links | LoRa | LoRa (through RNode radios), packet radio, serial lines, Wi-Fi, Ethernet, the internet and more |
| Who relays | Repeaters only. Companions never relay | Nodes set up as transport nodes |
| Main use | Text messaging: direct, channels and room servers | Anything: messaging, file transfer, pages, your own applications |
| Getting started | Flash a radio, install one app | Install software, configure interfaces, then pick an application |
| License | Firmware is MIT | Its own Reticulum License; the protocol is public domain |

## Hardware

MeshCore runs on the board by itself. A companion radio and a phone are a complete setup, and a repeater is a board, an antenna and power.

Reticulum needs a computer of some kind to run the stack. Its manual says it runs on practically any system with Python 3, including small boards like the Pi Zero. For LoRa it uses RNode, which the manual describes as an open platform, not one device: many popular LoRa boards can be turned into one, or you can buy one ready-made.

Many of the same boards can run either. A board runs one firmware at a time, though, so a radio flashed for MeshCore is not on a Reticulum network, and the two do not talk to each other over the air.

## Routing

MeshCore gives radios fixed roles. Its README says companion nodes do not repeat messages at all, which keeps traffic down. A first message floods through repeaters to find its destination; after that the sender uses the path it learned.

Reticulum's manual describes self-configuring multi-hop routing across mixed kinds of link. One Reticulum network can cross LoRa, packet radio and Wi-Fi at once. The manual's own example is a Raspberry Pi joined to a LoRa radio, a packet radio modem and a Wi-Fi network, with devices on each side reaching the others.

## Security

MeshCore encrypts direct messages end to end. Public and hashtag channels use known or guessable keys, so treat those as public. [How MeshCore channels work](/blog-meshcore-channels-explained).

Reticulum builds everything on encryption. Its manual lists forward secrecy for all communication types and says packets carry no source address, so the sender is not exposed to the network.

## Apps

MeshCore has one official app for phones, desktop and the web. [MeshCore apps compared](/blog-meshcore-apps-compared).

Reticulum has several programs built on its messaging format, LXMF. The manual lists Sideband for Android, Linux, macOS and Windows, and Nomad Network, a terminal program with messaging, file sharing and pages.

## Which one fits

Choose **MeshCore** if you want text messaging with people nearby, on cheap radios, with the least setup, and you want to join a network that may already exist where you live. Our [directory](/near-me) lists the U.S. groups.

Choose **Reticulum** if you want to build a network, not just join a chat: links over more than LoRa, bigger data than short texts, or your own applications. Expect to run a computer at each node and to do more configuration.

Plenty of people run both, on separate radios. If the real question is MeshCore or Meshtastic, that comparison is [here](/meshcore-vs-meshtastic).

## Sources

- [MeshCore README](https://github.com/meshcore-dev/MeshCore/blob/main/README.md) and [FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md), read November 28, 2026
- [Reticulum manual: What is Reticulum?](https://reticulum.network/manual/whatis.html), version 1.6.1
- [Reticulum manual: Communications Hardware](https://reticulum.network/manual/hardware.html) and [Programs Using Reticulum](https://reticulum.network/manual/software.html)
