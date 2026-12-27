# Installing FLOH Glow

*English · [Deutsch](INSTALL.de.md)*

Takes about 15 minutes the first time.

## What you need

- A Samsung TV from 2022 or later. For 2020 and 2021 there is an experimental package. See
  [Supported TVs](SUPPORTED-TVS.md).
- A **Hue Bridge v2** (the square one) with colour lamps, in the same network as the TV.
- A computer or an Android phone in the same network, only for installing.
- A free Samsung account. The installer uses it to make the certificate your TV asks for.

## 1. Set up the lamps in the Hue app

In the Hue app open **Settings → Entertainment areas** and create one: choose the lamps around the TV and drag them to
where they really stand. FLOH Glow uses these positions, so a lamp on the left gets the left of the picture.

## 2. Switch on developer mode on the TV

1. Open **Apps** on the TV.
2. Press **1 2 3 4 5** on the remote. Without number keys use the number pad on screen.
3. Set **Developer mode** to **On**.
4. Under **Host PC IP** enter the address of the computer or phone you install from.
5. Restart the TV: hold the power key until it starts again.

## 3. Install the two files

Download from the [latest release](../../../releases/latest):

| File | What it is |
|---|---|
| `FLOH-Glow-service.tpk` | does the work in the background. For TVs from 2020 and 2021 take `FLOH-Glow-service-2020-2021.tpk` instead. |
| `FLOH-Glow.wgt` | the app you see on the TV |

1. Get [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung/releases) (Windows, Mac, Linux, Android) and
   choose your TV.
2. Install the `.tpk` as your own file. The first time you sign in with your Samsung account.
3. Install the `.wgt` the same way.

The files cannot be copied to the TV directly: Samsung TVs only take apps signed for that one TV, and Apps2Samsung does
the signing.

## 4. Connect the bridge

1. Open **FLOH Glow** on the TV. It is under **Apps**.
2. The address of your Hue Bridge should already be there. If not, enter it. The Hue app shows it under **Settings →
   Bridge settings**.
3. Choose **Connect**, then press the round button on the bridge. You have 60 seconds.
4. Choose your entertainment area.

![Connecting the bridge](images/connect.png)

While the app is open the lamps show sample colours, so you can try the sliders. Press **Return** and they follow the
picture.

## Using it

| Key | Does |
|---|---|
| Up / Down | choose a control |
| Left / Right | change it |
| OK | switch on and off |
| Return | leave, the lamps keep following |

The same page opens on the phone at `http://<address of your TV>:8770`. You find the address on the TV under
*Settings → Connection → Network → Network status*.

<img src="images/phone.png" alt="The control page on the phone" width="280">

| Control | Does |
|---|---|
| Mode | *Film* stays true to the picture, *Sport* is quick, in *Music* the colours go round the room. Each mode keeps its own colour strength and speed. |
| Brightness | how bright the lamps may get |
| Colour strength | 100 % is the colour on screen, more is more colourful |
| Speed | from *Calm* to *Instant* |

## Updating and removing

**Before you update or remove it, switch "Lamps follow the TV" off.** If the service is stopped while it reads a
picture, the TV may hand out no more pictures until you unplug it for a minute.

Then install the new files over the old ones, or remove **FLOH Glow** (it is there twice: app and service).

## When something does not work

**The lamps stay dark after switching on the TV.** Open FLOH Glow once. It starts the service. Some TVs do not start
installed services by themselves.

**The app says the background service does not start.** Check that you installed both files, and the right `.tpk` for
the age of your TV.

**The lamps only follow menus, not films.** Open `http://<address of your TV>:8770/log`. If it says *no picture
capture* or *implementation not loaded*, your TV wants a **Partner** certificate: create it in Apps2Samsung and install
both files again.

**The lamps follow films, but not Netflix.** Your TV lacks the colour measurement that protected streams need. Nothing
can be done about that.

**"Stopped from the Hue app".** Another app took the lamps, for example Hue Sync. Switch FLOH Glow off and on.

Still stuck? [Open an issue](../../../issues) with your TV's model and the text from `/log`. It contains the name of
your entertainment area, but no keys.
