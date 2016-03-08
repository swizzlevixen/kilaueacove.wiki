This is all very much a WIP. I need to go back and document stuff I've already done.

## Parts

- Raspberry Pi 2 Ver. B with Raspbian.
- Neopixels
- WS2801 Pixels (I'm calling these PaleoPixels)

## Setup

- A bunch of other stuff.
- 2016-03-06 - Distributing power along one side of the nook shelves, so that we get better voltage and truer colors to more pixels
    - I don't really think this is working. According to [Adafruit "Powering NeoPixels"](https://learn.adafruit.com/adafruit-neopixel-uberguide/power), I need 60 / pixel for max brightness on 294 pixels, which is ~18A. My current power supply is only 10A -- fine for most color work, but for bright white, it's not gonna work. (HAHAHA and the circuit is only 15A, so obviously this will work perfectly.)
- Installed FFmpeg for video animation loading
    - [Read and Write Video Frames in Python Using FFMPEG](https://zulko.github.io/blog/2013/09/27/read-and-write-video-frames-in-python-using-ffmpeg/)
    - Install and compilation done with a combination of [Installing FFMPEG for Raspberry Pi](http://www.jeffreythompson.org/blog/2014/11/13/installing-ffmpeg-for-raspberry-pi/) and [How to Compile ffmpeg on a Raspberry Pi](https://www.bitpi.co/2015/08/19/how-to-compile-ffmpeg-on-a-raspberry-pi/) (see [my log](https://github.com/bobtiki/Lava-Lounge/blob/master/tikinook/installing-ffmpeg.log)). With the `make -j4` option, compiling went relatively quickly.
    - After all of that installation rigamarole, this was a mistake. It's such a pain in the ass to translate FFmpeg's output into a format that I want to use in the Python script that it's not worth it. Trying OpenCV next.
- Installing OpenCV on the Raspberry Pi
    - Using [How to install OpenCV 3 on Raspbian Jessie](http://www.pyimagesearch.com/2015/10/26/how-to-install-opencv-3-on-raspbian-jessie/)
    - 


