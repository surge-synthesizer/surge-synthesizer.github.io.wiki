## About the Dependencies

The list of dependencies you'll find in the [README](https://github.com/surge-synthesizer/surge/blob/main/README.md#linux), is based on Ubuntu 18.04 and 20.04 LTS. <br/>
The exact package names may be different for other distros. <br/>
The compiler may notify you that it cannot find `libcurl`, `webkit2gtk-4.0` and `gtk+-x11-3.0` <br/>
should you not have it installed. These are JUCE dependencies Surge itself does not use. <br/>
You can install them if you want to silence the message but Surge will build fine without. <br/>
Likewise JACK is only mandatory if you want to build the standalone version of Surge.

## Binary Installers

The Surge team makes Linux .deb and .rpm files available for the surge distribution at <br/>
https://surge-synthesizer.github.io. <br/>
These are built on an Ubuntu 18.04 VM in our azure pipeline from source, packaged as .deb and .rpm files <br/>
using the `surge-xt-distribution` target (src/cmake/lib.cmake) and made available as binaries. <br/>
You can download the .deb file for example and install it with `dpkg` as you would any other binary distribution.

## Platforms

Surge is buildable from source on a wide variety of platforms.<br/>
If you would like to build a version consistent with a release, each of our release points are available <br/> 
in a `release/version` branch (for instance `release/1.6.1.1`) in our github repo; <br/>
and the nightly .deb is built from the head of main on each push to main.

Surge is also available in a few other ways, though, maintained by volunteers as assets and build scripts <br/>
stored in appropriate distro repos away from this core Surge distribution. <br/>
If you are making Surge available through your distribution and would like to be added here, <br/>
please just open a GitHub issue.

## Surge in KXStudio

@falkTX packages up Surge as one of the synthesizers in KXStudio.  <br/>
You can find out all about the KX distribution at https://kx.studio

KX builds install with a version change to make sure KX overwrites other installs.  <br/>
This means if you install 1.9 from a .deb file, KX will overwrite it. To avoid this,  <br/>
pin the `surge-synthesizer` and `surge-data` packages as discussed [here](https://github.com/KXStudio/KXStudio/issues/14).

1. Create a file in the directory `/etc/apt/preferences.d`  <br/>
named `surge-synthesizer` with the following content:
```bash
#
# apt pinning for installing Surge 1.9 over kxstudio
#
Package: surge
Pin: version 1.9.0
Pin-Priority: 1001
```
2. Save it and do `sudo apt update && sudo apt upgrade`
3. Surge 1.9 will pin over KX
  
- **Please note:** *For **Surge XT** the pinning is currently not necessary.*

## Surge on FreeBSD

The FreeBSD port is available at: https://www.freshports.org/audio/surge-synthesizer-lv2/

Users can install it with the command: <br/>
`pkg install surge-synthesizer-lv2` (using a binary package) <br/>
`cd /usr/ports/audio/surge-synthesizer-lv2 && make install clean`
(build and install from source)

## Surge on Arch Linux

There are efforts underway to get Surge into the mainline stable Arch. <br/>
While that is going on you can use the following provided by contributor `milkii` on the surge synth IRC:

*The release version repo is https://aur.archlinux.org/packages/surge-synthesizer-bin. <br/>
The maintainer for it is osch, not familiar with though they seem to be active enough.<br/> 
There are multiple AUR helpers - https://wiki.archlinux.org/index.php/AUR_helpers - <br/>
the best one at the moment, imo, is yay, so* : `yay -S surge-synthesizer-bin`.

*Most Arch folk will have an AUR helper installed, if not :* 

```bash
mkdir surge-synthesizer 
cd surge-synthesizer 
wget "https://aur.archlinux.org/cgit/aur.git/plain/PKGBUILD?h=surge-synthesizer-bin" -O PKGBUILD 
makepkg -si
```

*The -bin version uses the .deb binary. Arch, being rolling release, provides the latest release of software fairly quickly. <br/>
This can cause a problem for some software developed on non-rolling release distributions, like Debian/Ubuntu, <br/>
i.e., GCC 8 vs 7, or with newer library 
versions, though the older version will most likey appear in the AUR <br/>
if it's widly used.*
