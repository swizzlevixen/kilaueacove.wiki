This is all very much a WIP. I need to go back and document stuff I've already done.

## Parts

- [Raspberry Pi 2 Model B V1.1](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/)
- Adafruit [NeoPixel Digital RGB LED Strip - Black 60 LED](https://www.adafruit.com/products/1461)
    - 4.066 meters, 244 LEDs total
    - Cut in five strips of 41px + one strip of 39 *(because I killed two pixels when first soldering them),* each on a top or bottom of a shelf
- SanDisk Ultra Micro SD HC I — 16 GB
- Edimax USB Wi-fi adapter
- Adafruit [12mm Diffused Thin Digital RGB LED Pixels (Strand of 25) - WS2801](https://www.adafruit.com/products/322)
    - (2) strands, 50 LEDs total
    - I'm calling these [PaleoPixels](https://github.com/bobtiki/Lava-Lounge/blob/master/tikinook/paleopixel.py)

## Raspberry Pi Setup

### System Setup

- Install Raspbian:
    - Installing with [NOOBS](https://www.raspberrypi.org/documentation/installation/noobs.md)
    - Download the [NOOBS Installer](https://www.raspberrypi.org/downloads/noobs/). I used V1.8.0, released 2016-02-29.
    - Unzip the NOOBS package.
    - Download and use [SD Formatter](https://www.sdcard.org/downloads/formatter_4/) to format the SD card as FAT. I named it `TIKINOOK`.
    - Copy all files from the `NOOBS_v1_8_0` folder into the root of the SD card.
    - Eject the SD card and insert in the Raspberry Pi. Hook up the Pi to Ethernet, an HDMI display, and a USB keyboard and mouse, then connect the Micro USB power.
    - When NOOBS boots, check the box for Raspbian, and click Install. Confirm you want to overwrite the SD card.
        - *Note: The full Raspbian install probably contains a lot of unnecessary stuff, but I haven't whittled down to exactly what I need for the Tiki Nook. Still, should be OK.*
    - Go get a cup of coffee while Raspbian installs.
    - ***more to come***
- Use the [Adafruit Respberry Pi Finder](https://learn.adafruit.com/the-adafruit-raspberry-pi-finder/overview) to connect to the headless Pi over the network and set up the bootstrap process.
- **A bunch of other stuff.**

### Other Libraries

- Installing OpenCV on the Raspberry Pi
    - [How to install OpenCV 3 on Raspbian Jessie](http://www.pyimagesearch.com/2015/10/26/how-to-install-opencv-3-on-raspbian-jessie/)
    - *2016-03-08 - I realize I had installed a bunch of software on the Pi that was unneeded, and the OpenCV compile was failing, so I'm wiping it and starting from scratch. I am cleaning up the above steps as I go.*

## Wiring and Hardware

- 2016-03-06 - Distributing power along one side of the nook shelves, so that we get better voltage and truer colors to more pixels
    - I don't really think this is working. According to [Adafruit "Powering NeoPixels"](https://learn.adafruit.com/adafruit-neopixel-uberguide/power), I need 60 / pixel for max brightness on 294 pixels, which is ~18A. My current power supply is only 10A -- fine for most color work, but for bright white, it's not gonna work. (HAHAHA and my mains circuit is only 15A, so obviously this will work perfectly.)
