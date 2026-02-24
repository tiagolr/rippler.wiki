# Intro

**Rippler** is a physical modeling synthesizer, specifically based on modal synthesis, it produces sounds by tuning banks of resonators to individual frequencies, amplitudes and decay. When a sound excites these resonators they ring and interact over time, creating timbres different from subtractive and additive synthesizers.

At its core, **Rippler** uses different techniques like modal synthesis, digital waveguides and bi-directional energy transfer between the resonators. It also provides a sophisticated modulation system and parameters to shape sounds or create completely new ones.

# Overview

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/modules.png)

In _Rippler_ the sound is generated on the left modules: Noise and Mallet, flows to one or more Resonators on the middle sections depending on the [Routing]() configuration and finally to the effects chain and output.

Rippler also has a dual layer architecture, which means that Mallet, Noise and Resonators components are duplicated into two independent layers with its own Pan, Gain and Effects chain.

Each sound section has a bypass button as well as a volume slider on the right that can be automated per voice.

![Parallel routing](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/parallel.png)

In parallel mode, the exciters sound goes to both resonators simultaneously, the output from each is then mixed using a balancing factor and routed into the effects chain before reaching the final output.

![Serial routing](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/serial.png)

In serial mode only one resonator receives input while the other sends to the output chain, there is bidirectional energy transfer between the resonators, which results in completely different sound character depending on coupling strength.

The bi-directional exchange of energy creates mutual influence on the frequency response of the resonators leading to effects such beats and frequency repelling, it creates whole new instruments from the base resonators and is one of the main tools to create new sounds.

## Exciters

Noise and Mallet provide the tools to generate excitation sounds, these can be shaped by filters and envelopes, mallets can be sample based or algorithmic, and even `Audio IN` can be used as excitation source instead.

![Mallet impulse and noise waveforms](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/impulseandnoise.png)

While the mallet generator produces a single short burst of energy or impulse, the noise creates a continuous flow of vibration that covers the whole spectrum of frequencies and excites all resonators evenly. Together they can be used to create a wide range of signal input to the resonators.

Custom audio files can also be used as mallets with dedicated pitch and filter controls, to use other mallets than the impulse generator click the button `Impulse` next to the Mallet label, and either use one of the included samples, or select `Load Sample` which will open the samples folder with instructions on accepted formats etc.. The max length for a mallet sample is 3 seconds of audio. This is different from *Audio IN* where an external signal can be side-chained into the resonators.

## Resonators

The core of the sound generation, each resonator A or B contains a bank of modes or uses digital waveguides depending on the selected model to produce resonance, different models can be selected from a list as well as the number of partials calculated from the model.

Digital waveguides and modal synthesis are two different physical modeling techniques that produce resonance from an input sound. The waveguides are a generalized form of the Karplus-Strong method and involve the use of delay lines and feedback to produce a sequence of partials up to Nyquist in even $(f_n = n)$ or odd $(f_n = 2n - 1)$ steps. For example the Open Tube model produces even partials, the same as a Saw wave, while the Closed Tube produces the odd partials like a Square wave, the difference is that these partials are obtained through feedback in delay lines and also damped so the sound is not a direct match to pure Square or Saw waves.

The modal models use banks of resonator filters tuned to specific frequencies, the key ingredient is how the resonators (also known as modes in modal synthesis) are tuned, in Rippler most models use mathematical approximations for example of Strings, Beams and Circular membranes, while other models are the result of direct [FEM analysis](https://hal.science/hal-03162901/document) which simulates the interaction of sound-waves in 3D objects given properties like material density, Young's modulus and Poisson’s ratio, to produce a sequence of frequency ratios, gain and decay that can be used to tune the filters.

In Rippler there is also a powerful Manual mode, where the user can tune the frequency ratio and gain of the modes of each resonator with many features including morphing between two snapshots.

![Partials preview](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/partials.png)

> Each resonator has a preview display that represents modal ratios in relation to the fundamental as well as their decay and gain. This display is just an approximation and a convenient way of showing how the parameters affect the resonators.

## Modulation

The right section contains the modulator sources including LFOs, Envelopes, Random Generators, Macros and more. Most parameters can be modulated by these internal sources and there is a *Matrix* tab that helps managing all modulations in one place. The modulation system is easier to use with drag-and-drop or keyboard shortcuts - to assign a modulator, click the modulator and drag it to the parameter, to edit an existing modulation, click and drag on the modulation lane and edit its range or set to zero to remove it.

> **Tip:** The quick way to create or edit modulations is to select a modulator and press `Ctrl or Cmd + Drag` on a parameter like a knob or slider. `Ctrl|Cmd + Double Click` removes a connection.

> **Tip:** The Random generators are not visible by default, they must be toggled by pressing a small arrow on the top-right of the modulators panel.

*MPE* modulations are available in the right panel, to make them visible check `MPE Enabled` option in the *Configs* tab followed by pressing the `MPE` button in the modulations panel.

Modulations can also be set as **Audio Rate** in the *Configs* tab, which means they are recalculated every $N$ samples instead of each audio block. This is useful to handle very fast modulations or to keep the sound uniform regardless of block size used in the audio device. The block size can be as low as one sample, though it can be very demanding on the CPU - for most settings the default block sizes perform well for fast modulations as well as CPU performance.

## Effects

Before the sound is sent to the output, it goes through a modular effects chain, by clicking the _Effects tab_ the effects can be toggled, configured and re-ordered.

There are three effect chains, one for each layer plus Master channel, the effects chain of each layer also contains an additional Vibrato effect that is assigned to the mod-wheel by default. Vibrato is a Pre-FX and cannot be re-ordered unlike the other effects.

![Full routing scheme](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/full-diagram.png)

## Shortcuts and Tips

- `Shift+Drag` for fine adjustments.

- `Ctrl+Drag` to adjust modulations or create new ones.

- `DoubleClick` to reset a parameter.

- `Ctrl+DoubleClick` to clear a parameter modulation.

- `Shift+Drag` also toggles snapping on LFO and Matrix curve editor windows.

- `MouseWheel` can be used to change to change the grid on LFO and Matrix curve editor.

- Rippler supports **Audio In**, an audio side-chain can be routed to the resonators.

- There is an open-source precursor called [RipplerX](https://github.com/tiagolr/ripplerx) featuring the same resonator models.

- There is a [github repository](https://github.com/tiagolr/rippler) where all releases for this synth can be found as well as issue tracking and technical support.
