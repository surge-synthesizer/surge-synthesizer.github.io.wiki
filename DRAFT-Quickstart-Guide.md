# Getting started with Surge.

This page is intended to be a companion to the manual, the goal is to be helpful for beginners and also experienced sound designers coming to Surge for the first time. There will be links to relevant sections of the manual for those wanting to dig deeper.

One of Surge's greatest strength is it's single panel design, almost every important control is always visible and only a mouse click away! This design can unfortunately be a little frightening or off-putting for newcomers.

We will be breaking down the interface into small chunks and only discussing the things you are most likely to need when designing your first sounds.

**RED MARKINGS ON IMAGES INDICATE AREAS TO FOCUS ON OR CLICK**

## Contents
- [01 Classic Oscillator, Mixer and Amp EG](#amp)  
- [02 The Filter Section](#filter)  
- [03 Modulation, LFO, SLFO](#mod)  
- [04 FX Section](#fx)  
- [05 Filter Configurations And FM Routings](#filteradv)  
- [06 More Oscillator Modes](#osc)  
- [07 Misc](#misc)  

<a name="amp"></a>
## 01 Classic Oscillator, Mixer and Amp EG  
**Take a glance at Surge's interface...**  
A sea of sliders!   

We will be focusing on these highlighted sections:   
<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/Quickstart/surgeInterface.png?raw=true">

Click on the "Patch Browser" and select Init/ Init Saw/ to ensure we are starting from the same settings.  
<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/Quickstart/selectClassic.png?raw=true">  

**Take a look at the oscillator section:**  
An Oscillator is the sound generator of any synthesizer, and Surge gives us a number of different types of Oscillators. We are going to start with a simple and useful one.
We should now be in "Classic" mode.  

<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/Quickstart/oscillatorClassic.png?raw=true">   

"Classic" is a VA or "Virtual Analog" oscillator, it emulates the sounds of an analog synth. "Shape" morphs between Square and Saw waveforms and we have a number of sliders for further tweaking those sounds.  

**Beginners:**  
Stick in this section and try and experiment with a few settings and see how they change the sound and also the way the oscillator looks. You can get some really wild sounds just with this section. We will go over some more of it later.  

Once you are ready to move on, select Classic / Sawtooth or Square in the oscillator selection dropdown to get back to a simple sound.

<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/Quickstart/resetClassic.png?raw=true">   

***

**Lets hop over to the Amp EG section:**  
Amp EG stands for "Amplitude Envelope Generator" This is the master control for the shape of EVERY SOUND coming out of all oscillators. It also includes a master "gain" control and a velocity slider.   

You can change the "slope" of the different sections of your envelope by dragging on the visualization in digital mode or select analog mode for locked analog style slopes.  
<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/Quickstart/AMPEG.png?raw=true">

**Beginners:**  
Play around with just this section for a while, and notice how much you can do with just the default "Classic Oscillator" settings, and changes to the Amp EG section.  

SOME EXAMPLES:   
Here is a plucky shape:  
<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/Quickstart/pluckyEG.png?raw=true">  

Here is a looooong shape:  
<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/Quickstart/longEG.png?raw=true">

This shape is a bit like an electric keyboard:  
(Bring down the velocity slider and bring up the Gain slider a tiny bit to compensate for the lack of overall volume, if you bring the velocity slider all the way down, you will get no sound at all if you play quietly enough)  
<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/Quickstart/keyboardEG.png?raw=true">   


***

**Now lets head to the mixer:**  
The mixer has volume controls and mutes for the three oscillators. It also has two special faders for combinations of those oscillators (RING), and also a noise oscillator.  
The Noise oscillator is the fader with an "N" underneath it.

Lets try something:  
 - Mute Osc 1 by clicking it's little "M" and un-mute Noise.... like in the image below.     
 - Now head back to the Amp EG section and try a shape resembling the pluck example mentioned previously.  
 - You should be able to get some basic drum synth sounds happening.  

<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/Quickstart/mixer01.png?raw=true">

We can get various simple drum like sounds just by messing with the Amp EG and the Noise Oscillator. Try and get some different drum type sounds just be manipulating the Amp EG section.

***

**One more note on the Oscillators:**  
Reload the "Init Saw" preset (if you'd like to keep your drum sound you can save a preset by clicking "store" in the top of the interface)  
<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/Quickstart/storePreset.png?raw=true">

We have three oscillators available to us in Surge, you can switch between them by clicking the numbers "1" "2" and "3" in the top of the oscillator section. Each oscillator can have totally different settings. We can mute and change the level of each oscillator using the mixer.

Every Oscillator will still be controlled by Amp EG. Think of it as your master volume control!

Try this:  
 - Un-mute Osc 2 in the mixer.
 - Select Osc 2 in the oscillator section.
 - Try changing the shape of the second oscillator.
 - You can use the section below the oscillator visualization to change the octave of that oscillator "-3 -2 -1 0 +1 +2 +3".
 - Try setting the second oscillator to different octaves and change the volume balance between the two oscillators.

<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/Quickstart/mixOsc.gif?raw=true">


### In Summary
- The three oscillators and the noise oscillator generate sounds.
- We use the mixer to mute and set the levels of each oscillator.
- The Amp EG section is the master volume section, this controls the shape and level of all oscillators blended together.




**FOR FUN / EXAMPLES :**  
Before moving onto the next section consider trying to make a quick beat or song with just a handful of instances of Surge using nothing but the Classic Oscillator, Mixer and Amp EG sections.

It's certainly possible to create a whole song with just these sections. In fact, you may notice it has a bit of a "classic video game sound". This is probably because we aren't using any filters or fx. Just like a lot of early game systems, we are simple relying Sawtooth, Square and Noise with an amplitude envelope.

Here is a track created with Surge using the Classic oscillator, the mixer and different Amp EG settings for every sound. This song was made in REAPER. It takes advantage of some of REPER's built in effects for tonal sculpting but it's mostly just Surge, no reverb or delay was used:

Your browser may or may not play this file, right click and "Save Link As":   
[The Emu - OSCmixerAmp.ogg](https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/Quickstart/The%20Emu-OSCmixerAmp.ogg?raw=true)  

It's hard to create a decent kick drum sound with only the classic oscillator, so a fair amount of low end is being boosted on that sound using EQ. You can look at exactly how every sound was made using this REAPER session file (REAPER's demo is fully functional and is available on Mac, Linux and Windows)  

Right click and "Save Link As" an RPP file:    
[The Emu-OSCmixerAmp](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Quickstart/The%20Emu-OSCmixerAmp.RPP)


<a name="filter"></a>
## 02 The Filter Section  

MORE SECTIONS IN THE WORKS

<a name="mod"></a>
## 03 Modulation, LFO, SLFO  



<a name="fx"></a>
## 04 FX Section   



<a name="filteradv"></a>
## 05 Filter Configurations And FM Routings  



<a name="osc"></a>
## 06 More Oscillator Modes  



<a name="misc"></a>
## 07 Misc  
