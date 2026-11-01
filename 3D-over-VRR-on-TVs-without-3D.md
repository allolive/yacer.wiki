CoreELEC already plays 3D on TVs and projectors that support 3D, in the HDMI
3D formats (frame packing, side-by-side, top-and-bottom), with whatever
glasses they use, active or passive. These builds add **3D over VRR**, for TVs
**without 3D**, with active shutter glasses:
the box shows the left and the right eye one after the other, and the glasses
close each lens in turn. It needs a TV with **HDMI 2.1 game VRR at 120 Hz or
more**. The output runs at four times the film's rate (95.904 Hz for a
23.976 fps film), each eye gets its own full 1080p picture, menus and
subtitles included.

It plays Blu-ray 3D (MVC, from a disc folder or ISO), side-by-side and
top-and-bottom films, in SDR or HDR10.

So far it is tested on **LG G3 and G5** TVs only.

On a TV or projector with HDMI 3D, CoreELEC's own 3D modes are used, and
Kodi does not offer 3D over VRR.

## What you need

- **The TV:** HDMI 2.1 with game VRR at 120 Hz or more, on the input the box
  is plugged into. A TV that also takes a faster 1080p (144, 165 or 240 Hz)
  draws each eye faster, which leaves less crosstalk; 3D over VRR uses it when
  the TV offers it.
- **A Raspberry Pi Zero W**, the first one (board v1.1), **not the Zero 2 W**.
  No SD card, nothing to install on it.
- **A micro-USB data cable.** Many micro-USB cables only charge: with one of
  those the Pi gets power but the box never sees it.
- **Bluetooth (RF) 3D glasses.** Recommended: **XPAND X105-RF-X1** and
  **Hi-Shock RF Pro**. Infrared glasses do not work with the Pi.

## 1. Set up the TV

On the TV, for the HDMI input the box is on:

- Turn on the input's full HDMI 2.1 bandwidth (often called *HDMI Ultra HD
  Deep Colour*, *Input Signal Plus* or *Enhanced format*).
- Turn on **VRR** (also called *Game Optimizer*, *VRR & G-Sync*, *FreeSync*).
  On some TVs the faster 1080p modes only show up once this is on.

### Connecting the box: directly to the TV, sound over eARC

![Recommended: the AM9 Pro plugged directly into the TV, the AV receiver or soundbar on the TV's eARC port. Through a receiver, soundbar or splitter, the box only sees the modes that device passes on](images/connection-tv-earc.svg)

The box offers 3D over VRR only for what it sees of the TV, through whatever
sits between them. A device in the middle passes on only the modes it
supports itself: without VRR passthrough, Kodi does not offer *Active 3D for
VRR displays* at all.

3D over VRR works through an AV receiver, a soundbar or an HDMI splitter at
120 Hz, as long as it passes VRR through (turn VRR on in its settings too).

The faster 144 and 165 Hz modes give a better picture, with less crosstalk,
but those devices usually do not pass them on: for them, plug the box
**directly into the TV** and send the sound to the receiver or soundbar over
**eARC**, from the TV's HDMI eARC port.

### LG TVs

On an LG TV, set these while 3D plays: start the add-on's test pattern
(step 6) or a 3D film, then open *Settings > General > Game Optimizer*.

- **Game Optimizer**: on.
- In the *Game* section:
  - **VRR & G-Sync**: on.
  - **Quick Frame Transport**: off.
  - **AMD FreeSync Premium**: on or off, either works.
  - **144Hz Mode** / **165Hz Mode** (depending on the TV): on.
  - **ALLM**: on.

Then, still while 3D plays, choose a **picture mode** in *Settings > Picture*,
and turn the brightness up as far as the TV goes without distorting the
picture: shutter glasses let through only part of the light. On an LG G5,
**OLED Pixel Brightness 100**.

## 2. The add-on

The **Active 3D for 120 Hz VRR displays (allolive)** add-on drives the
glasses. It comes installed and enabled with these builds, and updates itself
from the *Allolive Repository*, the Pi's firmware with it.

## 3. Plug in the Pi

![One micro-USB data cable from the Pi's middle port, labelled USB, to one of the AM9 Pro's three USB 3.0 ports or its USB-C OTG port](images/pi-zero-to-am9-pro.svg)

The Pi has four ports: the microSD card slot at one end, and on one side
mini HDMI, **USB** in the middle, and PWR at the corner.

1. **Do not put a microSD card in the Pi.** It starts from the box over USB,
   and with a card in it, it would start from the card instead.
2. Plug the micro-USB end of the cable into the **middle port, labelled USB**.
   Leave HDMI and PWR empty: the USB port carries both power and data.
3. Plug the other end into any USB port of the AM9 Pro: one of the three
   USB 3.0 ports, or the USB-C (OTG) port on the other side, between the
   USB-C power input and HDMI, with a USB-C to micro-USB cable. The Pi is
   USB 2.0, so any of them is fast enough.

The add-on finds the Pi and starts it within a few seconds; the Pi's light is
steady once it runs, and blinks while 3D plays. *Add-ons > Active 3D for
120 Hz VRR displays* shows its state.

Put the Pi where the glasses can see it, within a few metres: a short USB
extension helps if the box sits behind the TV.

## 4. Turn on 3D over VRR in Kodi

The 3D settings are under the *Advanced* settings level: in *Settings*, click
the level at the bottom left until it says *Advanced* (or *Expert*).

1. *Settings > System > Display > Stereoscopic 3D > Preferred mode*: choose
   **Active 3D for VRR displays**.
2. *Settings > Player > Videos > Playback mode of stereoscopic 3D videos*:
   **Preferred mode** to start every 3D film in it, or **Ask** to
   choose each time.

When a 3D film starts, the output switches and Kodi says the rate it plays at,
for example *23.976 fps at 95.904 Hz*.

## 5. Pair the glasses

Start a 3D film, or select **Test glasses** in *Add-ons > Active 3D for
120 Hz VRR displays* to drive the glasses without one. Then, for each pair:

1. Hold the glasses close to the Pi.
2. Hold the glasses' power button until the lenses start to flicker (up to
   20 seconds on the Hi-Shock RF Pro).

Select **Stop glasses test** when done. The glasses go to sleep about ten
seconds after 3D stops. For the next film, a short press on their power
button wakes them: they stay paired.

## 6. Adjust the glasses delay and the redraw time

### How the TV draws each eye

![A 23.976 fps film at 95.904 Hz on a 120 Hz and on a 165 Hz TV: the TV draws each new eye from top to bottom, in 8.0 ms at 120 Hz and 5.6 ms at 165 Hz, so the whole screen shows one eye for 2.4 ms or 4.8 ms of each 10.4 ms frame](images/tv-redraw-120-165.svg)

The TV does not change the whole picture at once: it draws the new eye from
the top down, in 8.0 ms at 120 Hz and 5.6 ms at 165 Hz. Until it reaches the
bottom, the top shows the new eye and the bottom still the old one. Of each
10.4 ms frame (a 23.976 fps film), the whole screen shows one eye for only
2.4 ms at 120 Hz, 4.8 ms at 165 Hz. A lens open at any other time lets a
faint copy of the other eye through: crosstalk, or ghosting.

### The recommended setting

![The recommended lens opening at 120 Hz: the lens opens 0.4 ms before the TV has finished drawing the eye and closes 0.4 ms after the next eye starts, for a faint ghost in the bottom and top 5 % of the screen and 3.2 ms of light instead of 2.4 ms](images/glasses-delay-and-redraw.svg)

Glasses open only while the whole screen shows their eye show no ghost at
all, but let through little light: 11.5 % at 120 Hz. We recommend opening
them a little longer, so that a faint ghost shows only in the **top and
bottom 5 %** of the screen, where it is hardest to see: at 120 Hz that is a
third brighter.

Two settings place the opening:

- **Redraw time**: how long the lenses stay closed at the start of each frame.
  Shorter opens them earlier: brighter, with more ghost at the bottom. It is
  part of **Close the lenses while the screen redraws** (the add-on's
  settings, on by default); *Automatic* works it out from the HDMI mode. With
  the option off, each lens is open its whole frame: brightest, with ghosting
  everywhere.
- **3D glasses delay**: moves the whole opening earlier (−) or later (+). It
  makes up for the TV's and the glasses' own lag; glasses often switch late,
  so −1 to −2 ms is common.

Where the ghost shows says which way to go:

- **At the bottom of the screen:** the lens opens too early. Move the delay
  later (+), or make the redraw time longer.
- **At the top:** the lens closes too late. Move the delay earlier (−).

**Tune it with the test pattern:**

1. In *Add-ons > Active 3D for 120 Hz VRR displays*, select **Tune with test
   pattern** and pick a film rate: 23.976 fps for most films.
2. A white bar sweeps right in the left eye and left in the right eye, each
   eye with its name. Close one eye and look for a faint copy of the other
   eye's bar or name, at the top or at the bottom.
3. The settings are shown over the pattern: Left and Right change the one in
   focus, Select toggles, and each change applies at once. Set the delay
   where the ghost is as faint at the top as at the bottom, then shorten the
   redraw time until a faint ghost shows in the top and bottom 5 % only.
4. Back or Stop ends the pattern.

The delay is kept for each film rate; tune the ones you watch (23.976, 24,
25, 29.97, 30). It goes from −5300 to 5300 µs. If it still improves at one
end, turn on *Invert stereoscopic 3D mode* (it swaps the eyes) and carry on
from the other end.

## During a film

- **3D glasses delay** and **Invert stereoscopic 3D mode** (swap the eyes) are
  in the player's video settings, and the allolive skin has *3D delay* and
  *Swap eyes* buttons in its video stream dialog.
- **3D depth**: each film can move the picture further or closer (-20 to
  20 px) from the player's video settings, and its subtitles from the
  subtitle settings. Both are kept for that film.
- **Blu-ray subtitles** take the disc's own depth, frame by frame.

## If something does not work

- **Kodi does not offer *Active 3D for VRR displays*:** the TV does not
  report game VRR on that input (check its VRR and HDMI bandwidth settings,
  step 1), or it reports HDMI 3D (then Kodi's normal 3D modes are offered).
- **The add-on does not find the Pi:** try another cable (it must carry
  data) and check it is in the Pi's USB port, not PWR. The Zero 2 W does not
  work.
- **Glasses do not turn on:** short-press their power button while 3D
  plays; if they still stay off, pair them again, closer to the Pi.
- **Ghosting:** tune the delay with the test pattern, and keep *Close the
  lenses while the screen redraws* on.
