## OUTLINE
Surge can be used as an effect to process incoming audio.

Unfortunately this only works fully in a couple DAWS at this time, but for those that do support it, there is a variety of interesting uses.

For DAWS that do not work correctly with Surge as an effect, the standalone Surge-FX plugin can be used in it's place for many scenarios. Surge-FX does not have Surge's modulation capabilities but it includes all the effects from it's effects rack, including the vocoder!

This page will outline various use cases for the standalone Surge-FX and for Surge as an audio effect, it will also explain current incompatibilities, and workarounds.

**CONTENTS**
1. Overview of known compatible and incompatible software
2. Basics of using Surge in compatible software
3. Using Surge as an effect with Metaplugin
4. Surge-FX VST3 and AU plugin
5. Using Surge as a vocoder in compatible host
6. Using the vocoder in Surge-FX
7. The Surge_fx.dll renaming trick
8. Example sessions

### 1. Overview of known compatible and incompatible software
DAWS with known support:
- Ableton Live
- Logic X
- Any DAW which supports "Metaplugin" by DDMF

DAWS with partial support using "6. The Surge_fx.dll renaming trick":
- Any DAW which supports VST2 on Windows (reminder: partial support only!)


### 2. Basics of using Surge in compatible software
various things here

### 3. Using Surge as an effect with DDMF Metaplugin
Using Surge with DDMF Metaplugin works essentially the same as using Surge in supported DAWS. A few additional steps are needed.

**If processing audio on the same track:**
1. Load DDMF "Metaplugin", and load Surge inside.
2. Connect Audio inputs 1-2 from Metaplugin to Surge. Connect it's outputs to the outputs of Metaplugin.
3. Connect midi from Metaplugin to Surge Midi input if sending midi from another track.
4. from here on reference "2. Basics of using Surge in compatible software" above.
5. This is actually more flexible since you can use Surge "inline" as an insert!

**If sending audio to Surge from another track (such as using a vocoder):**
1. Load DDMF sendit on the track you'd like to use to send audio to Surge.
2. Choose any channel on Sendit and make sure it's set to "send". (passthru probably should be disabled)
3. Load DDMF "MetapluginSynth", and load up Sendit inside set to "receive" from the same channel you just chose above.
4. load Surge and connect it's outputs to the outputs of Metaplugin.
5. from here on reference "2. Basics of using Surge in compatible software" above.
<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/surgeINmetaplugin.gif?raw=true">

### 4. Surge-FX VST3 and AU plugin
a few things here

### 5. Using Surge as a vocoder in compatible host
a lil bit here

### 6. Using the vocoder in Surge-FX
a bit more here

### 7. The Surge_fx.dll renaming trick
reference some stuff here

### 8.Example sessions
example sessions here.
