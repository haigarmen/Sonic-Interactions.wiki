# Welcome to the Sonic-Interactions wiki!
This is a research project to explore new ways of creating musical instruments. The initial goal is to use a Raspberry Pi with an open-source stack to create an audio toolkit that can be used to alter or create sounds. The Raspberry Pi was chosen because it's small enough to embed into an existing instrument and get sound input to modify and filter.

## How does the Audio Toolkit work?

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

*unnecessary but useful libraries*

* cyclone
* deken-plugin
* mrpeach
* zexy
