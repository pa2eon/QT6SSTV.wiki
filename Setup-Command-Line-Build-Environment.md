This page tells you how to setup a linux computer and prepare it to be able to build the QSSTV software from the command line interface

## Linux Mint
Install LM21.1 plus all updates

## Install Non Qt Related Libraries
Execute the following commands
* sudo apt-get install g++
* sudo apt-get install libfftw3-dev
* sudo apt-get install libhamlib-dev
* sudo apt-get install libasound2-dev
* sudo apt-get install libpulse-dev
* sudo apt-get install libopenjp2-7-dev
* sudo apt-get install libv4l-dev

## Install Qt Related Libraries
Download from qt.io and run their unified installer ie
* sudo qt-unified-linux-lx64-4.5.2-online.run
(note an account is required for this - can be created for free)

Select and install the following components under Qt 6.2.4
* Desktop gcc 64-bit
* Additional libraries
* Qt Debug Information Files

Finally created a softlink using
sudo ln -s /opt/Qt/6.5.0/gcc_64/bin/qmake /usr/bin/qmake