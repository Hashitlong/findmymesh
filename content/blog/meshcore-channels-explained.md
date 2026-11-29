---
title: MeshCore channels explained: public, hashtag and private
seo_title: MeshCore channels explained: public, hashtag, private
description: How MeshCore channels work: the public channel, hashtag channels like #test, and private channels. Who can read each one, how to join, and how far they travel.
date: 2026-12-18
videos: wdQ6CvAJTXY, cqCtyrPX2Yc
summary: MeshCore has three kinds of channel, and only one of them is private. Here is how each works, how to join one, and why your message may not travel as far as you expect.
category: How-to
---

A direct message in MeshCore goes to one person. A channel is a group chat: everyone on the channel who is in range gets the message. There are three kinds, and the difference between them is who holds the key.

## The three kinds

| Channel | Who can read it | Use it for |
|---|---|---|
| Public | Anyone. The key is published | Saying hello, finding out who is around |
| Hashtag, such as #test | Anyone who knows or guesses the name | Topics and local groups that don't need privacy |
| Private | Only people you gave the key to | A family, a team, a neighborhood |

## The public channel

Every MeshCore app comes with a channel called Public. Its key is the same for everyone and is printed in the MeshCore docs:

```
8b3387e9c5cdea6ac9e5edbaa115cd72
```

The T-Deck firmware takes the same key in a different format: `izOH6cXN6mrJ5e26oRXNcg==`. The FAQ points out that the third character is a capital letter O, not a zero.

Because the key is public, so is everything said there. Live maps and analyzers decode public channel traffic and show it on the web. Don't post anything on Public that you wouldn't post on a town notice board.

## Hashtag channels

A hashtag channel has a name that starts with #, like #test or #weather. There is no key to share, because the key is worked out from the name. The MeshCore docs give the method: the first 16 bytes of the SHA-256 hash of the name. Anyone who types the same name gets the same key and lands in the same channel.

That makes hashtag channels easy to join and not private. The docs say so directly: the traffic is encrypted on the air, but anyone who knows or guesses the name can read it, and hashtag channels should not be treated as private.

Many local groups use them for topics, and #test is a common place to send a test message without cluttering Public. Ask [your local group](/near-me) which ones they use.

## Private channels

A private channel uses a random 16-byte key. Only people who have the key can read the messages. You create the channel in the app and share its key with the people you want in.

The usual way to share is a QR code or a link. The link format is in the MeshCore docs:

```
meshcore://channel/add?name=<name>&secret=<32 hex characters>
```

Two things to know:

- **The key is the membership list.** Anyone who gets the QR code or link is in. To remove someone, make a new channel with a new key and share it with everyone else.
- **Share it in person or over something you trust.** Posting the QR code in a public chat makes the channel public.

## Channels flood, so they don't always reach

A direct message learns a path and then follows it. A channel message can't, because it has no single destination. The MeshCore FAQ says group channels always flood: every repeater that hears the message passes it along.

That has limits, and repeater owners set them:

- **Hop limits.** A repeater can refuse to pass flood traffic beyond a set number of hops (the `set flood.max` setting).
- **Regions.** Newer firmware lets a mesh tag traffic with a region so it stays local, and lets repeaters turn away traffic from outside. A channel link can carry a region with it; the docs say the app supports that from version 1.47.0.

So if a channel message doesn't reach a friend three counties away, it may be working as designed. Busy meshes limit flooding on purpose, to keep the air clear for everyone. The repeater side of this is in the [command cheat sheet](/blog-meshcore-repeater-setup-cli-commands).

## Channels or a room server?

A channel only reaches radios that are on and in range at that moment. If your radio was off, the message is gone. A room server stores posts so people can read them later. For a group that isn't all online at once, a [room server](/blog-meshcore-room-server-hardware) is the better tool.

## Good habits

- Keep messages short. The companion protocol docs give a limit of 133 characters per message.
- Use a hashtag channel, not Public, for testing.
- Use a private channel for anything about where you are or when you'll be away.
- Remember that adverts are separate from channels: your node's name, and its location if you set one, are visible to anyone who hears it.

## Sources

- MeshCore [companion protocol](https://github.com/meshcore-dev/MeshCore/blob/main/docs/companion_protocol.md) (channel types) and [QR code formats](https://github.com/meshcore-dev/MeshCore/blob/main/docs/qr_codes.md), read November 28, 2026
- MeshCore [FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md), sections 5.5 and 5.6, and the [CLI reference](https://github.com/meshcore-dev/MeshCore/blob/main/docs/cli_commands.md)
- [CoreScope](https://github.com/Kpa-clawbot/CoreScope), for how analyzers decode channel traffic
