The [Snapp Automotive](https://www.snappautomotive.io/) development kit is based around the [VIM3 board from Khadas](https://www.khadas.com/vim3). The VIM3 is supported in the AOSP, is [listed as a reference board by Google](https://source.android.com/docs/setup/create/devices), and has lots of expansion capabilities, and is supported by a wide community including the [AOSP Devs group](https://aosp-devs.org/), [BayLibre](https://baylibre.com/), and us here at Snapp Automotive.

# Hardware list

## Main Board

The development kit components can be ordered via many online retailers and they are designed for DIY assembly. The current recommendations are;

| Component | UK Link | DE Link | US Link |
| --------- | ------- | ------- | ------- |
| VIM3 Pro Board | [Amazon](https://amzn.to/4hC5i0G) | [Amazon](https://www.amazon.de/dp/B082SBR5HL) | [Amazon](https://www.amazon.com/dp/B07WCS4Z6V) |
| VIM3 Case | [Amazon](https://amzn.to/3UHBDcE) | [Amazon](https://www.amazon.de/dp/B08316FZ6G) | [Amazon](https://www.amazon.com/dp/B07FZ7DWB7)

The board can be powered by a USB connection from a computer, so you should ensure you have a suitable USB-C cable available. The board uses the same cable for power, fastboot, and adb, so you do not need multiple cables

## Displays
> [!Note]
> Please feel free to raise a [GitHub issue](https://github.com/snappautomotive/device_snappautomotive_vim3/issues) with new displays that you've found to work well.

To see how to use the kit without displays look at the [section below](#Use-without-a-display).

The following displays have been tested and have been demonstrated to work with our AAOS images;

### Waveshare 10.1" 1280x800 IPS Display

UK Link: https://amzn.to/4egUtOR

### Waveshare 11.6" 1920x1080 LCD Touch IPS Display

UK Link: https://amzn.eu/d/hV32iWa

### Prechen 10.3" 1920x720 IPS Stretched Display

UK Link: https://www.amazon.co.uk/dp/B0DFW5H1SK

# Flashing a Pre-built Android image

>[!Note]
> Please ensure that you have installed the WiFi Antenna in the case, as shown in [this video](https://www.youtube.com/watch?v=B7_kd-i51DQ),
> failure to do so will result in poor WiFi performance. The board shown in the video may differ from your board, the only important section is the inclusion, and placement, of the WiFi antenna.

## Download a Pre-built image for the right version of Android.

We have the following prebuilt images;

### Public AAOS builds

 * [Android Automotive OS android-platform-15.0.0_r2 from the AOSP with SnappMaps](https://downloads.snappautomotive.com/vim3/35/latest)
 * [Android Automotive OS android-automotiveos-14.0.0_lts2 from the AOSP with SnappMaps](https://downloads.snappautomotive.com/vim3/34/latest)
 * [Android Automotive OS android-platform-13.0.0_r25 from the AOSP with SnappMaps](https://downloads.snappautomotive.com/vim3/33/latest)
 * [Android Automotive OS android-platform-12.1.0_r33 from the AOSP with SnappMaps](https://downloads.snappautomotive.com/vim3/32/latest)
 * [Android Automotive OS android-platform-12.0.0_r37 from the AOSP with SnappMaps](https://downloads.snappautomotive.com/vim3/31/latest)


You should extract the image into a directory where you'll do the initial flashing from.

## Prerequisites

On all platforms you will need to install the [Android SDK](https://developer.android.com/studio#android-studio-downloads) and use it to install the latest `platform-tools` release in the SDK so you have access to the `fastboot` application.

### Linux

 * `python3` and `pip3` packages for your distribution.

### Windows

* [Python3 from the Microsoft Store](https://www.microsoft.com/store/productId/9NCVDN91XZQP?ocid=pdpshare), to run the flashing tool.
* [Zadig](https://zadig.akeo.ie/), with the VIM 3 in flashing/TST mode (see below), to ensure the VIM3 is recognised during the flashing process. (Otherwise the `boot-g12.py` script will fail to find the VIM3)
* [Googles Android USB Drivers](https://developer.android.com/studio/run/win-usb), to ensure the VIM3 is recognised in fastboot mode (Otherwise it will show as "USB download gadget").

### macOS

* Python3 and pip3 from [Homebrew](https://brew.sh/)
* `libusb-compat` installed using homebrew

## Creating the Python virtual environment

The recommendation is to use a Python virtual environment to isolate all of the tools and libraries from any other installations. You can create a python virtual environment using the following python command;

```bash
python3 -m venv $HOME/khadas-flashing/
```


## Install the Flashing tools

To flash the images we use a Python tool called `pyamlboot`. You will need to install Python 3 and `pip3` to obtain the package and then run;

### Linux & macOS
```bash
$HOME/khadas-flashing/bin/pip3 install pyamlboot
```
### Windows

From your home directory (e.g. `C:\Users\myname\`);

```bash
khadas-flashing/Scripts/pip3 install pyamlboot
```

### Platform Specific Notes

#### Windows

Within the virtual environment you will also need to install the libusb wrapper;

```powershell
$HOME\khadas-flashing\Scripts\pip install libusb
```

Then add the following paths to your Windows path environment variable, with `{your_profile_home}` replaced with your users profile directiory (e.g. `C:\Users\myname\`);

```
{your_profile_home}\khadas-flashing\Lib\site-packages\libusb\_platform\_windows\x64
{your_profile_home}\khadas-flashing\Lib\site-packages\libusb\_platform\_windows\x32
```

Then reboot your machine.

#### Linux 

##### Ensure you have the USB entries for the VIM3 to be recognised in fastboot mode

These lines should be in `/etc/udev/rules.d/51-android.rules`;

```
# khadas vim3 initial flashing
# idVendor=1b8e, idProduct=c003
SUBSYSTEM=="usb", ATTR{idVendor}=="1b8e", ATTR{idProduct}=="c003", MODE="0660", GROUP="plugdev"

# khadas vim3 fastboot (initial bootloader)
# idVendor=1b8e, idProduct=fada,
SUBSYSTEM=="usb", ATTR{idVendor}=="1b8e", ATTR{idProduct}=="fada", MODE="0660", GROUP="plugdev"
SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", ATTR{idProduct}=="4e04", MODE="0666", GROUP="plugdev"
SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", MODE="0666", GROUP="plugdev"
```

If you need to add them, then you'll need to tell the `udev` system to reload and apply the rules;

```bash
sudo udevadm control --reload
sudo udevadm trigger
```

On some distributions you will need to be in the `plugdev` usergroup, and if you are not already in that group you should add yourself, then log out, and log back in again. 

If your Linux distribution does not have a `plugdev` group you can remove the `, GROUP="plugdev"` section of each line.

##### Debian 12

You will need to install `libusb` to make the bootloder flashing program work;
```bash
sudo apt install libhidapi-libusb0
```

You will also need to create a file called `/etc/lsb-release` which contains the following lines, to mimic the Ubuntu environment that the flashing tools are locked to;

```
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=22
```

##### Ubuntu

To install `libusb` on ubuntu run the following command;

```bash
sudo apt-get install libusb-dev
```

#### macOS

Within the Python virtual environment you will also need to install the libusb wrapper;

```zsh
$HOME/khadas-flashing/bin/pip3 install libusb
```

## Flash the Bootloader

> [!Note]
> Flashing the bootloader only needs to be performed once. Once the bootloader has been setup you will only need to flash the OS images to change between public and any non-public images you may obtain.

### Flashing the u-boot bootloader

To put the VIM3 into flashing mode do the following;

1. Ensure the USB-C power is disconnected.
2. Connect the USB-C power 
3. Press the middle button on the right side of th device 3 times within 2 seconds.

When the device enters flashing mode the white LED will flash blue a few times. If you look for more information on the flashing mode, it's sometimes referred to as TST mode in the Khadas documentation.

#### Linux and macOS

To flash the bootloader use the following command;

```bash
$HOME/khadas-flashing/bin/boot-g12.py u-boot_kvim3_noab.bin
```

#### Windows 

>[!Note]
> When the device is connected in the correct mode to flash it, it will appear as `GX-CHIP` under `Universal Serial Bus devices` 
> in Device Manager. If you do not see this when connecting the device in flashing mode, run Zadig.

Windows also doesn't allow python scripts to be executed directly from the command line, so you will need to use the following command;

```powershell
$HOME\khadas-flashing\Scripts\python $HOME\khadas-flashing\Scripts\boot-g12.py u-boot_kvim3_noab.bin 
```

When the device reboots into "Fastboot" mode, if you have not previously installed the "Android Bootloader Interface" driver from the Google USB Drivers pack, you will need to manually install them for the device shown as "USB download gadget". The manual installation process involves manually selecting the driver (when you are offered the option), then un-checking the "Show compatible hardware" tick box, and then selecting the "Android Bootloader Interface" option from the list.

The VIM3 isn't considered, by Windows, as a compatible device solely because Google only identifies Google devices as compatible in the drivers it distributes. The VIM3 is compatible, but, until Google adds it's fastboot USB IDs to their distributed driver, it won't be shown as such by Windows.

### Flashing the Android bootloader

You will now need to wait for the VIM3 to reboot. Once you see the fastboot text on screen you can run the following commands;

```bash
fastboot flash bootloader u-boot_kvim3_noab.bin
fastboot erase bootenv && fastboot oem format && fastboot reboot bootloader
```

**Once that has completed you will need to press the Reset button (R, closest to the USB ports).**

## Flashing the OS images

After the reboot the device should appear in the list of devices shown when you run `fastboot devices`. If it does you can flash the main Khadas image using the following command;

```bash
fastboot flash boot boot.img
fastboot flash super super.img
fastboot flash cache cache.img
fastboot flash userdata userdata.img
fastboot flash recovery recovery.img
fastboot flash dtbo dtbo-unsigned.img
fastboot reboot
```

The VIM3 should now reboot into AAOS.

# Post installation 

## Entering Fastboot mode after the first flashing

Once you have successfully flashed a build, you can enter fastboot mode from the fully booted system by running `adb reboot bootloader`.

## Powering off

If you wish to shut down the system you can issue the command `adb reboot -p`

# Use without a display
Once Android starts and the device is connected via ADB, it will be possible to use [scrcpy](https://github.com/Genymobile/scrcpy) to interact with the system without the need of physically connect any display.

The `scrcpy` command automatically opens a window mirroring the main display of the device and forwarding touch/keyboard events.

## Display configuration
By using the following commands is possible to tweak the display resolution and density:

- `adb shell wm size 1920x720`
- `adb shell wm density 160`

## Adding displays
`scrcpy` allows to simulate the connection of multiple displays to the device.

- `scrcpy --list-displays` lists all the currently connected displays
- `scrcpy --new-display` creates a new display with the same resolution and density of the main one
- `scrcpy --new-display=1920x1080/188` it's also possible to specify different resolution and density for the new display

Once the new display is created it's possible to start an activity to that display with

`adb shell am start-activity -n com.yourapp.package/.ActivityName --display x` 

where x matches the display id returned by `scrcpy --list-displays`.

# Building your own image

We recommend joining the [AOSP Devs](https://aosp-devs.org/) community to be part of a group that support, and enhance, the build process.

We have made all of the source materials available to create your own build which will perform in the same way as the prebuilt images above. You can find instructions on how to obtain all of the needed source code in our [public local manifest repository](https://github.com/snappautomotive/firmware-local_manifest).

The target you should use for the vim3 is `snapp_car_vim3`. Most of the versions we support will accept `snapp_car_vim3-userdebug` as the target, but, with Android 15, Google has made a change to the build system, so you will need to use `snapp_car_vim3-ap3a-userdebug`.
