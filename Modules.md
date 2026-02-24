## Exciters

### Mallet

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/mallet.png)

The Mallet is one of the three main audio sources, it produces a quick transient sound that excites the resonators and leaves them to ring without additional input.

Mallets can be two types:

**Impulse**

A generated impulse is run through a filter, the following parameters can be tweaked:

- **Type** selects the mallet type, either generated impulse or sample based.

- **Mix** routes the sound directly to the FX section, bypassing the resonators.

- **Freq** the frequency of the filter applied to the impulse.

- **Noise** a noise multiplier applied to the final impulse signal.

- **Output Slider** routes the sound to the resonators.

**Sample based**

Sample based mallets are loaded from audio files placed in `../Rippler/mallets`.
They can be audio files up to three seconds, but generally they work best as short impulses.

Additional controls for sample based Mallets:

- **Pitch** allows to change the pitch of the sample.

- **Filter** applies a filter to the sample, low-pass or high-pass.

Sample mallets are saved with the preset files which can result in larger preset sizes if not careful.

### Noise

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/noise.png)

Noise generator generates white noise, because it includes a filter can also be tweaked to produce pink, brown and other common noise types.

Noise controls:

- **Filter type** Low-pass, band-pass, high-pass or a combination of low-pass and high-pass filters.

- **Mix** routes the sound directly to the FX section, bypassing the resonators.

- **Freq** the cutoff frequency of the noise filter.

- **Q** the filter resonance amount.

- **Width** available in `LPHP` filter mode, sets the distance between low-pass and high-pass filters.

- **Output slider** routes the sound to the resonators.

### Audio In

*Rippler* supports audio input as resonator excitation source, for that an audio source must be routed to the plugin using the DAW, and __when keys are pressed__, the source audio is let through to the resonators of the active voices for those keys.

This feature works in many DAWs but not all, FL Studio is a notable exception, here are some working examples:

- **Reaper** – Play an audio clip in the same track as Rippler. The sound will only go through when pressing keys.

- **Ableton Live** – Add an audio clip, on the mixer click the button below Audio to and send it to the plugin.

- **Bitwig** – Add an audio clip, on the Rippler device window click Show plug-in sidechain and select the clip track.

- **Cubase**  – This is done by track sidechaining.

- **Logic** – Track sidechaining should also work for the AU version.

## Resonators

The core of _Rippler_ sound, the resonators include more than 10 models and a configurable number of partials.

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/resonator-modes.png)

Models like **String**, **Beam** **Squared**, **Membrane**, **Plate** and **Drumhead** and **Djembe** tune the resonator modals using mathematical formulas, to give an example the _String_ model uses $f = f0*n$ (where $n$ is the partial number and $f0$ is the fundamental) while _Squared_ model uses $f = f0*n^2$.

Models like **Bell** and **Marimba** use a model generator that finds the frequencies and modal gains from a 3d model, more specifically [mesh2faust](https://ccrma.stanford.edu/~rmichon/publications/doc/ICMC17-mtf.pdf).

The **Open Tube** and **Closed Tube** models produce their sound using [digital waveguides](https://ccrma.stanford.edu/~jos/pasp/Digital_Waveguides.html). Its quite different from modal synthesis where instead of using modals, the sound travels in delay lines with feedback which generates a full spectrum of partials.

#### Resonator controls

- **Decay** approximate time in seconds it takes for the resonator to fade out.

- **Release** an additional damping factor applied when a note is released.

- **Material** decay factor of partials in relation to the fundamental.

- **Tone** tilt applied to the partials gain from the fundamental, similar to a filter attenuating frequencies, at negative 100% results in a 12dB amplitude roll-off from low frequencies to higher, at positive 100% results in a 12dB roll-off in the opposite direction.

- **Hit** boosts or hinders partials amplitude using a sinusoidal formula, in sound terms corresponds to plucking a string at the center or near the extremities.

- **Inharm** Inharmonic ratio applied to each partial, at positive values it expands the partials exponentially, at negative values it compresses them.

- **Ratio** Some models feature an additional _Ratio_ parameter that modifies the model tunning formula directly and the resulting model.

- **Lowcut/Highcut** An additional 12dB filter for each resonator, allows to remove or tame unwanted frequencies.

- **Radius** For tube models represents the decay factor in relation to the fundamental, similar to _Material_ parameter in non-tube models.

- **Pitch** sets the pitch offset in relation to the base tuning frequency. This parameter is modulated by key-tracking by default instead of tying the tuning frequency to each note, this allows to reduce or increase the keytracking amount resulting in scales shorter or longer than the typical chromatic scale.

- **Out Slider** controls the resonator output amount to the effects chain, this effect can be modulated with envelopes to produce sounds like strings and bows or simply control the sound output using an ADSR envelope instead of the resonators natural decay.

## Routing

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/routing.png)

Resonators can be routed either in parallel `A+B` or in Series `A→B` with bi-directional energy transfer.

When in parallel the slider controls the **balance** mix between A and B, when in serial the slider changes the coupling **strength** and resulting energy transfer between the two resonators.

The higher the coupling strength, the higher is the energy transfer rate and consequently the more the frequencies of one resonator affect the other by frequency repelling. It can range from metallic and dissonant sounds to organic and pulsating vibrations.

> In Serial mode the resonators accumulate energy when transitioning frequencies, this is not a bug, more of a side-effect of how the resonators work, for this reason caution is advised when adding fast modulations to pitch related parameters such as _Inharm, Pitch or Ratio_ as they can produce unwanted feedback in coupled resonators. In case of run-away feedback click `Menu > Panic!` to clear all voices.