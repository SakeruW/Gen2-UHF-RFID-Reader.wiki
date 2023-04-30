# x86 System
You can refer to [this wiki](https://github.com/tomyummmm/Gen2-UHF-RFID-Reader/wiki) for a more detailed x86 setup. The rest of this page will focus on the setup of Raspberry Pi 4B.

# RPi System
Both Ubuntu 20.04(No GUI) and Raspberry Pi Os with Desktop(Feb 2023) have been tested.

# Preparation
First, grant the build-script provided in the repo permission

`chmod a+x ./build-script`

and then run

`./build-script prereqs`

This will automatically install the prerequisites.

If there is an error while installing, you may want to install it manually following [these instructions](#Mannual)

# Setting environment variables
## Python site packages
`echo 'export PYTHONPATH=/usr/local/lib/python3/dist-packages:/usr/local/lib/python3/site-packages:$PYTHONPATH' >> ~/.bashrc`

`echo 'export PYTHONPATH=/usr/local/lib/python3/dist-packages:/usr/local/lib/python3/site-packages:$PYTHONPATH' >> ~/.profile`

## LD library
`echo 'export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH' >> ~/.bashrc`

`echo 'export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH' >> ~/.profile`

## Source them
`source ~/.bashrc`

`source ~/.profile`
## Restart
**Restart to take effect.**

# GNU Radio and UHD
Note that the installation **order matters**. GNURadio will check for UHD during installation.

1. Install UHD ``` sudo apt install libuhd-dev uhd-host```
2. Install GNURadio 3.8.x 
    ```
    sudo add-apt-repository ppa:gnuradio/gnuradio-releases 
    sudo apt-get update 
    sudo apt-get install gnuradio python3-packaging 
    ```

# Download FPGA Images
Download using ```uhd_images_downloader```

Or by running ```sudo /usr/local/lib/uhd/utils/uhd_images_downloader.py```. The path to /uhd might vary.

# Apply UDEV Rules
```
sudo cp /usr/local/lib/uhd/utils/uhd-usrp.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```

# Verification
```uhd_find_devices``` should report B205mini connected

# Install gr-rfid
```
git clone https://github.com/SakeruW/Gen2-UHF-RFID-Reader.git
cd Gen2-UHF-RFID-Reader
cd gr-rfid
mkdir build
cd build
cmake ..
sudo make install
 ```

# Mannual
This section is for manual installation of prerequisites, you do not have to follow this section if the above instructions work fine.

```
sudo apt get install autoconf automake build-essential ccache cmake cpufrequtils doxygen ethtool 
sudo apt get install fort77 g++ gir1.2-gtk-3.0 git gobject-introspection gpsd gpsd-clients 
sudo apt get install inetutils-tools libasound2-dev libboost-all-dev libcomedi-dev libcppunit-dev 
sudo apt get install libfftw3-bin libfftw3-dev libfftw3-doc libfontconfig1-dev libgmp-dev libgps-dev 
sudo apt get install libgsl-dev liblog4cpp5-dev libncurses5 libncurses5-dev libpulse-dev 
sudo apt get install libqt5opengl5-dev libqwt-qt5-dev libsdl1.2-dev libtool libudev-dev libusb-1.0-0 
sudo apt get install libusb-1.0-0-dev libusb-dev libxi-dev libxrender-dev libzmq3-dev libzmq5 
sudo apt get install ncurses-bin python3-cheetah python3-click python3-click-plugins 
sudo apt get install python3-click-threading python3-dev python3-docutils python3-gi python3-gi-cairo 
sudo apt get install python3-gps python3-lxml python3-mako python3-numpy python3-numpy-dbg 
sudo apt get install python3-opengl python3-pyqt5 python3-requests python3-scipy python3-setuptools 
sudo apt get install python3-six python3-sphinx python3-yaml python3-zmq swig wget libcodec2-dev 
sudo apt get install libgsm1-dev libi2c-dev libsqlite3-dev libwxgtk3.0-gtk3-dev freeglut3-dev python3-pip
```

