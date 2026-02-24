## Modulation

There are several different modulators, from envelopes to LFOs to random generators, after-touch, mod-wheel, all can be used to modulate most every parameter including the modulation amount itself.

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/mods.png)

To assign a modulator, click and drag the modulator (source) to a parameter (destination), while dragging the available parameters will show a different color signaling they can be modulated.

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/modulated.png)

Modulated parameters will show three things, the usual value ring indicator, an outer ring with the modulator color - this is the modulation range, and a dot that represents the current value after modulation.

To edit the modulation range, select the source modulator or create a new modulation, from there you can either click and drag outside the knob value ring. For quick editing use `Ctrl+Drag` on any parameter, this shortcut can also be used to create new modulations, as well as clearing them by using `Ctrl+DoubleClick`.

## Envelopes

Envelopes can be used to modulate the dynamics of sounds when keys are pressed or released, from fade-ins to evolving timbres, they are essential for example for pads or string like sounds.

> **Tip**: To control the resonator sound using ADSR assign an envelope to the resonator output slider. Be sure to increase the resonator decay time and also check the option `Fade reused voices` in the Configs tab to avoid tiny clicks when reusing voices.

Envelope tension curves can be edited on the graph by click and drag while the time for each section is set on the knobs below the graph.

Its worth mentioning that the first envelope always affects the noise output amplitude, both to the resonators and direct out, this connection bypasses the modulation matrix and cannot be removed.

## LFOs

_Rippler_ allows to assign four independent low-frequency-oscillators to any available parameter.

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/lfo.png)

On the upper bar, there is a grid selector, left and right pattern rotate buttons, curved segments mode, file operations and most important _LFO mode_ on the right.

LFO modes include:

 - **Trigger** the LFO always restarts on a new note.

 - **Sync** the LFO follows the DAW song position.

 - **Envelope** the LFO triggers with each note and plays only one cycle.

On the graph, points can be created or removed by `DoubleClick`, multi-selections are also supported and multiple points can be moved, reshaped or deleted (`Del`).

> **Tip**: Multiple point selections can be skewed by dragging a multi-select handle while holding `Alt`. Allows to create rising or falling wedges of points.

## Random Generators

Random generators are not visible by default, they must be toggled via a button on the top right of the modulators panel. Once visible, they can be assigned just like any other modulator, two random modes are currently supported:

* **Perlin** generates smooth continuous Perlin noise.

* **Sample & Hold** generates independent random values over time.

Both modes produce random values with a period set in seconds or tempo based measurements. Each generator also support a running mode which can be **Trigger** where each note starts a new sequence of random values, or **Global** where the random values are shared across all voices.

![Perlin noise generator](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/perlin.png)


## Other Modulators

* `Vel` assigns key velocity to parameters

* `Key` assigns key-tracking to parameters

* `AT` refers to after-touch and channel pressure

* `Rand` is a random value generated when a key is pressed

* `Mod` mod wheel modulation
*
## MPE

MPE controls for X (slide) Y (glide) and Z (pressure) as well Lift (note off velocity) can be toggled by first checking **MPE Enabled** in the *Configs* tab and then clicking the **MPE** button in the modulators panel.

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/mpe.png)

These MPE modulators can be assigned to any parameters, including Pitch, Vibrato depth and Inharmonicity to create expressive controls. MPE in Rippler follows the most common settings where the first MIDI channel is the master/global channel. An MPE template is also included in the Factory library with some of these mappings ready to use.

## Macros

Four macros are included and they allow to control multiple parameters using a single knob.

![](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/macros.png)

A macro is both a modulation source and destination, for this reason they are only processed every block and do not support audio rate modulation.

## Mod Matrix

One of the header tabs called **Matrix** provides a hub to edit, create, bypass or remove modulation connections. It's useful in many ways to keep track of what is being modulated but also to edit and experiment or hear the difference between dry and modulated sounds.

![Mod Matrix rows](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/matrix.png)

Each row represents a connection with source and destination, it also offers control over modulation tension, bipolarity and modulation amount. Modulation amount itself can be modulated, for example an LFO applied to volume can be affected by an envelope by fading in and out the LFO during attack and release stages.

Bipolar modulations are also handful for centering the mod range between negative and positive values, this is the default mode for LFOs and key-tracking.

_Rippler_ supports custom mapping per connection, to edit a mapping click the `Map` column preview of any row, the bottom half of the Matrix will then show a curve which by default is linear $(x = y)$ and disabled. Click the enable button and modify the curve to create any custom curve mapping where $x$ is the modulator source value and $y$ is the resulting output.

![Matrix curve mapping](https://raw.githubusercontent.com/tiagolr/rippler/refs/heads/main/doc/manual/mapping.png)

The indicator on **Pow** column controls the power curve applied when shaping the modulation signal. At its default setting, the curve is linear, meaning the input modulation passes through unchanged. Increasing the power value shifts the response toward an exponential curve, producing a more dramatic rise as the input increases. Lowering the power creates a reverse-exponential shape, offering finer control in the lower range of the modulation.

Modulations can be mono or polyphonic depending on destination, polyphonic connections recalculate the modulation values independently for each voice or played note, while mono connections pick values from a global source calculated each block for the latest active voice. In practice this means that components like Mallet, Noise and Resonator will use independent envelopes and LFOs values for each note while Macros and Effects and other parameters will restart the modulators on each played note.
