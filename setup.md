# M5Stack Core2 and NRF52840DK Universal Infrared Remote Control

## Introduction
The M5Stack Core2 and NRF52840DK Universal Infrared Remote Control is a versatile remote control system that allows users to control various devices using intuitive gestures and a touch screen interface. This project leverages the capabilities of the M5Stack Core2 and NRF52840DK to provide a seamless and interactive user experience. The M5Stack Core2 is developed using the Zephyr RTOS, ensuring a robust and efficient software foundation.

## Features
- Universal infrared remote control functionality
- Gesture-based control using the MPU6886 IMU sensor
- Touch screen interface for device selection and control
- Real-time display of connected device information
- Smooth device switching using swipe gestures
- Precise orientation tracking through data fusion algorithms
- Wireless communication between M5Stack Core2 and NRF52840DK
- Infrared encoding and transmission by NRF52840DK
- Zephyr RTOS-based development for M5Stack Core2

## System Architecture
The system consists of two main components:
1. M5Stack Core2: Acts as the user interface and control center, running on Zephyr RTOS
2. NRF52840DK: Handles infrared encoding and transmission

The M5Stack Core2 communicates with the NRF52840DK wirelessly, sending commands based on user interactions and gesture recognition. The NRF52840DK receives these commands and transmits the corresponding infrared signals to control the target devices.

## Hardware Setup
### NRF52840DK
- Connect the NRF52840DK to a power source
- Attach an infrared LED or transmitter module to the designated pins
- Configure the Bluetooth communication module

## Software Setup
### M5Stack Core2 Firmware (Zephyr RTOS)
1. Set up the Zephyr RTOS development environment for M5Stack Core2
   - Install the Zephyr SDK following the official Zephyr documentation
   - After successfully installing the Zephyr SDK, visit the Zephyr SDK GitHub repository and download the Espressif HAL toolchain
   - In the Zephyr workbench, run the command `west blobs fetch hal_espressif` to fetch the Espressif HAL
2. Create a new Zephyr project for the M5Stack Core2
3. Configure the necessary drivers and peripherals in the Zephyr project
   - Enable the required drivers for the M5Stack Core2 hardware
   - Configure the MPU6886 IMU sensor driver
   - Set up the touch screen display driver
4. Implement the user interface and display logic using Zephyr's display subsystem
   - Design the user interface layout and components
   - Handle touch screen input events and gestures
   - Update the display based on user interactions and system state
5. Integrate the MPU6886 IMU sensor using Zephyr's sensor API and perform data fusion
   - Initialize and configure the MPU6050 sensor driver, zephyr extended MPU6050 driver to support MPU6886 variant
   - Read accelerometer and gyroscope data from the sensor
   - Implement data fusion algorithms to obtain accurate orientation information
6. Develop gesture recognition algorithms within the Zephyr framework
   - Define specific gestures based on the fused orientation data
   - Map gestures to corresponding control commands
7. Establish Bluetooth communication with the NRF52840DK using Zephyr's networking stack
   - Configure the Bluetooth communication protocol (Ibeacon)
   - Send commands to the NRF52840DK based on user interactions and gestures


### NRF52840DK Firmware
- Install zephyr Rtos for NRF52840DK development
- Set up Bluetooth communication to receive commands from the M5Stack Core2
- Implement infrared encoding and transmission functionality
- Define infrared protocols for various devices
- Transmit infrared signals based on received commands

## User Guide
1. Power on the M5Stack Core2 and NRF52840DK
2. The M5Stack Core2 will display the connected device information on the touch screen
3. Use swipe gestures on the touch screen to switch between devices
4. Perform predefined gestures to control the selected device
   - Tilt the M5Stack Core2 in different directions to send corresponding commands
   - Use the touch screen interface for additional control options
5. The NRF52840DK will receive the commands and transmit the appropriate infrared signals to control the target device

## Customization
- Modify the user interface and display layout on the M5Stack Core2 using Zephyr's display subsystem
- Add support for additional devices and infrared protocols
- Customize gesture recognition algorithms and mappings within the Zephyr framework
- Extend the system with new features and functionalities

## Troubleshooting
- Check the power connections for both M5Stack Core2 and NRF52840DK
- Verify the wireless communication between the devices
- Ensure the infrared LED or transmitter module is properly connected
- Refer to the Zephyr RTOS documentation and error logs for specific issues

## Contributing
Contributions to the project are welcome! If you encounter any bugs, have suggestions for improvements, or want to add new features, please submit an issue or create a pull request on the GitHub repository.

## License
This project is licensed under the GNU General Public License v3.0 (GPL-3.0). You can find the full text of the license in the [LICENSE](LICENSE) file.

The GNU GPL is a copyleft license that requires anyone who distributes your code or a derivative work to make the source available under the same terms. This ensures that the software remains free and open-source.

Under this license, you have the following freedoms:
- The freedom to use the software for any purpose
- The freedom to change the software to suit your needs
- The freedom to share the software with your friends and neighbors
- The freedom to share the changes you make

However, you must also follow these conditions:
- You must include the copyright notice and the GPL license in all copies or substantial portions of the software.
- You must provide the source code of the software, including any modifications, to recipients of the software.
- If you modify the software and distribute it, you must license your modifications under the GPL-3.0 as well.
- You may not impose any additional restrictions on the rights granted by the GPL.

For more information about the GPL-3.0 license, please refer to the [official GNU website](https://www.gnu.org/licenses/gpl-3.0.en.html).

If you have any questions or concerns about the licensing of this project, please contact the project maintainer.

## Acknowledgements
- [M5Stack](https://m5stack.com/) for providing the M5Stack Core2 hardware
- [Nordic Semiconductor](https://www.nordicsemi.com/) for the NRF52840DK
- [Zephyr Project](https://www.zephyrproject.org/) for the Zephyr RTOS
- [Espressif](https://www.espressif.com/) for the ESP32 microcontroller used in the M5Stack Core2
- [Zephyr Community](https://github.com/zephyrproject-rtos/zephyr) for their contributions and support