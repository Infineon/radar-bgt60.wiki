# Examples

## List of examples

To run this examples use either the Arduino IDE or something similar like the [PlatformIO](https://platformio.org/platformio-ide?utm_source=github&utm_medium=xmc-for-arduino) extension for [VS Code](https://code.visualstudio.com/) or [Atom](https://atom.io/).
* examples/directionDetection - Determining the direction of the detected target in polling mode.
* examples/directionDetectionInt - Determining the direction of the detected target with the help of interrupts.
* examples/motionDetection - Checking for a motion in the detection range of the radar sensor in polling mode.
* examples/motionDetectionInt - Checking for a motion in the detection range of the radar sensor in interrupt mode.

All Arduino sketches are also available for the other included platforms. See below src/framework/PLATFORM directory.

## Examples

### directionDetection

This example shows how you can use the *BGT60* radar shield to determine the direction of the detected movement. In this example the board is using the polling mode. That means the user actively has to check the state of the direction pin to know in which direction the object is moving. Following you can see the different steps of the example:

* First we create an object of the *BGT60* class
* Afterwards we call the initialization function of the class (`init()`)
* Then we create a variable of the internal direction type (`Direction_t`) where we can store the value of the direction
* Now we call the function to readout the direction pin (`getDirection()`)
* Depending on the status of the `Direction_t` variable we print a corresponding message in the serial monitor
* The three previous steps are continuously repeated in the loop

### directionDetectionInt

This example shows how to use the *BGT60* radar shield in interrupt mode to determine the direction of the detected motion. In interrupt mode the microcontroller is constantly changing internal variables depending on the state of the pins of the radar. Following you can see the different steps of the example:

* First we create an object of the *BGT60* class
* Afterwards we call the initialization function of the class (`init()`)
* Then in the loop we check the internal variables for changes (`getInterruptStatus()`) and depending on these changes we print a corresponding message into the serial monitor
* The previous step is continuously repeated in the loop

### motionDetection

This example shows how you can use the *BGT60* radar shield to check if motion is present in front of the sensor. In this example the board is using the polling mode. That means the user actively has to check the state of the target pin to know if a motion is detected or not. Following you can see the different steps of the example:

* First we create an object of the *BGT60* class
* Afterwards we call the initialization function of the class (`init()`)
* Then we create a variable of the internal motion type (`Motion_t`) where we can store the value of the motion
* Now we call the function to readout the target pin (`getMotion()`)
* Depending on the status of the `Motion_t` variable we print a corresponding message in the serial monitor
* The three previous steps are continuously repeated in the loop

### motionDetectionInt

This example shows how to use the *BGT60* radar shield in interrupt mode to determine if the board is detecting motion or not. In interrupt mode the microcontroller is constantly changing internal variables depending on the state of the pins of the radar. Following you can see the different steps of the example:

* First we create an object of the *BGT60* class
* Afterwards we call the initialization function of the class (`init()`)
* Then in the loop we check the internal variables for changes (`getInterruptStatus()`) and depending on these changes we print a corresponding message into the serial monitor
* The previous step is continuously repeated in the loop

<!-- TODO: The example may have to be changed depending on the changes of the library -->