As of 1.6.4.1 Surge works and installs correctly on macOS Catalina.

Surge 1.6.4 works on MacOS Catalina, **but the released Surge Installer will not correctly install the synth assets.** This means if you download and run the numbered installer, you will get a surge which immediately pops error dialogs saying it is mis-installed. 

We have a fix for this in team Surge, and plan to do a 1.6.4.1 release in the next week. If you are on macOS Catalina and want to run surge now, you have two options

1. Go to https://surge-synthesizer.github.io/ and download a nightly. The nightly is basically identical to 1.6.4 except it contains the catalina fixes.

2. Install surge 1.6.4 and grab the resources you need from the command line. To do that, follow these instructions.

- Install surge using the installer from https://surge-synthesizer.github.io or with `brew cask install surge-synthesizer`
- Run your DAW and load surge. At this point surge should look something like this:<br><img src="https://user-images.githubusercontent.com/11078351/69549383-d1d59780-0f5e-11ea-81f4-a51d61d1a556.png" width="50%">
- Open a terminal and type the following commands. You will be prompted for your password on the last command. 
```
cd /tmp
mkdir S
cd S
git clone https://github.com/surge-synthesizer/surge.git
cd surge
sudo rsync -r --delete "resources/data/" "/Library/Application Support/Surge/"
```
- Restart surge. It should work correctly.