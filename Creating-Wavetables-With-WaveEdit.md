<a name="waveedit"></a>
# Creating Surge Wavetables with WaveEdit

WaveEdit is an open-source tool offered by Synthesis Technology, it was created to make Wavetables for their hardware synths but can also create Wavetables for Surge:  
[WaveEdit downloads](http://synthtech.com/waveedit/)

This guide won't be a how to on using WaveEdit, but just displays some ways of using it with Surge's python tools. You can reference [THIS WIKI HERE](https://github.com/surge-synthesizer/surge-synthesizer.github.io/wiki/Creating-Wavetables-For-Surge#wtool) for more info on the tools.

When using WaveEdit with the Surge command line tools keep these things in mind:
1. The Waveform created by WaveEdit are 256 samples long.
2. The WAV file Wavetables created by WaveEdit are 64 cycles long, no more no less.
3. WaveEdit WAV's are 16 bit, and will likely cause clipping in Surge. Make sure to normalise them to a "safe" level with the Surge team python tools or using another method. This is [covered here in this Wiki page.](https://github.com/surge-synthesizer/surge-synthesizer.github.io/wiki/Creating-Wavetables-For-Surge#wtool)

<a name="wtool"></a>
## Using WaveEdit with wt-tool.py

If you'd like to create " .wt" format Wavetables using WaveEdit here are two ways you can export the individual Waves from WaveEdit and process them using wt-tool.

**1. Export All Waves:**
* export each waveform to an individual file and create at WT with wt-tool.py.
* you will still get 64 Waves, but you can delete some if they are not needed.
BASH EXAMPLE:
 ````sh
 python3 /location-of-scripts/wt-tool.py -a create -n half -d your-folder -f yourNewTable.wt
 ````

<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/WavetablePages/saveWaves.png?raw=true">

**2. Export Individual Waves:**
 * right-click on the wave you'd like to export "Save Wave As..."
 * export individual waveforms and use wt-tool.py to create a waveform.
 * this is neat becayse you could use this to make a Wavetable with just a few cycles (Surge will interpolate between them)
 
 BASH EXAMPLE:
 ````sh
 python3 /location-of-scripts/wt-tool.py -a create -n half -d your-folder -f yourNewTable.wt
 ````
    
<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/WavetablePages/saveWaveAs.png?raw=true">

<a name="tag"></a>
## Using WaveEdit with add-surge-metadata.py

You can export Wavetables from WaveEdit using Save Bank As... from the "File" menu.  
This will create a single WAV file which consists of 64 256 sample cycles.  

Afterwords use " normalize-i16-to-i15.py " and " add-surge-metadata.py "  
To make the WAV usable by Surge!!!  

BASH EXAMPLE
````sh
python3 /location-of-scripts/normalize-i16-to-i15.py -n half your-wavetable.wav
pythone /location-of-scripts/add-surge-metadata.py -i -s 256 your-wavetable.wav
````


<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/WavetablePages/saveBank.png?raw=true">




## A Fun Way To Make A Robot Voice Wavetables In WaveEdit

If you have followed the [Creating Wavetables](THIS WIKI HERE](https://github.com/surge-synthesizer/surge-synthesizer.github.io/wiki/Creating-Wavetables-For-Surge#install) guide you will have downloaded the command line package espeak!

If you haven't downloaded it yet, do so now. If you need instructions[this section of the Wiki](https://github.com/surge-synthesizer/surge-synthesizer.github.io/wiki/Creating-Wavetables-For-Surge#install) should help! 

Run the following command from the commandline:
````sh
espeak hello
````

If espeak is successfully installed you should hear a robot voice say "hello".  
Lets turn this into an audio file so we can use it with WaveEdit!!  

Lets create a folder for this, I'll make one on my desktop:
````sh
mkdir ~/Desktop/GreetingTable
cd ~/Desktop/GreetingTable
````

The following command will take the output of espeak and output it into a wav file, you can make it say whatever you want! I'm using a greeting. You need quotations if you want to do more than one word.
````sh
espeak "hello, how are you?" --stdout > greeting.wav
````

You can use the "play" command (it's part of SoX so you will need to also make sure you have [installed sox](https://github.com/surge-synthesizer/surge-synthesizer.github.io/wiki/Creating-Wavetables-For-Surge#install)) to test that "greeting.wav" sounds ok.

````sh
play ./greeting.wav
````

Now time to open WaveEdit!!  
In WaveEdit start a new bank, head to the import tab, and select browse.  
Go to wherever you just made your espeak file!!  

<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/WavetablePages/import.gif?raw=true">

There is a number of options for how to import the table, I want to get rid of the empty space at the end so this is what my import options look like:

<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/WavetablePages/greeting.png?raw=true">

Click "import" at the bottom when you are happy with what you are importing.
Head back to the Waveform Editor tab and try playing your Wavetable.
Make sure your Morph speed is not at 0hz if you want to hear the whole table.

<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/WavetablePages/playTable.gif?raw=true">

You will probably notice a lot of clicks and distortion, this is because WaveEdit doesn't alighn the imported cycles to "Zero Crossings".  
We can alieviate the distortion with a quick process in the Effect Editor Tab!  
Head down to the bottom of the Effect Editor Tab and select "Cycle All".  
This will fade the edges of each cycle to smooth the sound.  
If you are happy enough with the result, click "Bake" to commit the changes to the Waves.  

<img src="https://github.com/surge-synthesizer/surge-synthesizer.github.io/blob/master/assets/wiki/WavetablePages/cycleOn.gif?raw=true">
  
### Wrapping Up!!!
Once you are happy with the waveforms use the instructions from above to make a Surge Wavetable using [wt-tool.py](#wtool) or [add-surge-metadata.py](#tag)



