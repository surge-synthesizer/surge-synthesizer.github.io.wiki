Surge has some additional content which is large, provided by users, and generally expanding.  You can download that content here. If you have a set of patches that you would like to share, please drop us a note in the "presets-wavetables" channel in our slack, or open an issue in this repository, and we can have your content available on this page.

To make the content active in Surge, put it into your user data folder, which you an open from surge through
"Menu / Data and Patches / Open User Data Folder". Once the content is in a subdirectory of your data folder, either restart a surge instance or rescan the data folder with "Menu / Data and Patches / Rescan all Data Folders".

If you have access to a BASH command line and you'd like to download all additional content at once, navigate to the folder you'd like to put the content and run:  
````sh
svn checkout https://github.com/surge-synthesizer/surge-synthesizer.github.io/trunk/assets/wiki/Additional%20Content
````

## Adventure Kid Waveforms:
[Adventure Kid](https://www.adventurekid.se/akrt/waveforms/) has a huge library of ["open-source"](https://github.com/KristofferKarlAxelEkstrand/AKWF-FREE) single cycle waveforms. Surge has trouble with these waveforms in their default size (600 samples).

Here is a download to WT format Wavetables made from the Adventure Kid single cycles:  

**KEEP IN MIND:**  
These single cycle waveforms were not intended to all be smooshed into one Wavetable, and might not sound great together always. You may have better luck right clicking your "Morph" slider in Surge and selecting "snap". Try thinking of them as a bank of single cycles and not Wavetables to be warped through at high speed.

[AKWF-WAV-2048 (full quality)](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/AKWF-WAV-2048.zip)  
[AKWF-WT-512.zip (small file size medium quality)](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/AKWF-WT-512.zip)  


The Surge team also provides a few versions of the Adventure Kid "single cycle" Library converted to power of 2 sample length files. These aren't Wavetables..... but you can use them to [make your own Wavetables!!!:](Creating-Wavetables-for-Surge)   

[AKWF-64.zip (downscaled LOFI)](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/AKWF-64.zip)  
[AKWF-512.zip (downscaled)](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/AKWF-512.zip)   
[AKWF-1024.zip (upscaled)](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/AKWF-1024.zip)  

## BassTables from AJ Young:
A collection of 73 Serum format Wavetables with gritty and vocal-like textures. They are mainly made for Dubstep and aggressive EDM, but with creativity can be used for any genre.  
Unzip and place in your "User Data Folder":  

[BassTables Vol. 1](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/BassTables%20Vol.%201.zip)  
[BassTables Vol. 2](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/BassTables%20Vol.%202.zip)  


## Emu-VSCO(full quality version):
These are Wavetables made by [The Emu](https://the-emu-emu.tumblr.com/) in Serum that use open source orchestral samples from the [VSCO community library](https://vis.versilstudios.com/vsco-community.html). Smaller file size versions exist of these samples and are bundled with the Surge installer.

The smaller versions will alias a fair amount at lower pitches so download these larger versions if you'd like to eliminate all harmonic aliasing.

Unzip and place Emu-tables-2048 in your "User Data Folder":  
[Emu-tables-2048.zip](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/Emu-VSCO-2048.zip)

## Patches from Psiome Send

Psiome Send (aesound@i.ua) shared his composition [Space explorers](https://www.youtube.com/watch?v=6BuNrfFcQ2Q&feature=youtu.be) which was created entirely with Surge. Additionaly he and chose to share [the patches used to create the composition](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/Psiome%20Send%20Sound.rar) with the rest of the community.

He then used the AJ Young BassTables to create a [set of patches he used to create an upcoming album](https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/Additional%20Content/Psiome-Album.7z) which he also chose to share.

Thanks to Psiome Sound for choosing to share these great patches with us! 

## Content coming in 1.7 you can download today

Dan Maurer expanded his patch set with a set of Wave motion patches. These are in our nightly and will be in 1.7, but you can [download them for surge 1.6.6 now!](https://github.com/surge-synthesizer/surge-synthesizer.github.io/raw/master/assets/wiki/Additional%20Content/Dan_Maurer_Wave_Motion.zip)

## Content at KVR

At the [Surge KVR page](https://www.kvraudio.com/product/surge-by-vember-audio/details) there are a collection of user provided
[banks and patches](https://www.kvraudio.com/product/surge-by-vember-audio/downloads) and some collections of
[wavetables and soundware](https://www.kvraudio.com/product/surge-by-vember-audio/sounds). These patches have, by and large, not been tested by the surge team.
