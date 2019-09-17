We work as hard as we can to make sure all the versions of Surge work with your favorite DAWs on your favorite operating systems. As of 1.6.2, we ship a VST2, VST3, AU, and LV2 and ship them on Windows (32 and 64 bit), macOS, and Linux. This document gives you a guide on which to pick and points out some known incompatibilities and workarounds. We keep it up to date as users report progress or issues.

The general guidance we provide is: 
- on macOS prefer in order the AU, VST3 then VST2; 
- on windows prefer the VST3 over the VST2, and 
- on linux, your choice is very DAW and distribution dependent. 

There are some exceptions to this rule. 

We have a list of known DAW issues.
- In Cubase on Windows and Mac, the VST3 pitch bend support is broken; prefer the VST2 for now
- In Cakewalk for Windows and Tracktion on Windows and Linux, the zoom system is broken; see the notes on Zoom below
- In Reaper, the VST2 zoom will not shrink the VST2 without introducing scroll bars; prefer the VST3.

The Linux situation is currently more complicated. Depending on your distribution and DAW you may need to try several plugin flavors, and may have deficiencies even in the working version you pick.
- The VST3 builds on linux and works in Reaper but not currently in Bitwig. No other Linux hosts support VST3.
- The VST2 works in the hosts we have tried, but on Linux cannot zoom below 100% in any host
- The LV2 works but has a collection of difficulties in modifying internal state which may make saving and restoring state - especially in Ardour - inconsistent 
