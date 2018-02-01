# Table of Contents

1. [Quick Install](#quick-install)
2. [Detailed install](#detailed-install)

## Installation

This guide intended to help you to download and install the simulator, including all required softwares that are used in conjunction with it.

### Quick Install

The following procedures were tested on Ubuntu 17.10. If that is not your case, please refer to section [Detailed Install](#detailed-install).

#### atn-sim-ng Install
```
git clone https://github.com/icea-dev/atn-sim-ng.git
cd atn-sim-ng
make deps
make all
sudo make install
cd ..
```

#### ptracks Install
```
git clone --recursive https://github.com/mlabru/ptracks.git
```
Please, refer to https://github.com/mlabru/ptracks for more information on this project.

### Detailed Install

#### General Requirements
```
sudo apt install ssh git build-essential pkg-config autoconf automake autotools-dev libreadline-dev

sudo apt install python-qt4 python-mpi4py python-numpy python-pip python-matplotlib \
                 python-scipy python-netifaces python-ipcalc python-geopy

sudo apt install iperf tshark tcpdump nmap traceroute gpsd gpsd-clients ircd-irc2 xchat libnl-3-dev
    
```

##### Dump 1090
```
sudo apt install librtlsdr-dev librtlsdr0 rtl-sdr libusb-1.0-0-dev libusb-1.0-0
```
Please, refer to https://github.com/MalcolmRobb/dump1090 for more information on this project.

##### Common Open Research Emulator (CORE)
```
sudo apt install bash bridge-utils ebtables iproute libev-dev tcl8.5 tk8.5 libtk-img python-dev \
                 imagemagick help2man python-sphinx
```
Please, refer to https://github.com/coreemu/core for more information on this project.

##### Extendable Mobile Ad-hoc Network Emulator (EMANE)
```
sudo apt install libxml2-dev libprotobuf-dev python-protobuf libpcap-dev libpcre3-dev \
                 uuid-dev libace-dev python-stdeb debhelper python-lxml protobuf-compiler
```
Please, refer to https://github.com/adjacentlink/emane for more information on this project.

##### gps3

Install _gps3_ using pip to ensure the usage of the lastest version of it.
```
sudo pip install gps3
```
##### quagga

For wireless routing, install the Mobile Routing variant of Quagga (`quagga-mr`):
```
wget http://downloads.pf.itd.nrl.navy.mil/ospf-manet/quagga-0.99.21mr2.2/quagga-mr_0.99.21mr2.2_amd64.deb
sudo dpkg -i quagga-mr_0.99.21mr2.2_amd64.deb
```

#### Configure

Configure CORE to load the custom services of the simulator:
```
sudo rm -rf /etc/core
rm -rf ~/.core
sudo ln -s `pwd`/configs/core/etc/ /etc/core
ln -s `pwd`/configs/core/home ~/.core
```

Enable boot-time startup:
```
$ sudo update-rc.d core-daemon defaults
```

## Using ATN-SIM-NG

First, initialize the core-emu service:
```
$ sudo service core-daemon start
```

Finally, open the simulation GUI:
```
$ python atn/gui/atn-sim-gui.py
```

You can give a try on the scenario `configs/scenarios/DEMO1970.imn`.
