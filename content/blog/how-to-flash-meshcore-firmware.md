---
title: How to flash MeshCore firmware with the web flasher (U.S. settings included)
seo_title: How to flash MeshCore firmware (web flasher, U.S. settings)
description: Flash MeshCore with the web flasher: each step, the U.S. radio settings to apply afterward, updating without wiping the radio, and fixes when it fails.
date: 2026-12-04
videos: ems9_XvdPX8, axMCA7GTvt0
summary: Flashing MeshCore takes a USB cable, a desktop browser and about ten minutes. Here is each step, the U.S. radio settings to apply afterward, and how to update later without wiping the radio.
category: How-to
---

MeshCore firmware goes onto a radio from a web page. There is nothing to install on the computer. This guide follows the official web flasher as it looked on November 28, 2026, when the newest firmware was v1.18.0.

## What you need

- A supported LoRa radio. For the U.S., buy the 915 MHz version. The flasher's device list is the list of what's supported. Our [devices page](/gear) shows where to buy them.
- A USB cable that carries data. A charge-only cable is the most common reason a board doesn't show up.
- A desktop or laptop running Chrome or Edge. The flasher talks to the board through the browser's serial port support, which phones and Safari don't have.

## Pick the right role first

Every MeshCore radio runs firmware for one job. The flasher asks which one you want:

| Role | What it's for |
|---|---|
| Companion Bluetooth | Your personal radio. Pairs with the MeshCore app on your phone. Most people want this one. |
| Companion USB | Same job, but connects to a computer by cable and can't use Bluetooth. |
| Repeater | Relays traffic for everyone else. Set up over USB or over the mesh, not from the app's Bluetooth screen. |
| Room Server | A small bulletin board that stores posts for people to read later. |

If your companion doesn't show up over Bluetooth after flashing, the MeshCore FAQ's first suggestion is to check that you flashed Companion Bluetooth and not Companion USB.

## Flash it

1. Go to **flasher.meshcore.io** in Chrome or Edge.
2. Choose your device. Type in the Filter box to find it.
3. Choose the role.
4. Leave the version on the newest one unless your local group asks for a specific version.
5. Plug the radio in by USB.
6. Click **Flash!** and pick the radio's port when the browser asks.

What happens next depends on the chip in the board.

**ESP32 boards** (Heltec V3 and V4, T-Deck, T-Beam, Station G2): the screen has an **Erase device** option and the **Flash!** button. The usual advice is to erase a board that last ran other firmware, such as Meshtastic, and to leave erase off when you're updating MeshCore.

**nRF52 boards** (RAK4631, Heltec T114, T1000-E, Wio Tracker L1 Pro, T-Echo): the screen has **Enter DFU mode**, **Erase Flash** and **Flash!** buttons. Click Enter DFU mode first unless you put the board in that mode by hand. The flasher says so on the page.

For a T-Deck, the MeshCore FAQ gives these steps to get into flashing mode: turn the device off, connect USB, hold the trackball down, turn the device on, and let go when the computer makes its USB connection sound.

## Don't erase when you're only updating

A full erase wipes the radio's identity: its key, name, contacts and settings. Other radios will see it as a brand-new node. Erase when you're coming from different firmware or when the radio is misbehaving. Otherwise flash over the top.

## After flashing a companion

New to MeshCore? The [getting started guide](/start) walks through the app from first pairing to first message. The short version:

1. Open the MeshCore app and tap Connect. Pick the device named MeshCore followed by a few characters.
2. Enter the PIN on the radio's screen. If the radio has no screen, the default is 123456.
3. Set your name.
4. In radio settings, choose the U.S. preset. The MeshCore FAQ lists the USA/Canada recommended preset as 910.525 MHz, 62.5 kHz bandwidth, spreading factor 7, coding rate 5.

Some areas use something else. Southern California has its own preset on 927.875 MHz, for example. Check what [your local group](/near-me) publishes before you assume.

## After flashing a repeater or room server

These don't pair with the app over Bluetooth. Configure them by USB:

- The flasher's **Repeater Setup** button opens the USB configuration page (config.meshcore.io). Set the name, the radio settings, the location and the passwords there.
- Or use the flasher's **Console** button for a command line.

Set the radio first. The CLI reference lists the firmware's default as 869.618 MHz, which is a European setting. In the console, the U.S. preset is:

```
set radio 910.525,62.5,7,5
reboot
```

Radio changes only take effect after the reboot. Then change the admin password, which ships as the word `password`. The [repeater command cheat sheet](/blog-meshcore-repeater-setup-cli-commands) has the full setup sequence, and the [repeater guide](/repeaters) covers placement and power.

## Updating later

**By USB:** the same steps as above, with erase off. Your identity and settings stay.

**Over the air, nRF52 boards:** the FAQ's method uses Nordic's free nRF Device Firmware Update app. Download the ZIP version of the firmware from the flasher. In the MeshCore app, log in to the repeater as admin, open the command line and send `start ota`. Then pick the ZIP and the device in the Nordic app and upload. Companions need firmware v1.15 or newer to update this way.

**Over the air, ESP32 boards:** download the non-merged .bin from the flasher. Send `start ota` to the repeater. It starts a Wi-Fi hotspot called MeshCore OTA. Join it, open 192.168.4.1/update in a browser and upload the file.

**Install OTAFIX before a board goes on a roof.** On some nRF52 boards the factory bootloader can't do Bluetooth updates at all. The flasher shows a warning on those boards, the Wio Tracker L1 Pro among them, and recommends the OTAFIX bootloader. OTAFIX also falls back to update mode if an update fails partway, so a bad upload doesn't mean a ladder.

## When it goes wrong

- **The board isn't in the port list.** Try a different cable first, then a different USB port. On nRF52 boards, click Enter DFU mode and look again.
- **"Failed to open serial port" on Linux.** The FAQ's fix is to give your user access to the port: `sudo setfacl -m u:$USER:rw /dev/ttyUSB0` (your port name may differ).
- **An nRF52 board seems corrupted.** The FAQ's recovery: in the flasher choose the device and Companion Bluetooth, click Enter DFU mode, click Erase Flash, then Flash!. You'll need to remove the old Bluetooth pairing on your phone and pair again.
- **The radio boots but won't respond normally.** Since firmware 1.7.0 there is a rescue mode. On boards with a user button, hold the button within 8 seconds of power-up, then use the flasher's Console.

## Sources

- [MeshCore web flasher](https://flasher.meshcore.io/), as viewed November 28, 2026
- [MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md) and [CLI reference](https://github.com/meshcore-dev/MeshCore/blob/main/docs/cli_commands.md)
- [OTAFIX bootloader](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX)
