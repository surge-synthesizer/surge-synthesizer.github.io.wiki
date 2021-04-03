Surge has some additional content which is large, provided by users, and generally expanding.  You can download that content here. If you have a set of patches that you would like to share, please drop us a note in the #patch-wt-sharing" channel on our Discord, or open an issue in this repository, and we can have your content available on this page.

To make the content active in Surge, put it into your user data folder, which you can open from Surge through
`Menu > Data Folders > Open User Data Folder...`. Once the content is in a subfolder there, rescan the data folders with `Menu > Data Folders > Rescan All Data Folders`.

If you have access to a `bash` command line and you'd like to download all additional content at once, navigate to the folder you'd like to put the content and run:  
````sh
svn checkout https://github.com/surge-synthesizer/surge-synthesizer.github.io/trunk/assets/wiki/Additional%20Content
````

## Adventure Kid Waveforms:
[Adventure Kid](https://www.adventurekid.se/akrt/waveforms/) has a huge library of [open source](https://github.com/KristofferKarlAxelEkstrand/AKWF-FREE) single cycle waveforms. Surge has trouble with these waveforms in their default size (600 samples).

Here is a download to WT format Wavetables made from the Adventure Kid single cycles:  

**KEEP IN MIND:**  
These single cycle waveforms were not intended to all be smooshed into one Wavetable, and might not sound great together always. You may have better luck using Control/Command+drag to snap Morph to single frames. Try thinking of them as a bank of single cycles, rather than wavetables to be warped through at high speed.

[AKWF-WAV-2048 (full quality)](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/AKWF-WAV-2048.zip)  
[AKWF-WT-512.zip (small file size medium quality)](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/AKWF-WT-512.zip)  


Surge Synth Team also provides a few versions of the Adventure Kid single cycles library converted to power of 2 sample length files. These aren't wavetables, but you can use them to [make your own wavetables!:](Creating-Wavetables-for-Surge)   

[AKWF-64.zip (downscaled lo-fi)](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/AKWF-64.zip)  
[AKWF-512.zip (downscaled)](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/AKWF-512.zip)   
[AKWF-1024.zip (upscaled)](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/AKWF-1024.zip)  

## BassTables from AJ Young:
A collection of 73 Serum format wavetables with gritty and vocal-like textures. They are mainly made for dubstep and aggressive EDM, but with creativity can be used in any genre.  
Unzip and place in your user data dolder:

[BassTables Vol. 1](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/BassTables%20Vol.%201.zip)  
[BassTables Vol. 2](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/BassTables%20Vol.%202.zip)  

## Emu VSCO (high quality version):
These are wavetables made by [The Emu](https://the-emu-emu.tumblr.com/) in Serum that use open source orchestral samples from the [VSCO community library](https://vis.versilstudios.com/vsco-community.html). Smaller filesize versions of these wavetables are bundled in the Surge installer.

Smaller versions will exhibit harmonic aliasing a fair amount at lower pitches, so download these larger versions if you'd like to eliminate that.

Unzip and place in your user data folder:  

[Emu-tables-2048.zip](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/Emu-VSCO-2048.zip)

## Patches from Psiome Send Sound

Psiome Send Sound (aesound@i.ua) shared his composition [Space Explorers](https://www.youtube.com/watch?v=6BuNrfFcQ2Q&feature=youtu.be) which was created entirely with Surge. Additionally he chose to share [the patches used to create the composition](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/Psiome%20Send%20Sound.rar) with the rest of the community.

He then used the AJ Young BassTables to create a [set of patches for an upcoming album](https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/Additional%20Content/Psiome-Album.7z) which he also chose to share.

Thanks to Psiome Send Sound for choosing to share these great patches with us! 

## Content at KvR

At the [Surge KvR page](https://www.kvraudio.com/product/surge-by-surge-synth-team/details) there is a collection of user provided
[banks and patches](https://www.kvraudio.com/product/surge-by-surge-synth-team/downloads) and some collections of
[wavetables and soundware](https://www.kvraudio.com/product/surge-by-surge-synth-team/sounds). These patches have, by and large, not been tested by the Surge Synth Team.