## Overview
In recent years, the need for enhanced home security systems has become paramount. This project aims to develop a comprehensive Home Security System using Raspberry Pi, integrating fingerprint authentication, keypad access, and real-time communication capabilities via LCD. The system will provide a robust and user-friendly solution for controlling access to a residence.The Home Security System project aims to provide an efficient and reliable solution for securing residential spaces. By combining biometric and keypad access methods with real-time communication, the system will offer a comprehensive security framework. 

The primary objective of this Home Security System project is to design and implement a robust access control system using Raspberry Pi, integrating fingerprint authentication, numeric keypad access, and real-time communication capabilities. The system aims to provide a secure and user-friendly solution for controlling access to a residence. By incorporating both biometric and passcode-based authentication methods, users will have multiple secure options for entry. The integration of an LCD display will enhance user interaction and provide real-time feedback on system status. Furthermore, the implementation of socket communication will enable the system to notify the host system in real-time when authorized or unauthorized access events occur. Overall, the objective is to create a comprehensive, reliable, and cost-effective home security solution that prioritizes user convenience and safety.

## Project Motivation
* To build a custom linux image using buildroot.
* Through the construction of a system utilizing numerous sensors and communication protocols(UART, I2C, TCP) our goal is to acquire expertise in the creation and amalgamation of intricate systems.
* Gain experience in implementing socket communication protocols for real-time event notification. Understand how to establish reliable communication channels between devices in a networked environment.

## Goals
* Implement a fingerprint sensor for biometric authentication.
* Incorporate a numeric keypad for alternative access using passcodes.
* Integrate an LCD display for user interaction and system status feedback.
* Establish socket communication to notify the host system of entry events.
* Design a user-friendly interface for managing authorized users.

### Block Diagram
![image](https://github.com/ashwinhr186/aesd-final-project-vidhya-ashwin/assets/123559646/3bbe7181-98ec-4fa5-9031-a7eb0c9f3a8c)

## Target build System
We are using Buildroot as the build system in our project.

## Hardware Platform
We are using Raspberry Pi 3 (Model B+) for our project

## Open-Source Projects Used
[Buildroot](https://buildroot.org/)

[Keypad Integration](https://maker.pro/raspberry-pi/tutorial/how-to-use-a-keypad-with-a-raspberry-pi-4)

[LCD Integration](https://www.circuitbasics.com/raspberry-pi-lcd-set-up-and-programming-in-python/)

[Fingerprint Sensor Integration](https://tutorials-raspberrypi.com/how-to-use-raspberry-pi-fingerprint-sensor-authentication/)

## Previously Discussed Content
* Device Driver concepts
* Socket Application
* Custom linux image using Buildroot

## New Content
* Hardware-level configuration of UART driver
* Hardware-level configuration of I2C driver
* GPIO driver interfacing with Rpi
* Customization of Buildroot image for Raspberry Pi

## Shared Materials
N/A

## Source Code Organization
Buildroot Repository will be hosted at [here](https://github.com/cu-ecen-aeld/final-project-ashwinhr186)

Source code related to fingerprint scanning, passcode detection and LCD display will be hosted [here](https://github.com/cu-ecen-aeld/final-project-vidhyapalaniappan)

## Group Overview
[Ashwin Ravindra](mailto:asra7156@colorado.edu)(Email : [asra7156@colorado.edu](mailto:asra7156@colorado.edu)) - Embedded Firmware Engineer
* Socket Application
* Fingerprint sensor interface

[Vidhya Palaniappan](mailto:vipa4058@colorado.edu)(Email : [vipa4058@colorado.edu](mailto:vipa4058@colorado.edu)) - Embedded Firmware Engineer
* LCD Interface
* Keypad Interface

## Project Schedule

Schedule can be viewed [here](https://github.com/users/ashwinhr186/projects/8/views/1)










