# Overview of Wavetables in Surge

NEXT IN THIS SERIES: [Creating Wavetables For Surge](Creating-Wavetables-For-Surge)

***

Surge's Wavetable and Window oscillators allow you to play and morph Wavetables - collections of digital cycles - as an oscillator. They are described [in the manual](https://surge-synthesizer.github.io/manual/#wavetable) extensively. Wavetables are a big topic, though, and a critical part of Surge's sound, so we have decided to expand on the manual with a collection of expanded documents about Wavetables.

<!-- I removed this section because I added a more comprehensive how to section to the beginning of this wik.

To use them you select the wavetable or window oscillator, select a wavetable - a collection of samples of single cycles of an oscillator - and then set parameters to morph and transform that wavetable playback. -->

<!-- This page will act as an overview of wavetable synthesis, what Wavetable formats Surge currently supports, and also as jumping off point to various ways you can [create your own Wavetables.](Creating-Wavetables-For-Surge) -->

The goal of these pages is to be a basic instructional document for use by anyone interested in learning more about Wavetables in Surge. It won't go into lots of technical details, but it also assumes you understand the basics of what a Wavetable is. If you need a primer on Wavetables before getting into this, check [these](#links) links

Surge supports WaveTables in Surge WT format or WAV formats. You can place them in the "User Data Folder" or drag and drop them into the interface. Regardless of the file type (WT or WAV) Wavetables will show up in your Wavetable browser. You will be given an error with some information if your file doesn't load correctly upon selection.

If you want to go right to CREATING WaveTables, head here:  
[Creating Wavetables For Surge](Creating-Wavetables-For-Surge)  

## Contents
- [How To Use Wavetable's In Surge](#hoto)
- [Information About Wavetable Formats](#formats)
  - [WAV Formats](#wav)
  - [WT Format](#wt)
  - [One-shot WAV File loading](#oneshot)
  - [16-bit VS 32-bit files](#16bit)
- [Links For Further Reading](#links)

<a name="howto"></a>
## How To Use Wavetable's In Surge:

### Selecting A Wavetable:
1. Select the Wavetable oscillator.
2. Click on the Wavetable name inside the Oscillator visualization to choose a Wavetable.
3. "Morph" selects a waveform in the table. This will interpolate or slide between waveforms.
4. Alternatively if you'd like to snap to each waveform, right click the "Morph" slider and select "Snap"  

<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/WavetablePages/loadWavetable.gif?raw=true">

### Loading Your Own Wavetables:
1. Go to the Menu in the bottom right / Data and Patches / Open User Data Folder
2. Place your Wavetables in this folder and click "Rescan ALL Data Folder" from the same menu
3. You can also use this menu to set your own custom folder location for Wavetables and presets if you wish.
<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/WavetablePages/userdata.png?raw=true">

### You can also drag and drop:
<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/WavetablePages/dragdropWavetable.gif?raw=true">

***
The Window Oscillator also uses Wavetables, but it functions differently.   
[Reference the manual if you'd like more information.](https://surge-synthesizer.github.io/manual/#wavetable)

<a name="formats"></a>
## Information About Wavetable Formats:
<a name ="wav"></a>

### WAV Formats

There has been a large number of formats used by various companies in the past to distribute Wavetables. Thankfully due to the popularity of Serum in the last few years it's become standard practice for Wavetable synths to support WAV files. Metadata encoded in a WAV file gives synths the necessary information employ them properly as a Table. As of Surge 1.6.2, support for various styles of WAV Wavetable metadata has been added.

From an average users perspective all this means is that you can now load most WAV Wavetable formats in Surge by dragging and dropping them into the Wavetable oscillator, or by placing them inside a folder in your Surge "User Data Folder" library folder!

**Supported WAV Formats**

Surge now supports Serum format Wavetables with "clm" loop blocks in the wav file, and Native Instrument style "cue" block info. If you would like more technical information on those formats these threads on [KVR](https://www.kvraudio.com/forum/viewtopic.php?t=517146) and Surge's [Github](https://github.com/surge-synthesizer/surge/issues/461) have lots of information.

**New "srge" chunk WAV Format**

Surge also supports a new "srge" chunk type which can by added to a wav file using the "add-surge-metadata.py" Python script. [You can read about using that script here](Creating-Wavetables-For-Surge#meta).

The great thing about the WAV files with "srge" information...  
they support any power-of-2 cycle length for WaveTables all the way up to 4096 samples (ie 64, 128, 256, 512, 1024, 2048, 4096). This means you can make crunchy LOFI (and super small file size) 64 sample per cycle WaveTables (like the original Surge library and smaller) or super high quality ultra low aliasing 4096 sample per cycle Wavetables.

4096 samples per cycle is more resolution than even Serum supports. This level of resolution may only have any benefit at the lowest of low notes, but it's still an interesting addition. Lower cycle sizes in Wavetables will cause "harmonic aliasing" in Surge. For more information on how the cycle size effects the playback in Surge check [this article.](https://github.com/surge-synthesizer/surge-synthesizer.github.io/wiki/Why-you-may-get-high-frequency-distortion-from-some-wavetables)  
<a name="wt"></a>
### WT Format

Surge still supports the WT format as it always has. The file "wt-tool.py" is a Python script written by the Surge team and is available for creating WT files for use in Surge. It can also give information about a WT table OR "explode" a WT file into single-cycle WAV files of it's individual components.

WT files support the same cycle lengths as WAV file wavetables and can be 16 or 32 bit. **At this time wt-tool.py can only work with 16-bit files**.
[The format is documented here.](https://github.com/surge-synthesizer/surge/blob/master/resources/data/wavetables/wt%20fileformat.txt)
[If you'd like to learn more about using wt-tool.py click here.](Creating-Wavetables-For-Surge#wtool).
<a name="oneshot"></a>
### One-shot WAV File Loading

Surge can use it's Wavetable oscillator to load one-shot samples, this feature has been in Surge previously but the ability to load WAV files makes it more accessible to the average user.

Keep in mind this is not a "normal" sampler, it's a WaveTable engine loading samples.....  as such its a bit of a quirky oddity. If you expect it to play samples back "perfectly" you may be disappointed. With a little experimentation fun things are definitely possible.

Some notes on supported WAV types for one-shot playback
 - WAV file must be Mono
 - WAV must not contain "loop" information
 - File must be either 16-bit or 32-bit
 - The speed and therefore pitch of a sample is determined partially by it's sample rate.
 - As a musical reference: If you'd like a pitched sample to load in as the musical note "C" a 44100 khz file should be tuned to the musical note of "F"

NOTE:  
16-bit One-shots can experience the same "clipping" described in the next section
<a name="16bit"></a>
### 16-bit VS 32-bit files

Surge supports 16-bit and 32-bit audio files/Wavetables. 16-bit can have some audible noise (depending on the table contents) but this often won't be an issue and it's always half the file size. If you are interested in optimizing file size this may be of interest to you.

Because of the way the original Surge code handles 16-bit files, and due to the desire of the Surge team to remain compatible with the original Surge preset/Wavetable libraries, the Wavetable oscillator in Surge will cause 16-bit tables to "clip" if their amplitude is too high. Wt-tool currently supports normalization too avoid this when creating WT files.

If you are creating 16-bit WAV wavetables and would like to prevent clipping by hand I would suggest normalizing your table to -6.4 DB. The 16-bit files normalized to -6.4 db play back at more or less the same volume as a 32-bit file normalized to 0db.

The Surge Team provides another Python tool for normalizing files, [You can read about using that script here](Creating-Wavetables-For-Surge#meta).


## Links For Further Reading
<a name="links"></a>
If you haven't found it yet, [here is a WIKI on creating Wavetables](Creating-Wavetables-For-Surge).

SOME LINKS ABOUT WAVETABLES:  
Simple and short:   
[http://synthesizeracademy.com/wavetable-synthesis/](http://synthesizeracademy.com/wavetable-synthesis/)

More verbose with some history:  
[https://www.wikiaudio.org/wavetable-synthesis/](https://www.wikiaudio.org/wavetable-synthesis/)
