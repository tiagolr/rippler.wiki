Rippler uses a modular effects chain for its effects section, in fact three chains, one for each layer plus master channel.

The effects in each chain are pretty much identical with the exception of the Vibrato effect only available in the layers chain, since its a pre-effect it cannot be moved to a different position in the chain.

Effects can be dragged to different positions on the left column to change the order of signal processing, using a Delay after Reverb is not the same as using Reverb after Delay, for this reason we picked a logic default order but left it totally configurable for any of the effects chain.

To add an effect click the socket next to the effect name on the left column, once activated, effects can also be bypassed by clicking the power icon next to the effect name on the right column.

## Vibrato

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/vibrato.png)

Vibrato is a pre-FX applied before the sound is processed, it modifies the tuning pitch of the resonators in a sinusoidal repeated pattern, it's the only effect that is activated in the initial patch and the amount assigned to the mod wheel, this way the mod wheel produces vibrato as is common in most synthesizers only here is more configurable than most.

Vibrato includes additional controls for `Rise` and `Delay`, just like the LFOs these control the amount increase time and delay before start.

## Stereoizer

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/stereoizer.png)

Stereoizer is a comb-filter based effect that produces a stereo image from mono sounds, because the resonators produce a single channel of audio, this effect is very useful to create a wide stereo field. Different from Haas effect that offsets the left and right channel by different delay times, this uses a comb filter with different polarity for the left and right channels to produce a stereo sound.

## Compressor

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/compressor.png)

A standard feed-forward compressor, with make-up gain knee/ratio, attack and release controls. It also provides a gain reduction meter on the right.

## Distortion

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/distortion.png)

The Distortion module applies sigmoid-based wave-shaping to introduce controlled harmonic saturation. When the input signal exceeds a defined threshold, it is gently bent using a soft, nonlinear curve rather than clipped abruptly. This creates new harmonics while avoiding the harshness of hard clipping, resulting in a warm, musical form of distortion.

There are three distortion modes `Tube`, `Tape` and `Fuzz` where tape is the softest sigmoid curve and Fuzz is the harshest.

The `Drive` control increases the input gain pushing the signal closer to the distortion threshold, this volume increase can be compensated using the `Output` knob, the `Filter` and `Color` knobs control the pre and post distortion filtering of the signal.

## Tremolo

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/tremolo.png)

Applies a sinusoidal modulation to the amplitude of the audio signal, the period of this modulation can be tempo synced, also has a `Stereo` control that offsets the left and right channel phase.

## Chorus

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/chorus.png)

With up to 16 voices, the Chorus effect thickens and enriches the sound by mixing the original signal with multiple delayed versions that are continuously modulated in playback speed. Besides the standard controls for `Rate` and `Depth` this module also has a `Feedback` parameter that can push the effect towards a more flanger-like character.

## Delay

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/delay.png)

A tempo synced, dual-delay with three operating modes:

* Normal – Each delay line processes the input independently, with feedback applied to create repeating echoes.

* Ping-Pong – The delay lines are interconnected so that feedback from one line feeds into the other, causing the audio to bounce between left and right channels.

* Tap – The first delay line acts as a "tap" that determines when the delay triggers, both lines then use the second delay time for synchronized echoes.

## Reverb

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/reverb.png)

The Reverb unit uses a network of four delay lines combined with all-pass filters to create a rich, diffused sound. This design simulates the natural reflections of a space, producing a sense of depth and ambiance. By adjusting parameters such as `Size` and `Feedback`, you can control the effect spatial character, from small, subtle room effects to large hall reverberations.

## Equalizer

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/eq.png)

A four band parametric equalizer, the leftmost and rightmost bands are shelve filters by default but can also be set to low-pass and high-pass filters, shortcut keys like `Ctrl+drag` allow to quickly change a band resonance for example, while each band can also be dragged on the XY plane to change its frequency and gain.
