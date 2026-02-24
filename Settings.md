## Configs Tab

> **Tip:** hovering the mouse over a parameter or setting in Rippler will show help tips if they are available.

### Global settings

Global settings are shared between multiple instances of Rippler and saved in `../Rippler/Rippler.settings`, other settings are saved and applied per patch.

* **Base Note** and **Base Freq** change the tuning frequency base frequency, defaults to A4 (440Hz).

* **Load Tunning File** loads a _scl_ Scala or _kbm_ tuning file, this file is applied to all Rippler instances only removed when cleared. Tuning files supersede [MTS-ESP tuning](https://oddsound.com/mtsespmini.php) which is also supported and enabled by default.

* **Reset to defaults** resets the global settings back to their default values.

### Polyphony

* **MPE Enabled** enables MPE and shows the MPE switch and modulators on the modulators panel.

* **Reuse Voices** reuses voices on repeated notes instead of always picking a new one. Voices are always reused when there is no more available free voices on new notes, with this setting ON (default) the voices are reused on repeated notes as well.

* **Fade Reused Voices** Apply a one millisecond fade-out to voices before reusing them, this is useful to prevent jumps in volume on discontinuities when reusing voices, on the flip-side the transitions are not as smooth compared with no fade-out, if you notice tiny clicks or pops when repeating notes, then this setting should probably be ON.

### Modulation

* **Audio Rate** Use fixed blocks to recalculate modulation values instead of the DAW or audio device block size. This setting should be used when dealing with fast modulations or to keep sounds consistent on larger block sizes or across different environments or machines.

* **AR Blocksize** Audio rate block size for Noise, Mallet Resonator output and Layer controls.

* **AR Resonator Blocksize** Audio rate block size for resonator knobs and pitch.

* **AR Effects Blocksize** Audio rate block size for effects section.

### Generators

* **Retrigger Noise Generator** Reuses the same noise for the noise generator producing a consistent noise signal that restarts with every played note.

* **Retrigger Mallet Noise** Re-triggers the noise generator for the mallet.

## Voice settings

The panel located on the bottom right corner of the **Synth tab** contains the voice settings applied to the current patch.

* **Poly** The number of max active voices.

* **Mono** Toggles a single voice or multiple voices mode.

* **Legato** When toggled, the modulators like LFOs and Envelopes won't re-trigger until all notes are released. The mallet won't re-trigger as well, allowing for fluid note transitions.

* **Always** Always glide the pitch for new notes from the last active pitch. The default behavior is to only glide the pitch of simultaneously played notes.

* **Glide** Glide time in seconds, with this parameter at zero the pitch will never glide.

* **Curve** Glide curve power, defaults to linear.