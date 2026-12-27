# FLOH Glow

*English · [Deutsch](README.de.md)*

Your Philips Hue lamps follow the picture on your Samsung TV. The app runs on the TV itself: no extra box between
TV and console, no PC.

![FLOH Glow on the TV](docs/images/tv.png)

- **Follows what is on screen**: live TV, apps, menus. New colours about 25 times a second.
- **Three modes**: *Film* stays true to the picture, *Sport* is quick on every cut, in *Music* the colours go round
  the room.
- **Works from the sofa or the phone**: with the TV remote, or in any browser at `http://<your TV>:8770`.
- **Keeps running** when you close it, and gives the lamps back to the Hue app when you switch it off.
- **Free.** No ads, no subscription. The source code is not public.

## Will it run on my TV?

| Year | Status |
|---|---|
| **2024, QN90D** | Tested. FLOH Glow is made on this one. |
| 2022 to 2026, others | Good chances, but nobody has reported yet |
| 2020 and 2021 | Experimental package, nobody has reported yet |
| 2019 and older | No |

Details, and what is known about single models: **[Supported TVs](docs/SUPPORTED-TVS.md)**.
Tried it? [Tell us how it went](../../issues/new?template=tv-report.yml), good or bad.

You also need a **Hue Bridge v2** (the square one), colour lamps, and an entertainment area in the Hue app.

## Install

**[Step by step guide](docs/INSTALL.md)**. In short: switch on the TV's developer mode, install the two files of the
[latest release](../../releases/latest) with [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung), open
FLOH Glow and press the button on the bridge.

## Good to know

- Netflix, Disney+ and other protected streams never hand out a picture. There the TV only tells the colour of four
  spots on the screen, and the lamps follow those. TVs from 2020 and 2021 probably lack that, so the lamps stay dark.
- Music mode reacts to the picture, not to the sound.
- The control page has no password. Everyone in your Wi-Fi can open it.
- Nothing you watch leaves your home. The keys for the bridge stay on the TV. Only when it finds no
  bridge in your home network, it asks Philips' discovery service for the address.

## Credits

Reading the picture builds on [TizenAmbilight](https://github.com/RitwickVerma/TizenAmbilight) by Ritwick Verma, who
did the hard part. It drives WLED strips and is open source, have a look if you own one. The connection to the bridge is
encrypted with [BouncyCastle](https://www.bouncycastle.org/). Their licences: [THIRD-PARTY.txt](THIRD-PARTY.txt).

FLOH Glow is a private project. It has nothing to do with Samsung, Signify or Philips Hue; the names belong to their
owners.
