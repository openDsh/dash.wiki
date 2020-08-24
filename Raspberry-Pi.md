**# Raspberry Pi Specific Instructions**

## Prerequisites

The following packages have been used while developing this application.
> **(NOTE some things may be missing and others are not actually needed)**

**1. Install the following packages:**

```
sudo apt update
sudo apt install alsa-utils cmake libboost-all-dev libusb-1.0.0-dev libssl-dev libprotobuf-dev protobuf-c-compiler protobuf-compiler libqt5multimedia5 libqt5multimedia5-plugins libqt5multimediawidgets5qtmultimedia5-dev libqt5bluetooth5 libqt5bluetooth5-bin qtconnectivity5-dev pulseaudio librtaudio-dev librtaudio6 libkf5bluezqt-dev libtag1-dev qt5-default qml-module-qtquick2 qtdeclarative5-dev qtmultimedia5-dev qml-module-qtquick* qml-module-qtmultimedia qml-module-qt-labs-settings qml-module-qt-labs-folderlistmodel libqt5xmlpatterns5-dev qml-module-qtbluetooth libqt5charts5 qml-module-qtcharts build-essential openssl libglib2.0-dev libboost-dev libudev-dev libgstreamer1.0-dev gstreamer1.0-plugins-base-apps gstreamer1.0-plugins-bad gstreamer1.0-libav gstreamer1.0-alsa libgstreamer-plugins-base1.0-dev gstreamer1.0-pulseaudio libfaad-dev libfftw3-dev librtlsdr-dev libusb-1.0-0-dev mesa-common-dev libglu1-mesa-dev zlib1g-dev portaudio19-dev libsndfile1-dev libsamplerate0-dev bluez bluez-obexd pulseaudio-module-bluetooth  qml-module-qtbluetooth qml-module-org-kde-bluezqt qtbase5-private-dev libcanberra-dev libgconf2-dev libpulse-dev libmp3lame-dev libsoapysdr-dev libmpg123-dev
```
_Before compiling, navigate to the [qt-gstreamer](https://github.com/robert5974/dash/wiki/qt-gstreamer) section of the sidebar and follow the instructions, then return to step 2_

Continue following the steps to build dash.

**2. Run the following commands to build the ilclient:**
```
cd /opt/vc/src/hello_pi/libs/ilclient
make
```

**3. Clone the repo:**
```
cd ~
git clone --recursive https://github.com/Opendsh/dash
cd dash
```
**4. Compile dash:**
```
cmake -DRPI_BUILD=True -DGST_BUILD=True -DCMAKE_BUILD_TYPE=Release ../
make
```

**6. Continue to [Running dash](https://github.com/robert5974/dash/wiki/Running)**
