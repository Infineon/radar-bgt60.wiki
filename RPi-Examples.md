# Raspberry Pi Examples

The following examples are provided for the Raspberry Pi:

:warning: **Important**: Before running these examples make sure that all requirements are installed properly as explained [here](RPi-Library-Installation).

### motionDetection

#### Description

This example shows how to check for motion with the radar sensor. In this example the polling mode of the library is used. That means you actively have to call the function in the loop to check the status constantly.

#### Hardware Setup

In order to setup the hardware correctly check the following [section](RPi-Getting-Started####HardwareSetup). <!-- TODO: Check if the link is working -->

#### Compile

:information_source: Please open the example source file at `src/framework/raspberrypi/examples/motionDetection.cpp` and read the comments first before compiling it. :information_source:

Change to the Raspberry Pi framework folder:
```
cd src/framework/raspberrypi
````

Clean if any other example was compiled before:
```
make clean
```

Compile the example:
```
make examples/motionDetection
```

Run the example:
```
../../../build/motionDetection
```

### motionDetectionInterrupt

#### Description

This example shows how to check for motion with the radar sensor with the help of interrupts. Here you can see how you have to initialize the sensor and how to check later for occurred interrupts.

#### Hardware Setup

In order to setup the hardware correctly check the following [section](RPi-Getting-Started####HardwareSetup). <!-- TODO: Check if the link is working -->

#### Compile

:information_source: Please open the example source file at `src/framework/raspberrypi/examples/motionDetectionInterrupt.cpp` and read the comments first before compiling it. :information_source:

Change to the Raspberry Pi framework folder:
```
cd src/framework/raspberrypi
```

Clean if any other example was compiled before:
```
make clean
```

Compile the example:
```
make examples/motionDetectionInterrupt
```

Run the example:
```
../../../build/motionDetectionInterrupt
```

### directionDetection

#### Description

This example shows how to determine the direction of the detected motion in front of the radar sensor. This example uses again the polling mode to check the state of the corresponding pin.

#### Hardware Setup

#### Hardware Setup

In order to setup the hardware correctly check the following [section](RPi-Getting-Started####HardwareSetup). <!-- TODO: Check if the link is working -->

#### Compile

:information_source: Please open the example source file at `src/framework/raspberrypi/examples/directionDetection.cpp` and read the comments first before compiling it. :information_source:

Change to the Raspberry Pi framework folder:
```
cd src/framework/raspberrypi
```

Clean if any other example was compiled before:
```
make clean
```

Compile the example:
```
make example/directionDetection
```

Run the example:
```
../../../build/directionDetection
```

### directionDetectionInterrupt

This example shows how to determine the direction of the detected motion with the help of interrupts. Here you can see how you have to initialize the sensor and how to check later for occurred interrupts.

### Hardware Setup

In order to setup the hardware correctly check the following [section](RPi-Getting-Started####HardwareSetup). <!-- TODO: Check if the link is working -->

#### Compile

:information_source: Please open the example source file at `src/framework/raspberrypi/examples/directionDetectionInterrupt.cpp` and read the comments first before compiling it. :information_source:

Change to the Raspberry Pi framework folder:
```
cd src/framework/raspberrypi
```

Clean if any other example was compiled before:
```
make clean
```

Compile the example:
```
make examples/directionDetectionInterrupt
```

Run the example:
```
../../../build/directionDetectionInterrupt
```