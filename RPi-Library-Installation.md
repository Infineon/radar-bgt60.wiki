# Raspberry Library Installation

### Compatibility

The *BGT60LTR11AiP* 60 GHz radar in combination with this library is compatible with the following hardware platforms:

<table>
    <tr>
        <th>Platform</th>
        <th>Compatible</th>
    </tr>
    <tr>
        <td>Raspberry Pi 4 Mod. B</td>
        <td style="text-align:center">&#10060</td>
    </tr>
    <tr>
        <td>Raspberry Pi 3 Mod. B+</td>
        <td style="text-align:center">&#10060</td>
    </tr>
    <tr>
        <td>Raspberry Pi 3 Mod. B</td>
        <td style="text-align:center">&#10060</td>
    </tr>
    <tr>
        <td>Raspberry Pi 3 Mod. A+</td>
        <td style="text-align:center">&#10060</td>
    </tr>
    <tr>
        <td>Raspberry Pi Zero</td>
        <td style="text-align:center">&#10060</td>
    </tr>
    <tr>
        <td>Raspberry Pi Zero W(H)</td>
        <td style="text-align:center">&#10060</td>
    </tr>
    <tr>
        <td>Raspberry Pi 2 Mod. B v1.2</td>
        <td style="text-align:center">&#10060</td>
    </tr>
    <tr>
        <td>Raspberry Pi 2 Mod. B</td>
        <td style="text-align:center">&#10060</td>
    </tr>
    <tr>
        <td>Raspberry Pi 1 Mod. B+</td>
        <td style="text-align:center">&#10060</td>
    </tr>
    <tr>
        <td>Raspberry Pi 1 Mod. B</td>
        <td style="text-align:center">&#10060</td>
    </tr>
    <tr>
        <td>Raspberry Pi 1 Mod. A+</td>
        <td style="text-align:center">&#10060</td>
    </tr>
    <tr>
        <td>Raspberry Pi 1 Mod. A</td>
        <td style="text-align:center">&#10060</td>
    </tr>
</table>

### Prerequisites

It is assumed that you have already set up a compatible Raspberry Pi with the Raspberry Pi OS or a similar OS and that the hardware setup is already done. If this is not the case, please refer to the [getting started page](RPi-Getting-Started).

### Required Software

* [Raspberry Pi OS](https://www.raspberrypi.org/downloads/raspberry-pi-os/) or similar OS
* Git
* build-essential
* Infineon's 60ghz-radar library (this library)

### Library Installation

The library itself doest not have to be installed. It is sufficient to clone it from GitHub to compile the example code. However, beforehand the required packets have to be installed:

##### Install Required Packages

```
sudo apt-get install git build-essential
```

##### Clone This Library From GitHhub

```
git clone https://github.com/Infineon/60ghz-radar.git
```



**Now you're ready to go! Continue [here](RPi-Examples) to find out how the example codes can be compiled and tested.**