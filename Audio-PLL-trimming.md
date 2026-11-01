Audio PLL trimming keeps passthrough sound on the picture for the whole
film, the way Kodi already does for decoded sound.

A **PLL** (phase-locked loop) is the circuit in the box that makes the audio
clock: it takes the box's crystal and turns it into the exact frequency the
sound is sent out at. Trimming the PLL means nudging that frequency very
slightly up or down, by a few parts per million.

## Sound and picture drift apart

The audio plays at its own speed and the video at its own. The two speeds are
very close, but never exactly the same, so the delay between sound and
picture keeps moving.

## Decoded sound: Kodi resamples

When Kodi decodes the sound itself (PCM), it keeps it on the picture by
**resampling**: with *Sync playback to display* on, it stretches or squeezes
the audio very slightly in software, so its speed follows the video's. The
delay stays small, and nothing jumps.

![Decoded sound: the delay drifts a little and Kodi's resampling brings it back, with no jumps](images/pcm-resampling.svg)

## Passthrough: Kodi cannot resample

With passthrough (bitstream), the sound leaves the box still encoded, as
Dolby or DTS, for the receiver or TV to decode. Encoded sound cannot be
resampled. So the delay keeps growing, until it reaches about half a frame,
some 20 ms at 24 frames a second, ahead or behind. Then Kodi corrects it the
only ways it can: a frame is skipped or repeated, or the sound jumps, and the
drift starts again.

So the sound feels early, then late, and each correction is a small glitch in
the picture or the sound.

![Passthrough: the delay drifts to half a frame either way and jumps back at each correction](images/passthrough-drift.svg)

## Trimming the PLL: resampling for passthrough

The trim does for passthrough what resampling does for decoded sound. It
cannot change the encoded audio, so it changes the speed of the clock the
audio is sent out on instead:

- It measures, all film long, where the sound is against the picture as they
  leave the box.
- It speeds the audio clock up or slows it down by a few parts per million,
  far too little to hear as a change in pitch, for a short time, which
  brings the sound back.
- The delay stays within a fraction of a millisecond, so no frame is skipped
  or repeated and the sound never jumps.
- After a start, a resume or a seek, the small offset left over is walked out
  over the following seconds.

![Passthrough with the trim: short changes of the audio clock keep the delay within a fraction of a millisecond](images/passthrough-trim.svg)

## It can break the sound

The receiver, or the TV, recovers its own audio clock from the box's, and
has to follow the trim as it moves. Not every device does: with one that
does not, the trim can make the sound crackle, click or drop out. If that
happens, turn the trim off.

## The setting

*Settings > System > Yacer > Audio > Audio PLL trimming* (shown from the
*Advanced* settings level), on by default:

- **On:** the trim holds the sound on the picture.
- **Off:** no trim. Passthrough drifts and is corrected in steps.

If the sound crackles, clicks or drops out during playback, turn it off.
