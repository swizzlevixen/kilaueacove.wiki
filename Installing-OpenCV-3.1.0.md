*Instructions based on [PyImageSearch's great instructions](http://www.pyimagesearch.com/2015/10/26/how-to-install-opencv-3-on-raspbian-jessie/), updated for OpenCV 3.1.0 and my particular `virtualenv` name. We're using Python 2.7, because I'm not sure if some of the libraries I want to use for the Volcano project are ported to Python 3.*

## Install Dependencies

```
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo rpi-update
$ sudo reboot
$ sudo apt-get install build-essential git cmake pkg-config
$ sudo apt-get install libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev
$ sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
$ sudo apt-get install libxvidcore-dev libx264-dev
$ sudo apt-get install libgtk2.0-dev
$ sudo apt-get install libatlas-base-dev gfortran
$ sudo apt-get install python2.7-dev python3-dev
```

## Grab the OpenCV source code

```
$ cd ~
$ wget -O opencv.zip https://github.com/Itseez/opencv/archive/3.1.0.zip
$ unzip opencv.zip
$ wget -O opencv_contrib.zip https://github.com/Itseez/opencv_contrib/archive/3.1.0.zip
$ unzip opencv_contrib.zip
```

## Set up Python

This first bit won't be necessary if you ran the Adafruit bootstrapper, since that already installs `pip`:

```
$ wget https://bootstrap.pypa.io/get-pip.py
$ sudo python get-pip.py
```

Then get `virtualenv` installed:

```
$ sudo pip install virtualenv virtualenvwrapper
$ sudo rm -rf ~/.cache/pip
$ sudo nano ~/.profile
```

Add these lines to the bottom of `~/.profile`:

```
# virtualenv and virtualenvwrapper
export WORKON_HOME=$HOME/.virtualenvs
source /usr/local/bin/virtualenvwrapper.sh
```

Then reload `.profile` and make our `virtualenv`:

```
$ source ~/.profile
$ mkvirtualenv tikinook
```

Not right now, but when you reboot your RPi, you may need to erload profile, and you will need to re-activate your virtual environment:

```
$ source ~/.profile
$ workon tikinook
```

Now:

```
(tikinook)$ pip install numpy
```

## Compile and install OpenCV

```
(tikinook)$ cd ~/opencv-3.1.0/
(tikinook)$ mkdir build
(tikinook)$ cd build
(tikinook)$ cmake -D CMAKE_BUILD_TYPE=RELEASE \
    -D CMAKE_INSTALL_PREFIX=/usr/local \
    -D INSTALL_C_EXAMPLES=OFF \
    -D INSTALL_PYTHON_EXAMPLES=ON \
    -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib-3.1.0/modules \
    -D BUILD_EXAMPLES=ON ..
(tikinook)$ make -j4
(tikinook)$ sudo make install
(tikinook)$ sudo ldconfig
```

## Finishing the install

Check to make sure OpenCV is installed.

```
(tikinook)$ ls -l /usr/local/lib/python2.7/site-packages/
```

You should see:

```
total 1636
-rw-r--r-- 1 root staff 1675144 Oct 17 15:25 cv2.so
```

Symlink the OpenCV bindings into our `tikinook` virtual environment:

```
(tikinook)$ cd ~/.virtualenvs/tikinook/lib/python2.7/site-packages/
(tikinook)$ ln -s /usr/local/lib/python2.7/site-packages/cv2.so cv2.so
```

## Verifying your OpenCV install

```
$ workon tikinook
(tikinook)$ python
>>> import cv2
>>> cv2.__version__
'3.1.0'
```

