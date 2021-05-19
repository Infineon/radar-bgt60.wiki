# Raspberry Pi Getting Started

## Overview

In this quick tutorial we will go through one of the C++ *BGT60* library examples available for the BGT60LTR11AiP shield and the Raspberry Pi.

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
        <td><a href="">BGT60LTR11AiP</a></td>
        <td><img src=""></td>
    </tr>
    <tr>
        <td><a href="">Compatible</a> Raspberry Pi</td>
        <td>    </td>
    </tr>
    <tr>
        <td>8 GB + microSD card for the Raspberry Pi</td>
        <td>    </td>
    </tr>
</table>
<!-- TODO: Add missing pictures and links -->

## Required Software

* [Raspberry Pi OS](https://www.raspberrypi.org/downloads/raspberry-pi-os/) or similar
* Git
* build-essential
* Infineon 60ghz-radar library (this library)

## Tutorial

### Hardware Setup

The BGT60 needs to be connected with wires to a [compatible](Hardware-Platforms##SupportedMCUPlatforms) Raspberry Pi. One wiring example is depicted below. If you want to use different pins, you have have to change the desired pins in the constructor of the library.

<img src="img/Raspberry_Pi_wiring.png" width=700>

**Note** :warning:: Make sure to connect the **GND-Pin** and the **VIN-Pin** of the radar shield **to the right pins on the Raspberry Pi**. Otherwise the board can be damaged.

### Raspberry Pi Setup

Set up the Raspberry Pi with the Raspberry Pi OS or a similar OS. Check [this page](https://www.raspberrypi.org/downloads/) for instructions.

You can access your Raspberry Pi either using a monitor and a keyboard or using SSH in a headless setup as described [here](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md).

Now insert the microSD card into your Raspberry Pi and turn on the power supply to boot it up.

### Software Installation

Check out [this section](RPi-Library-Installation) for details on the installation of the 60ghz-radar library.

### Ready To Go!

With everything ready and set up, we can now run one the library examples.

#### Change Into The Raspberry Pi Framework Folder

```
cd 60ghz-radar/src/framework/raspberrypi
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