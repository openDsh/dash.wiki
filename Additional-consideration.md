# Additional Considerations

Future contributions and changes may require documentation to be expanded.  All that information will be documented here.
**NOTE:** _The install script will create and configure all of the items below except for the brightness module (because not everyone has that display)._

**Some things to consider when configuring your system:**

*	Utilize the experimental gl driver with Fake KMS for qt-gstreamer usage (explained below)
*	Set the background color to black and hide any desktop elements (icons, panel, dock, etc.)
*	Set USB permissions (explained below)

## Enable GL Driver on Raspberry Pi
### 1. Open a terminal
### 2. Run the following command:
```
sudo raspi-config
```
Using the arrow keys, Choose **Advanced Options > GL Driver > G2 GL (Fake KMS) OpenGL desktop driver with fake KMS > Ok > Finish > Reboot**

## Create Secure udev Rules

In order to use OpenAuto with Linux-based OS (i.e. RaspbianOS), a rule must be created that allows communication with USB devices in R/W mode. 

**NOTE - ```sudo``` must be used when creating the rules file due to the permissions on the directory in this location**

### 1. Create secure udev rules for OpenAuto purposes by doing the following:

```
cd /etc/udev/rules.d
sudo nano openauto.rules
```

### 2. Copy and paste the below rule:

```
SUBSYSTEM=="usb", ATTR{idVendor}=="*", ATTR{idProduct}=="*", MODE="0660", GROUP="plugdev"
```
_**NOTE - This rule allows for any USB device to be opened in R/W mode by any app installed on the system. It is considered unsecure.**_


### 3. If you have the official Raspberry Pi 7" touchscreen, add the following rule as well (if not, skip this step):

```
# udev rules to allow write access to all users for Raspberry Pi 7" Touch Screen
SUBSYSTEM=="backlight",RUN+="/bin/chmod 666 /sys/class/backlight/%k/brightness"_
```

### 4. Save the file by pressing **Ctrl+x**, press **y** to accept the filename, then press **Enter**

### 5. Reboot your device.


