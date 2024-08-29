# Overview
The smartfin hardware is made up of a Particle board, combined with a ICM-20948 (IMU + DMP (Digital Motion Processor)), MAX31725, GPS, and a wet-dry sensor, which allow us to determine acceleration, angle, relative position, water contact, temperature, and general location. These elements are combined in a development board, and in an assembled PCB. The hardware should run embedded C++ code to rotate through its various states, collect accurate data, and send this data back to a database after each surf session. The hardware testing setup also included a Particle Development board and ICM Development Kit.

## PCB
The following briefly overviews the current Smartfin PCB (XA0, AKA Version 3.0).

Below is an image of the PCB V2. **Red** is connected to VBUS, **white** is connected to USB- (D-), **green** is connected to USB+ (D+), and **black** is connected to GND. To upload code to the new PCB, these wires were soldered onto the Smartfin PCB Rev XA0 (version 3). This will allow us to flash and test the new PCB. 

<img width="306" alt="Screenshot 2024-08-29 at 2 00 01 PM" src="https://github.com/user-attachments/assets/6f2cc43a-b253-4f3d-8730-df6750467b9b">

Below is the full development board assembly, with GPS, Particle board, IMU, and temperature sensor. It’s important to keep all pins plugged into the foam when not in use to prevent accidental shorts. The board can be powered both from the computer and from the attached battery. The two switches near where the battery attaches to the board control where the power comes from. The color of the indicator light gives the state of the board according to [THIS](https://docs.particle.io/troubleshooting/led/tracker-som/) documentation.

<img width="274" alt="Screenshot 2024-08-29 at 2 02 10 PM" src="https://github.com/user-attachments/assets/40de55d4-869c-495c-859e-08df7eaa0376">

## Datasheets and Libraries
[IMU Hardware Datasheet](https://invensense.tdk.com/wp-content/uploads/2024/03/DS-000189-ICM-20948-v1.6.pdf)

[IMU Sparkfun Arduino Library](https://github.com/sparkfun/SparkFun_ICM-20948_ArduinoLibrary/tree/main)

[IMU Firmware & Register Datasheet](https://www.cdiweb.com/datasheets/invensense/application_note-programming_sequence_for_dmp_hw_functions_icm_20648.pdf)

[IMU InvenSense DMP Readme (SparkFun)](https://github.com/sparkfun/SparkFun_ICM-20948_ArduinoLibrary/blob/main/DMP.md)

[Temperature Sensor Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/max31725-max31726.pdf)

[GPS Module](https://github.com/particle-iot/gps-ublox/tree/main)

## Software/Firmware

All data collection files are in the SRC file in the repo, broken up by individual sensors into folders. States, tasks, and scheduler are also in the SRC file. All modules are in the lib folder (Ublox GPS, Location Services, Sparkfun ICM, etc). See [HERE](https://docs.google.com/document/d/1sDL2zlfeXy_WDHNrGm2APpgdTx-KTxwDBaZa0Zf5xxk/edit?usp=sharing) for scheduler documentation.

# Uploading & Flashing
* Install VSCode
* If on Ubuntu, install 2020 VSCode version or earlier (new versions have a bug)
* Make a particle account and password
* Install Particle Workbench on VSCode. Create a Particle account and login in terminal
* Clone git repo recursively in order to get all files. If repo is already cloned, use git submodule update -—init -—recursive
* Install ICM_20948.h file
* Install CRC32 if not already installed
* Turn on Switch 6 on the Development Board for USB power 
* For device Asset Tracker Monitor One, deviceOS@5.3.0: Make sure Device ID is selected (e00fce68432f6ede72157b61). Use local compile → flash application (local). If it doesn’t automatically enter DFU mode when flashing (LED will be red), press the RESET and MODE buttons, release RESET, wait for the LED to turn from purple to yellow, then release RESET. The board should now be in DFU mode and ready to flash again.
* For device Tracker SoM, deviceOS@5.3.0: Make sure you have the correct deviceID (e00fce68a74c41df28b61a2b). To test code, local compile → flash application (local). If DFU does not automatically start (yellow flashing light during flash), then use particle usb dfu to force the device into DFU mode.
* Use port /dev/ttyACM0 + #CLI to access picoCOM port

* Use `sudo picocom /dev/ttyACM0 -–imap lfcrlf ` command to access CLI & picocom
* `-–imap lfcrlf` will map lf to crlf so that a newline will be used and the formatting issue with the output will be fixed
* ‘q’ exits the menu


