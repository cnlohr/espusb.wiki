##Table of Content
- Building the toolchain
  - [Building under Espressif SDK](https://github.com/cnlohr/espusb/wiki/Getting-Started-Guide#building-the-toolchain)
  - [Building under Docker container](https://github.com/cnlohr/espusb/wiki/Getting-Started-Guide#building-under-a-docker-container)
- Building esp82xx
- Building espusb
- Run HID example

##Building the toolchain

This tutorial assumes that you haven't compiled your toolchains yet and it is a good start for new beginners. Also, this tutorial assumes that you're using Linux (in my case Ubuntu 16.04) but it should work on any Linux system.

###Building under Espressif SDK

This tutorial is taken from [https://github.com/pfalcon/esp-open-sdk](https://github.com/pfalcon/esp-open-sdk), please consider using their tutorial to build the complete toolchain, it provides more options like building SDK with less binary blobs. 

I used Ubuntu 16.04, so the installation

```
$ sudo apt-get install make unrar autoconf automake libtool gcc g++ gperf \
    flex bison texinfo gawk ncurses-dev libexpat-dev python-dev python python-serial \
    sed git unzip bash help2man wget bzip2
```

Later Debian/Ubuntu versions may require:

```
$ sudo apt-get install libtool-bin
```

Create an esp8266 folder, just to be neat:

```
mkdir ~/esp8266/
cd ~/esp8266/
```

Git clone the esp-open-sdk and make it:

```
git clone --recursive https://github.com/pfalcon/esp-open-sdk.git
cd esp-open-sdk/
make
export PATH=~/esp8266/esp-open-sdk/xtensa-lx106-elf/bin:$PATH
cd ..
```

WARNING: ESPUSB doesn't work with ESP8266_NONOS_SDK v2.0 and above yet. Please download and use v1.5.4 and below.

Download the ESP8266 nonos sdk v1.5.1 from espressif:

```
wget --content-disposition "http://bbs.espressif.com/download/file.php?id=1046"
unzip ESP8266_NONOS_SDK_V1.5.1_16_01_08.zip
```

### Building/flashing under a Docker container

**First install Docker and git on your system (and updated)**

[Ubuntu docker, docker-esp-sdk](https://github.com/T-vK/docker-esp-sdk)
This one worked for me:

Build the docker image (takes about 60-90 minutes)

``` bash
git clone https://github.com/T-vK/docker-esp-sdk.git
cd docker-esp-sdk
sudo docker build -t tavk/esp-sdk:0.1.0
```

Instead of building it you could also just download it, if you trust the author:  
`sudo docker pull tavk/esp-sdk:0.1.0`

Now assuming that your esp is connected at `/dev/ttyUSB0` and you cloned the espusb project to `/home/debian/espusb`, you can build and flash espusb by simply running this command:  

``` bash
sudo docker run -t -i -u esp \
--device=/dev/ttyUSB0 \
-v /home/debian/espusb:/home/esp/shared_project \
-e SDK_VERSION='1.5.3' \
tavk/esp-sdk:0.1.0 \
make ESP_ROOT=/home/esp/esp-open-sdk burn
```

You could of course put this long command in a bash script to make your life a bit easier.  

Other dockers:
[Ubuntu docker, esp8266-docker-buildbox](https://github.com/zoobab/esp8266-docker-buildbox/blob/master/Dockerfile)
[Ubuntu docker, vowstar](https://github.com/vowstar/esp8266)

## Building esp82xx
## Building espusb

###Hardware Schematics diagram

![ESPUSB minimal schematics](https://github.com/leopck/espusb/blob/master/qwe.JPG)

## Run HID example