---
title: MeshCore sensor nodes: what they do and what it takes to build one
seo_title: MeshCore sensor nodes: what they do, how to build one
description: MeshCore sensor nodes send alerts, answer telemetry requests and take commands. What they can do, what building one takes, and a motion sensor example.
date: 2027-01-15
summary: Besides companions, repeaters and room servers, MeshCore has a fourth node type: the sensor. It can text you an alert, report readings and take commands. You can't download one ready-made, though. Here is why, and what building one involves.
category: How-to
---

Most MeshCore radios are companions (paired with your phone), repeaters (passing traffic along) or room servers (storing posts). There's a fourth type in the firmware: the **sensor node**. Picture a water tank level gauge, a gate alarm or a battery monitor on a remote site, reporting over the mesh where there's no cell signal.

## What a sensor node can do

The MeshCore lead firmware developer's introduction lists these features:

- **Alerts.** The node sends a direct message when a condition is met, such as "Battery is low". High-priority alerts retry until they're acknowledged, like any other message. Low-priority alerts go out once without waiting.
- **Telemetry on request.** Other nodes can ask for its current readings, such as temperature, voltage, distance or presence.
- **History.** It can keep a rolling log of readings in memory. Other nodes can ask for the minimum, maximum and average over a time range, for example battery voltage over the last 24 hours.
- **Commands.** You can add your own commands, such as `arm`, `disarm` or switching a relay, sent the same way as repeater commands.
- **Telemetry push.** Firmware 1.18.0 (October 2026) added subscriptions. A node can subscribe, and the sensor sends readings only when they change by a set amount, for example 2 degrees.

Who gets alerts is set by the node's access list. In the developer's motion sensor example, logging in with the admin password signs you up for alerts automatically.

## Why you can't just download one

Companions, repeaters and room servers come ready-made in the [web flasher](/blog-how-to-flash-meshcore-firmware). Sensor firmware doesn't. The developer's explanation: every sensor project is different, and covering them all would take thousands of builds. So the project ships a template, and you build your own.

That means some programming. If you have never compiled firmware, expect a learning curve.

## What building one takes

From the official introduction:

1. **Tools:** Visual Studio Code with the PlatformIO extension, and Git.
2. **The code:** clone the MeshCore firmware repository. The template is in `examples/simple_sensor`.
3. **A board target:** many boards already have a sensor build target, such as `Heltec_v3_sensor`. Otherwise you add one in the board's `variants` folder.
4. **Your sensors:** common chips are supported by switching them on with build flags. The post lists GPS, the AHT and SHT humidity sensors, the BME280, BMP280 and BME680 weather sensors, the INA219, INA226, INA260 and INA3221 power monitors, an infrared thermometer (MLX90614) and a distance sensor (VL53L0X), among others.
5. **Your logic:** most changes go in one file, `main.cpp`: when to alert, what history to keep, which custom commands to accept.

## A real example: the motion sensor

In November 2026 the developer published a worked example built on a 24 GHz human presence sensor (the LD2410S) wired to a Heltec board with four wires: power, ground, and serial in and out. His version:

- reports three values when asked: armed or not, motion detected or not, and distance in meters, plus the board's battery voltage
- sends a "Motion detected!" alert while armed
- accepts `arm` and `disarm` commands

The code is in a public fork with a ready build target (`Heltec_StickLite_Sensor`), so you can start from something that already works. He wrote that he plans to put solar-powered sensors like it around his house for intruder alerts.

## Reading a sensor

- **Standalone devices** running the Ripple firmware, such as a T-Deck, show sensors on the home screen. In the motion example, the cell gets an orange border while the sensor is armed and shows its last reading.
- **Home Assistant:** the [MeshCore integration](/blog-meshcore-home-assistant) can track sensor nodes like repeaters, and turn their readings into sensors and automations.
- **Over the CLI:** your custom commands work like any repeater command.

## Things to plan for

- **Airtime.** Every request and alert is radio traffic on a shared mesh. Push with a sensible minimum change beats polling every few minutes. The developer's notes on push say subscriptions time out and have to be renewed. When there's no direct path yet, push has to use a [region scope](/blog-meshcore-regions-and-path-hash) so it doesn't flood the whole mesh.
- **Power.** A sensor that's always on needs the same planning as a [solar repeater](/blog-solar-meshcore-repeater-parts-list). The motion example notes that one of the sensor's pins can wake a board that sleeps to save power.
- **History is in memory.** It's kept in a rolling buffer and is lost if the node restarts.
- **Access.** Firmware 1.19.0 (December 2026) added a read-only password (`set ro.password`) for repeaters and sensors. The CLI reference says these logins get full telemetry and subscriptions but no admin rights, and on a sensor they don't see its location.
- **Tell your group.** A new node type on a shared mesh is worth a heads-up, especially if it pushes data.

## Sources

- MeshCore blog: [Sensor Node Intro](https://blog.meshcore.io/2026/09/14/sensor-intro) (September 14, 2026) and [Motion Sensor Magic](https://blog.meshcore.io/2026/11/26/motions-sensors) (November 26, 2026), both by lead firmware developer Scott Powell, read December 8, 2026
- MeshCore release notes: [v1.18.0](https://blog.meshcore.io/2026/10/15/release-1-18-0) (sensor telemetry push) and [v1.19.0](https://blog.meshcore.io/2026/12/03/release-1-19-0) (read-only password for repeaters and sensors), read December 8, 2026
- MeshCore [payload format](https://docs.meshcore.io/payloads/) docs: telemetry, min/max/average and subscribe request types
- MeshCore [CLI reference](https://docs.meshcore.io/cli_commands/): `ro.password`
- [MeshCore for Home Assistant](https://meshcore-dev.github.io/meshcore-ha/docs/ha/installation) installation guide (tracking sensor nodes)
