These builds can play HDR10+ video as Dolby Vision. It is meant for TVs
that have Dolby Vision but not HDR10+, such as LG's.

## Why it makes sense

HDR10+ and Dolby Vision both tell the TV how bright each scene is, so it can
fit the picture to what the screen can show, scene by scene. LG TVs read
Dolby Vision but not HDR10+. Without the conversion, an HDR10+ film reaches
them as plain HDR10, and the scene-by-scene information is thrown away.

The conversion takes each scene's peak and average brightness from the
HDR10+ data and hands them to the TV as Dolby Vision, in place of the HDR10+
data. The TV's Dolby Vision
processing then adapts each scene with those numbers, instead of only what
it can guess from the picture.

## What it is not

It is an approximation, not a Dolby Vision grade:

- Only the peak and average brightness carry over. The optional tone curve
  some HDR10+ films carry is dropped, and Dolby Vision's trims are left
  neutral, so the TV uses its own defaults.
- The numbers are worked out from HDR10+ data, so they are close to what a
  Dolby Vision release of the same film would carry, but not the same.
- The TV uses its Dolby Vision picture mode and settings, not its HDR10 ones.

On a bright TV, which is what a recent LG OLED is, dropping the tone curve
costs little: HDR10+ curves are made for dimmer screens of 300 to 500 nits.

## Not the same as CoreELEC's Dolby Vision tone mapping

CoreELEC has its own Dolby Vision options under *Settings > System >
CoreELEC*: *Tone map SDR to Dolby Vision*, *Tone map HDR to Dolby Vision*,
*Tone map Dolby Vision/HDR to SDR* and *Tone map Dolby Vision to HDR*. They
use the box's Dolby Vision engine (VS10), and work differently:

- **VS10**, the Dolby Vision engine in the box, converts the base HDR10
  picture to Dolby Vision. It does not use the HDR10+ metadata, so that
  metadata is lost.
- **This conversion** reads the HDR10+ metadata and converts it, loosely, to
  Dolby Vision metadata.

We recommend leaving all four VS10 options off: with a Dolby Vision TV,
each film is then sent as it was made, and the TV, which knows its own
screen, does the mapping. *Convert HDR10+ to Dolby Vision* is greyed out
while *Tone map HDR to Dolby Vision* or either *Tone map Dolby Vision*
option is on.

## Turning it on

*Settings > System > Yacer > Video > Convert HDR10+ to Dolby Vision*:

- **Off:** the default. HDR10+ plays as it does in CoreELEC.
- **CM v4.0:** recommended. The newer version of Dolby Vision's metadata,
  which in theory describes dark scenes more precisely.
- **CM v2.9:** the older version, for TVs that do better with it.

The setting applies from the next film started. When a film is converted,
the TV shows its Dolby Vision badge.

Leave it off if your TV supports HDR10+ itself. Films that already have
Dolby Vision keep their own, whatever the setting. A few files are not
converted and play as usual, for example encrypted ones.
