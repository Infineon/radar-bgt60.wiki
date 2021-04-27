## Hardware Platforms
This library is designed for multiple platforms with Arduino/Genuino compatible headers and different SDKs. The following hardware platforms are compatible and tested:

<table>
    <tr>
        <td>Hardware Platform</td>
        <td>Type</td>
        <td>SDK</td>
        <td>File Marker</td>
        <td>Checked</td>
    </tr>
    <tr>
        <td>Arduino</td>
        <td>Uno</td>
        <td>Arduino IDE or PlatformIO</td>
        <td>-ino</td>
        <td>yes</td>
    </tr>
    <tr>
        <td>    </td>
        <td>MKR1000</td>
        <td>Arduino IDE or PlatformIO</td>
        <td>-ino</td>
        <td>yes</td>
    </tr>
    <tr>
        <td>Infineon XMC</td>
        <td>XMC1100 Boot Kit</td>
        <td>Arduino IDE or PlatformIO</td>
        <td>-ino</td>
        <td>yes</td>
    </tr>
    <tr>
        <td>    </td>
        <td>XMC4700 Relax Kit</td>
        <td>Arduino IDE or PlatformIO</td>
        <td>-ino</td>
        <td>yes</td>
    </tr>
</table>

Any MCU platform which has an Arduino port like the [XMC-for-Arduino](https://github.com/Infineon/XMC-for-Arduino) should work (this is not tested) with this shield by using the default Arduino platform.

### Radar BGT60 Pinout

<img src="img/pinout.png" width=100%>

### Other Infineon maker hardware

See [here](https://www.infineon.com/cms/en/tools/landing/infineon-for-makers/?redirId=57262#overview) to see what else Infineon has to offer for Makers.

### Supported MCU Platforms

#### Verified MCU Platforms

The library examples have been built and successfully executed on the following platforms:

<table>
    <tr>
        <td><b>MCU Platforms</b></td>
    </tr>
    <tr>
        <td><a href="https://www.infineon.com/cms/en/product/evaluation-boards/kit_xmc11_boot_001/#ispnTab1">XMC1100 Boot Kit</td>
    </tr>
    <tr>
        <td><a href="https://www.infineon.com/cms/en/product/evaluation-boards/kit_xmc47_relax_5v_ad_v1/">XMC4700 Relax Kit</td>
    </tr>
    <tr>
        <td><a href="https://store.arduino.cc/arduino-uno-rev3">Arduino Uno Rev3</td>
    </tr>
    <tr>
        <td><a href="https://store.arduino.cc/arduino-mkr1000-wifi-with-headers-mounted">Arduino MKR1000</td>
    </tr>
</table>

#### Other MCU platforms

The library is developed for easy portability to any general purpose microcontroller platform. If your desired platform is not supported yet you are able to port it yourself. For this please check the [porting guide](Porting-Guide). Here you will find help in "How to port the library to a custom platform".