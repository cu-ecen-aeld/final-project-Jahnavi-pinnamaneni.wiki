# Overview

## Objective
The project aims to control an electrical load that is connected to a relay circuit by making use of a RaspberryPi.

## Block Diagram

![A1](https://user-images.githubusercontent.com/43625884/160263259-b9b4ee5d-4292-4993-90fc-965482341953.png)

## Project Description
On the user end (PC side), a C program is developed with an UI that provides the user with different options such as
1.	Turn On / Off the device for a specific duration.
2.	Toggle the current state of electrical load. 
3.	Turn the device On /Off at a specific time during the day. 
4.	Select the load that needs to be controlled. \
After the control data is received by the program, it is then sent over the local network to the raspberry Pi. 
The RaspberryPi runs on a custom Linux environment developed using buildroot and is connected to the same local network as that of PC. The network socket program running on the RaspberryPi receives the control data and drives the relay connected to it by making use of the developed GPIO kernel driver. 
 

# Target Build System

This project will make use of buildroot. 

# Hardware Platform
This project will make use of Raspberry Pi 3B as the hardware platform. We already the required hardware. 

# Open Source Projects Used
There are no additional open source project dependencies beyond Buildroot. 

# Previously Discussed Content
1. Network Socket Programming Concepts
2. Buildroot 

# New Content
1. GPIO Device Driver

# Shared Material
This project does not leverage any concepts from other courses. 

# Source Code Organization
Buildroot Implementation and socket program for PC will be hosted in this repository https://github.com/cu-ecen-aeld/final-project-DeekshithPatil \
Driver Implementation and socket program for Raspberry Pi will be hosted in this repository https://github.com/cu-ecen-aeld/final-project-Jahnavi-pinnamaneni

# Group Overview
## Team project members:
Jahnavi Pinnamaneni: Embedded Firmware Engineer (japi8358@colorado.edu) \
Deekshith Reddy Patil: Embedded Firmware Engineer (papa3506@colorado.edu)

# Schedule Page
 https://github.com/cu-ecen-aeld/final-project-Jahnavi-pinnamaneni/wiki/Schedule-Page

# Jahnavi Pinnamanneni's Final Project Video
https://github.com/cu-ecen-aeld/final-project-Jahnavi-pinnamaneni/wiki/Jahnavi-Pinnamaneni's-Final-Project-Video

# Jahnavi Pinnamaneni's Extra Credit Work
https://github.com/Jahnavi-pinnamaneni/AESD-Device_Driver