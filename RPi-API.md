# Raspberry Pi API

### Basic API Usage

Full documentation [here]() <!-- TODO: Add the doxygen link here-->

#### Create An Object From The `Bgt60Rpi` Class

To create an object of the radar class you can use the following line of code, which will call the constructor of the class:

```
Bgt60Rpi radar;
```

This is creating an object of the *Bgt60Rpi* class with the name *radar*. This name is just a proposal. The instance of the class can be named how ever you want it.

#### Initialize The Radar

To initialize all the necessary peripherals of the shield, you can call the begin-function of the class as following:

```
radar.begin()
```

Now the hardware is set up and you're able to start sensing.

#### Detecting Motion

There are two ways to check if the radar is sensing motion or not. The first way is by polling actively the pin of the radar shield. This can be done with the following function:

```
radar.getMotion(Motion_t &motion);
```

This function checks the actual state of the target-detect-pin and returns, depending on its state, the status of radar, which means either a motion was detected or not. This function has to be called in the loop at the time the user wants to get the information. In case the pin was not initialized, the function will return `NOT_AVAILABLE`.

The second way to get the status of the target-detect-pin is to check its state with the help of interrupts. In this case the board will, depending on changes on the pin, set internal variables, which can then be checked with the following function:

```
radar.getInterruptStatus(InterruptStatus_t &intStatus);
```

This functions returns three different states. The first one is `MOTION_APPROACHING`, which indicates an approaching motion of an object. The second one is `MOTION_DEPARTING`, which indicates a departing motion of an object. The last one is `NOTHING_OCCURRED`, which indicates that the radar did not detect any motion.

In order to use the interrupt mode the user has to call the constructor of the class with the interrupt mode (`MODE_INTERRUPT`). If that's the case the user also have to call the `getMotion()` function once to initialize the interrupts.

#### Determining The Direction

There are two ways to get the direction of the detected target. The first way is by polling actively the pin of the radar shield. This can be done with the following function:

```
radar.getDirection(Direction_t &direction);
```

This function checks the actual state of the phase-detect-pin and returns, depending on its state, the status of radar, which means either an approaching motion or a departing motion was detected. This function has to be called in the loop at the time the user wants to get the information. In case the pin was not initialized, the function will return `NO_INFORMATION`.

The second way to get the status of the phase-detect-pin is to check its state with the help of interrupts. In this case the board will, depending on changes on the pin, set internal variables, which can then be checked with the following function:

```
radar.getInterruptStatus(InterruptStatus_t &intStatus);
```

This functions returns three different states. The first one is `MOTION_APPROACHING`, which indicates an approaching motion of an object. The second one is `MOTION_DEPARTING`, which indicates a departing motion of an object. The last one is `NOTHING_OCCURRED`, which indicates that the radar did not detect any motion.

In order to use the interrupt mode the user has to call the constructor of the class with the interrupt mode (`MODE_INTERRUPT`). If that's the case the user also have to call the `getDetection()` function once to initialize the interrupts.

**Note** :warning:: The determined direction is only valid if also a motion was detected. Therefore, the function `getInterruptStatus()` will always show `NOTHING_OCCURRED` if either one of the pins is not set into interrupt mode by calling `getMotion()` or `getDirection()`.

