We work as hard as we can to make sure all the versions of Surge work with your favorite DAWs on your favorite operating systems. As of 1.6.2, we ship a VST2, VST3, AU, and LV2 and ship them on Windows (32 and 64 bit), macOS, and Linux. This document gives you a guide on which to pick and points out some known incompatibilities and workarounds. We keep it up to date as users report progress or issues.

The general guidance we provide is: 
- on macOS prefer in order the AU, VST3 then VST2; 
- on windows prefer the VST3 over the VST2 except in Cubase, and 
- on linux, your choice is very DAW and distribution dependent. 

There are some exceptions to this rule. 

We have a list of known DAW issues.
- In Cubase on Windows and Mac, the VST3 pitch bend and other non-note midi controller support is broken; prefer the VST2 for now. [Subscribe to this issue for updates](https://github.com/surge-synthesizer/surge/issues/1050)
- In Cakewalk for Windows and Tracktion on Windows and Linux, the zoom system is broken; see the notes on Zoom below
- In Reaper, the VST2 zoom will not shrink the VST2 without introducing scroll bars; prefer the VST3. [Subscribe to this issue for updates](https://github.com/surge-synthesizer/surge/issues/1178)

The Linux situation is currently more complicated. Depending on your distribution and DAW you may need to try several plugin flavors, and may have deficiencies even in the working version you pick.
- The VST3 builds on linux and works in Reaper but not currently in Bitwig. No other Linux hosts support VST3.
- The VST2 works in the hosts we have tried, but on Linux cannot zoom below 100% in any host
- The LV2 works but has a collection of difficulties in modifying internal state which may make saving and restoring state - especially in Ardour - inconsistent 

*Special note: What to do with a host with broken zoom*

Some hosts don’t zoom properly. If you use the zoom menu you will find the resulting larger or smaller UI clipped or misdrawn. This is generally caused by (1) the VST2 API not really supporting zoom so we have wedged it in; (2) DAW support being uneven in some versions and (3) these zoom problems are a bad combination of being super hard and super boring to debug and fix. (If you are reading this and are a plugin developer who wants to chip in we would love your contribution)

But the default zoom mechanism means when you start a new Surge instance with a default zoom set, the plugin will draw properly. So if you are in a host which does not properly support zoom the right steps are

1. See if it is listed above; if not open a github issue for us (here)[https://github.com/surge-synthesizer/surge/issues].
2. Start the synth. It will draw properly. Use the menu item “menu/zoom/set default zoom to...”
3. In the box enter an integer for your new default zoom. For instance, “150” for 150% zoom.
4. Delete your track and add a new track with a surge in your DAW. That DAW should be at 150% as will all other instances in the future.

If you wish you can also edit `~/Documents/Surge/SurgeUserDefaults.xml` and adjust the zoom accordingly, if you are the kind of person who is comfy editing XML configuration files directly. 