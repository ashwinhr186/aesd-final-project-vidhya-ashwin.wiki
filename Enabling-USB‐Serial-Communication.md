# Overview
This page describes the detailed steps to enable USB to Serial communication on a Raspberry Pi running a custom Linux image built using buildroot. It particularly goes through the steps to be followed inside menuconfig of buildroot and linux.

# Introduction
USB to serial communication is often required in embedded systems to connect devices capable of USB to devices which can only support serial communication. This is done possible in two steps: 1) A USB to Serial (TTL) converter/adapter hardware which essentially converts USB to Serial protocol bits and vice versa. 2) Enabling necessary firmware support in linux to make this communication possible.

# Target Build System
These steps are documented for Buildroot Version 2022.02.X as the build tool

# Target Hardware System
Raspberry Pi 3B+ is our target hardware sytem for which these steps have been documented.

# Implementation Steps
These steps allow you to enable USB to Serial Communication between a Raspberry Pi and any serial capable legacy devices.

1. Inside buildroot submodule, enter buildroot menuconfig options.

`cd /buildroot && make menuconfig`