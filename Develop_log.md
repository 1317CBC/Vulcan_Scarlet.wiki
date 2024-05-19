# Development Timeline

## May 2, 2024
- Attempted to run Zephyr RTOS on the M5Core2.

## May 3, 2024
- Attempted to compile Zephyr RTOS code.

## May 4, 2024
- Tried reading data from the MPU6882 six-axis accelerometer using Zephyr.
- Successfully read data using the MPU6050 API.

## May 5, 2024
- Attempted to display data on the M5Core2's screen using LVGL.
- Successfully displayed accelerometer and gyroscope data on the M5Core2's screen.

## May 7, 2024
- Successfully displayed the M5Core2's orientation information, including movement direction, rotation, and tilt.
- Integrated gyroscope data for more accurate orientation detection.
- Started developing iBeacon broadcasting using Zephyr on the M5Core2.

## May 10, 2024
- Encountered stack overflow issues due to the random number function when enabling Bluetooth on Zephyr RTOS.
- Decided to use Arduino IDE for M5Core2 development.
- Began porting gyroscope and UI display code to Arduino IDE for compilation.

## May 11, 2024
- Completed code porting.
- Implemented iBeacon broadcasting code.
- Successfully tested iBeacon broadcasting using the nRF Connect mobile app to receive the iBeacon's UUID.

## May 13, 2024
- Completed the device selection UI on the M5Core2.
- Implemented IR transmission using Arduino Nano, successfully sending specified NEC protocol IR commands.

## May 14, 2024
- Started porting IR transmission code to the NRF52840 DK using Zephyr RTOS.

## May 17, 2024
- Implemented IR transmission commands on the NRF52840 DK using Zephyr RTOS.

## May 18, 2024
- Completed Bluetooth development on the NRF52840 DK.
- Enabled receiving M5Core2's orientation information via iBeacon and sending corresponding IR commands.

## May 19, 2024
- Finished device debugging.
- Found that while IR transmission worked as expected for controlling the fan, controlling the IR speaker was problematic due to its IR receiver being behind a metal grille, causing incomplete or incorrect command reception.