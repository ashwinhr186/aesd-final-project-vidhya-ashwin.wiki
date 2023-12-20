# Overview
This page describes the detailed steps to enable USB to Serial communication on a Raspberry Pi running a custom Linux image built using buildroot. It particularly goes through the steps to be followed inside menuconfig of buildroot and linux.

# Introduction
USB to serial communication is often required in embedded systems to connect devices capable of USB to devices which can only support serial communication. This is done possible in two steps: 1) A USB to Serial (TTL) converter/adapter hardware which essentially converts USB to Serial protocol bits and vice versa. 2) Enabling necessary firmware support in linux to make this communication possible.

A sparkfun CP2102 usb-ttl convertor was used
- [datasheet](https://www.sparkfun.com/datasheets/IC/cp2102.pdf)
- [link to product](https://electropeak.com/cp2102-ld-led-usb-ttl-serial)

# Target Build System
These steps are documented for Buildroot Version 2022.02.X as the build tool

# Target Hardware System
Raspberry Pi 3B+ is our target hardware sytem for which these steps have been documented.

# Implementation Steps
These steps allow you to enable USB to Serial Communication between a Raspberry Pi and any serial capable legacy devices.

1. Inside buildroot submodule, enter buildroot menuconfig options.

`cd /buildroot && make menuconfig`

2. Navigate to Target Packages > Hardware Handling > Firmware > USB to Serial Firmware > Enable USB TI 3410/5052 Serial Firmware

**Target Packages**

![Target Packages](https://github.com/ashwinhr186/aesd-final-project-vidhya-ashwin/assets/123559646/4d22c9f0-dc68-4abf-a195-97cfc518ed39)

**Hardware Handling**

![Hardware Handling](https://github.com/ashwinhr186/aesd-final-project-vidhya-ashwin/assets/123559646/44df5fd5-c528-451d-942a-850ca24b7b8e)

**Firmware**

![Firmware](https://github.com/ashwinhr186/aesd-final-project-vidhya-ashwin/assets/123559646/9042ee3b-0072-4f5c-9571-b086fb2f401f)


**USB to Serial Firmware**

![USB to Serial Firmware](https://github.com/ashwinhr186/aesd-final-project-vidhya-ashwin/assets/123559646/c1e69927-de61-46dc-9a98-9497ad8e95d9)


**Enable TI 3140/5042 Serial Firmware**

![USB TI 3410 Serial Firmware](https://github.com/ashwinhr186/aesd-final-project-vidhya-ashwin/assets/123559646/c67ceda6-a97f-4486-ab8c-98cf3cb3fa16)


3. Now exit buildroot menuconfig and enter linux menuconfig

`make linux-menuconfig`

4. Navigate to Linux Device Drivers > Linux USB Support > Linux USB Serial Converter Support

**Linux Device Drivers**

![Linux Device Drivers](https://github.com/ashwinhr186/aesd-final-project-vidhya-ashwin/assets/123559646/dd3274fd-c475-40be-baee-a8d0b2dd0b38)

**Linux USB Support**

![Linux USB Support](https://github.com/ashwinhr186/aesd-final-project-vidhya-ashwin/assets/123559646/9e312f16-ba7e-4f81-8166-9c86ab9eb82a)


**Linux USB Serial Converter Support**

![Linux USB Serial Converter Support](https://github.com/ashwinhr186/aesd-final-project-vidhya-ashwin/assets/123559646/f7a6679a-6040-4695-ae23-ae72ed04ed92)

5. Ensure the below package is enabled in the defconfig before building the image

`BR2_PACKAGE_LINUX_FIRMWARE_USB_SERIAL_TI=y`