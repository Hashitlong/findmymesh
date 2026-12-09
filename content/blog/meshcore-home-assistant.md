---
title: MeshCore and Home Assistant: watch your repeaters and get mesh messages at home
seo_title: MeshCore Home Assistant integration: setup, limits
description: Connect a MeshCore companion radio to Home Assistant: repeater battery and health, mesh messages and automations. What you need, setup and limits.
date: 2027-01-12
summary: A spare companion radio plugged into Home Assistant can watch your repeaters' batteries, log mesh messages and trigger automations. Here is what it takes, how to set it up, and how to keep it from crowding the mesh.
category: How-to
---

If you run a repeater on a roof or a hill, you want to know when its battery is sagging before it goes quiet. If you already use Home Assistant, the MeshCore integration can tell you, along with a lot more.

## What it is

**MeshCore for Home Assistant** is a custom integration from the MeshCore developers' GitHub organization (meshcore-dev). It connects Home Assistant to a **companion radio** over USB, Bluetooth or the network. That radio is Home Assistant's own node on the mesh: it sends and receives for it.

With it you can:

- **Track repeaters, room servers and sensor nodes:** battery voltage, uptime, airtime, noise floor, signal of the last packet, message counts and more, as normal Home Assistant sensors.
- **Watch the companion itself:** battery, radio settings, and optional diagnostics. The docs say diagnostics queries go to the companion only and use no airtime on the mesh.
- **Send and receive messages** on channels and as direct messages, and trigger automations from incoming ones.
- **Upload to maps:** optionally send the repeater adverts your companion hears to [map.meshcore.io](https://map.meshcore.io), or packets to up to 6 MQTT servers for [analyzers](/blog-meshcore-analyzers-and-observers).

It is not part of Home Assistant itself. You install it through HACS, the community store.

## What you need

- **Home Assistant 2025.6.0 or newer.**
- **A companion radio you can dedicate to it**, flashed with the companion firmware for how you'll connect it (USB, Bluetooth or WiFi). The docs say Bluetooth companion firmware does not answer over USB, so flash the right one. It will sit plugged in next to Home Assistant, so it doesn't need a screen or a battery. For boards, see [the gear guide](/gear) or [best companion radios](/blog-best-meshcore-companion-radios).
- **A way to connect it:**
  - **USB:** a port on the Home Assistant machine. The docs rate USB and TCP as better tested than Bluetooth.
  - **Bluetooth:** a Bluetooth adapter directly on the Home Assistant machine. A Bluetooth proxy does not work with PIN pairing.
  - **Network (TCP):** a companion on WiFi firmware, or a TCP bridge. Default port 5000.
- **Radio settings that match your mesh.** Same as any radio: see [U.S. radio settings](/blog-meshcore-radio-settings-usa).

## Setup

From the integration's installation guide:

1. In HACS, open the three-dot menu, choose **Custom repositories**, and add `https://github.com/meshcore-dev/meshcore-ha` as type **Integration**.
2. Search for **MeshCore**, download it, and restart Home Assistant.
3. Go to **Settings > Devices & services > Add Integration** and choose **MeshCore**.
4. Pick the connection type and fill in the form. For USB that's the port, such as `/dev/ttyUSB0` or `/dev/ttyACM0`, at 115200. The connection has to complete within 10 seconds, or you get "Failed to connect".
5. Open the new device and check that **Node Status** says online, and that frequency, bandwidth and spreading factor match your mesh.

Each entry connects to one companion. For two companions, add the integration twice.

## Track a repeater

The docs' first-steps guide does this in two parts:

1. **Add the repeater as a contact.** Wait for the companion to hear the repeater's advert, find it in Developer Tools under States, and add it with the integration's `add_contact` command.
2. **Track it.** In the integration's **Configure** menu, choose **Add Repeater Station**, pick the repeater and enter its password (blank if it allows access without one). Keep the default refresh of 7,200 seconds (2 hours).

You get a device for the repeater with its sensors. They stay unavailable until the first status reply arrives. Every poll is a radio request over the mesh, so the guide says not to set a shorter interval unless you need it.

From there, a low-battery alert is an ordinary Home Assistant automation on the repeater's battery sensor.

## Messages and automations

Incoming messages fire a `meshcore_message` event in Home Assistant, which an automation can turn into a phone notification. The first-steps guide includes a working example.

Two warnings from the docs:

- **Don't test on the Public channel.** Every node in the mesh gets it, and it uses everyone's airtime. Make a private channel for tests (see [channels explained](/blog-meshcore-channels-explained)).
- **Don't change channel 0.** If its key changes, the companion can't use the Public channel anymore.

If you also want to read messages on your phone through the same companion, the docs say to turn off **Retrieve queued incoming messages** in the integration's Global Settings. Repeater monitoring keeps working.

## Be a good neighbor on the mesh

The airtime is shared. Every poll Home Assistant sends is radio traffic, and a poll to a repeater with no known route floods through every repeater in range. The integration's docs say this plainly: uncontrolled polling from one installation can congest a busy mesh.

Version 3.0 added a **Mesh Traffic Policy** to stop that. New installs get the "Governed" policy, which:

- caps flood requests at a burst of 10, refilling at 30 an hour
- gives requests over a known route a bigger budget, because only the repeaters on that route repeat them
- fixes a broken route right away instead of flooding again and again
- backs off from nodes that don't answer, and stops polling a node after 120 hours with no reply

The docs report a test on a busy mesh in September 2026: one installation using its full flood budget added about 2% to a channel load of 22%. Keep the default intervals, track only the repeaters you look after, and use "Data only" contact mode on a big mesh. Otherwise every node your companion hears becomes its own Home Assistant entity.

## Good to know

- **Map uploads** need companion firmware built with private key export turned on (`ENABLE_PRIVATE_KEY_EXPORT=1`), which may not be in the standard download.
- **Secrets stay out of logs** unless you turn on "Expose Node Secrets in Events". The docs warn against that on any system other people can read.
- **Sensor nodes** are a separate MeshCore node type for things like a water tank level. The integration can track them like repeaters. See [sensor nodes: what they do and what it takes to build one](/blog-meshcore-sensor-nodes).
- **Dashboards:** the docs point to a community Lovelace card, meshcore-card, for node data.

## Sources

- [MeshCore for Home Assistant](https://github.com/meshcore-dev/meshcore-ha) README, and its documentation: [Installation](https://meshcore-dev.github.io/meshcore-ha/docs/ha/installation), [First steps](https://meshcore-dev.github.io/meshcore-ha/docs/ha/first-steps), [Mesh Traffic Policy](https://meshcore-dev.github.io/meshcore-ha/docs/ha/traffic-policy), [Sensors](https://meshcore-dev.github.io/meshcore-ha/docs/ha/sensors) and [Messaging](https://meshcore-dev.github.io/meshcore-ha/docs/ha/messaging), all read December 8, 2026
