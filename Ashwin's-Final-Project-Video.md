# Overview

This page provides an overview of Ashwin Ravindra's Contribution to the AESD Final Project

# Video Outline
[Link](https://drive.google.com/file/d/1zcxLCM5rfwB9GuFbnTWp0SibTgsdNkJo/view?usp=sharing) to the video

This video demonstrates:
* Bringing up the Raspberry Pi using the image built from buildroot
* Go through all the hardware connections from sensors to Raspberry Pi
* Run auth_system.py application code using python3 from /usr/bin to show,
    * working of keypad and its response to correct vs incorrect code entered
    * Display appropriate message to user on LCD screen
    * Send appropriate messages to server through socket communication

# Challenges
* Enabling python3 on buildroot
* Figuring out how to add python packages in buildroot
* Calling a C based program from a python script
* Configuring static ip address on eth0 on RPi permanently

# Lessons Learned
* How to add python packages in buildroot
* Enabling GPIO on RPi using buildroot
* Writing a server client socket communication in python
* Learnt a way to call C program from python sript
* Understand the overall build process in buildroot  
