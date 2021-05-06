# Python Getting Started

This page explains how to install and use the Python wrapper for the BGT60 Radar library with the Raspberry Pi.

## Overview

### Required experience
* Experience level: moderate
* Basic linux user level
* Basic programming skills in Python

### Required Hardware

<table>
    <tr>
        <td><b>Name</b></td>
        <td><b>Picture</b></td>
    </tr>
    <tr>
        <td><a href="https://www.infineon.com/cms/en/product/evaluation-boards/demo-bgt60ltr11aip/">BGT60LTR11AIP</a></td>
        <td><img src=""></td>
    </tr>
    <tr>
        <td><a href="RPI-Library-Installation###Compatibility">Compatible</a> Raspberry Pi</td>
        <td>    </td>
    </tr>
    <tr>
        <td>8GB + microSD card for Raspberry Pi</td>
        <td>    </td>
    </tr>
</table>

### Required Software

* [Raspberry Pi OS](https://www.raspberrypi.org/downloads/raspberry-pi-os/) or similar
* Git
* [bcm2835 library](https://www.airspayce.com/mikem/bcm2835/)
* [pybind11 library](https://pybind11.readthedocs.io/en/stable/basics.html)
* python3 (tested with python3.7)
* pip (for easy installation)
* build-essential
* Infineon 60ghz-radar library (this library)

## Tutorial

### Hardware Setup

The BGT60 needs to be connected with wires to a [compatible]() Raspberry Pi. One wiring example is depicted below. If you want to use different pins, you have have to change the desired pins in the constructor of the library. <!-- TODO: Add missing link -->

<img src="" width=500> <!-- TODO: Add wiring example -->

**Note** :warning:: Make sure to connect the **GND-Pin** and the **VIN-Pin** of the radar shield **to the right pins on the Raspberry Pi**. Otherwise the board can be damaged.

### Raspberry Pi Setup

Set up a Raspberry Pi with Raspberry Pi OS or similar OS. Check [this website](https://www.raspberrypi.org/software/) for instructions.

You can access your Raspberry Pi either using a monitor and a keyboard or using SSH in a headless setup as described [here](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md).

Now insert the microSD card into your Raspberry Pi and turn on the power supply to boot it up. The *BGT60* will be powered by the Raspberry Pi due to the connected pins.

### Library Installation

This library can be installed easily using `pip`. If you do not have `pip`installed, you can install it by typing the following commands into the terminal of your Raspberry Pi:
```
sudo apt-get install python3-pip
```
Afterwards you can install the Infineon *60ghz-radar-library* by typing the following again in the terminal:
```
sudo pip3 install 60ghz-radar
```

### Clone The Repository

Once the library is installed clone the [60ghz-radar repository](). <!-- TODO: Add missing URL, also in the Code below -->
```
git clone <url>
```
Navigate to the example folder
```
cd 60ghz-radar/src/framework/raspberrypi/examples_py
```
and execute the examples from the terminal:
```
sudo python3 detectMotion.py
```




