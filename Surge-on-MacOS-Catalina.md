This document is current as of Surge 1.6.4, Nov 25 2019

Surge works on MacOS Catalina, but the Surge Installer will not correctly install the synth assets. This means if you download and run the installer, you will get a surge which immediately pops error dialogs saying it is mis-installed. The team is aware of and working on this, but no release date is currently available.

If you are running Catalina, you can fix this by installing surge and grabbing the resources you need from the command line. While this workaround is obviously not great, it will get you making music while we figure out the problem. 

Here's the instructions

1. Install surge using the installer from https://surge-synthesizer.github.io or with `brew cask install surge-synthesizer`
2. Run your DAW and load surge. At this point surge should look something like this:<br><img src="https://user-images.githubusercontent.com/11078351/69549383-d1d59780-0f5e-11ea-81f4-a51d61d1a556.png" width="50%">
3. Open a terminal and type the following commands. You will be prompted for your password on the last command. 
```
cd /tmp
mkdir S
cd S
git clone https://github.com/surge-synthesizer/surge.git
cd surge
sudo rsync -r --delete "resources/data/" "/Library/Application Support/Surge/"
```


4. Restart surge. It should work correctly.