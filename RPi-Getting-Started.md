# Raspberry Pi Getting Started

## Overview

In this quick tutorial we will go through one of the C++ *BGT60* library examples available for the BGT60LTR11AIP shield and the Raspberry Pi.

## Required Experience

* Experience level: moderate
* Basic linux user level
* Basic programming skills (C/C++)

## Required Hardware

<table>
    <tr>
        <td><b>Name</b></td>
        <td><b>Picture</b></td>
    </tr>
    <tr>
        <td><a href="https://www.infineon.com/cms/en/product/evaluation-boards/demo-bgt60ltr11aip/">BGT60LTR11AIP</a></td>
        <td><img src="img/bgt60-without-background.png" width="200"></td>
    </tr>
    <tr>
        <td><a href="https://www.raspberrypi.org/products/raspberry-pi-4-model-b/">Compatible</a> Raspberry Pi</td>
        <td><a href="https://www.conrad.com/p/raspberry-pi-4-b-4-gb-4-x-15-ghz-raspberry-pi-2138865">
        <img src="img/raspberry_pi_4_without_background.png" width="200"></a></td>
    </tr>
    <tr>
        <td>8 GB + microSD card for the Raspberry Pi</td>
        <td>    </td>
    </tr>
</table>

## Required Software

* [Raspberry Pi OS](https://www.raspberrypi.org/downloads/raspberry-pi-os/) or similar
* Git
* build-essential
* Infineon's radar-bgt60 library (this library)

## Tutorial

### Hardware Setup

The BGT60 needs to be connected with wires to a [compatible](Hardware-Platforms##SupportedMCUPlatforms) Raspberry Pi. One wiring example is depicted below. If you want to use different pins, you have have to change the desired pins in the constructor of the library.

<a href="https://codetober.com/raspberry-pi-4-with-vnc/">
<img src="img/Raspberry_Pi_wiring.png" width=700>
</a>

**Note** :warning:: Make sure to connect the **GND-Pin** and the **VIN-Pin** of the radar shield **to the right pins on the Raspberry Pi**. Otherwise the board can be damaged.

### Raspberry Pi Setup

Set up the Raspberry Pi with the Raspberry Pi OS or a similar OS. Check [this page](https://www.raspberrypi.org/downloads/) for instructions.

You can access your Raspberry Pi either using a monitor and a keyboard or using SSH in a headless setup as described [here](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md).

Now insert the microSD card into your Raspberry Pi and turn on the power supply to boot it up.

### Software Installation

Check out [this section](RPi-Library-Installation) for details on the installation of the radar-bgt60 library.

### Ready To Go!

With everything ready and set up, we can now run one the library examples.

#### Change Into The Raspberry Pi Framework Folder

```
cd radar-bgt60/src/framework/raspberrypi
```

#### Compile The Example

```
make example/detectMotion
```

#### Run The Example Code

```
../../../build/detectMotion
```

You hardware setup is now able to detect motions in front of the radar board. Check out [this section](RPi-Examples) for more examples.