# Welcome to the Sonic-Interactions wiki!
This is a research project to explore new ways of creating musical instruments. The initial goal is to use a Raspberry Pi with an open-source stack to create an audio toolkit that can be used to alter or create sounds. The Raspberry Pi was chosen because it's small enough to embed into an existing instrument and get sound input to modify and filter.

## Sonic Interactions Pi Kit

### Hardware
* [Raspberry Pi](https://www.raspberrypi.org) - Linux Microprocessor
* [Lots of Pots (LOP) Board](https://moderndevice.com/product/lots-of-pots-lop-board-for-raspberry-pi/)
* [USB Audio IO](https://www.adafruit.com/product/1475)

### System Software
* [Raspbian Stretch OS](https://www.raspberrypi.org/downloads/raspbian/)
* Enable SPI (Raspberry Pi configuration -> Interfaces tab)
* install python library spidev
`sudo pip install spidev` (unnecessary if running Raspbian Stretch)

### Python

### PureData
Once you have the latest version of “Raspbian”. With the latest upgrade the ALSA utility should be installed. On the Raspberry Pi, type the following command in the console:

`sudo apt-get install puredata`

#### Install PD Libraries and Externals

* mapper.pd
* cyclone

*unnecessary but useful libraries*

* deken-plugin
* mrpeach
* zexy

Resources for Pd
* [Modulation](http://msp.ucsd.edu/techniques/v0.11/book-html/node75.html)
* [Analogue Style Sequencer](http://msp.ucsd.edu/techniques/v0.11/book-html/node55.html)

### Other software to consider:
#### Alternatives to Pd
##### Csound
The most widely-used patchable audio DSP environment is certainly Barry Vercoe's [Csound](https://csound.com), which differs from Pd in being text-based (without a Graphical User Interface). This is an advantage in some respects and a disadvantage in others. Csound is better adapted than Pd for batch processing and it handles polyphony much better than Pd does. On the other hand, Pd has a better developed real-time control structure than Csound.

##### SuperCollider
James McCartney's [SuperCollider](https://supercollider.github.io/) is more text-oriented than Pd, but like Pd is explicitly designed for real-time use. SuperCollider has powerful linguistic constructs which make it a more suitable tool than Csound for tasks like writing loops or maintaining complex data structures.

##### Max MSP
Pd has a widely-used sibling, Cycling74's commercial program [Max/MSP](https://cycling74.com/products/max/) (the others named here are all open source). Both beginners and system managers running multi-user, multi-purpose computer labs will find Max/MSP better supported and documented than Pd. It's possible to take knowledge of Pd and apply it in Max/MSP and vice versa, and even to port patches from one to the other, but the two aren't truly compatible.

_(this section is an edited version of the [introduction to Miller Puckette's Pd book online](http://msp.ucsd.edu/techniques/v0.11/book-html/node15.html))_