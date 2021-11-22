

# Overview
In the Advanced Embedded Software Development course at CU Boulder, we learnt a lot of concepts like socket communication, linux device drivers, linux build tools - buildroot and yocto, and multi-threading. In order to practically implement these learnings, we aim to design a Smart Car Dashboard Project with real-life applications.

For this project, we are going to design a car dashboard module which can also enhance car security system. In our project, we are going to implement a face-detection feature using RaspberryPi 3B+ and camera module which will recognize the driver's face and determine whether the person is authorized to drive the car. This feature is also enabled to detect drowsiness of the driver. In case of unauthorized access to the vehicle, an alert message and location of the car will be sent to the owner using a GSM and GPS module installed with RasPi. Furthermore, we will also be interfacing the OBD (On-board diagnostics) port from the car to the board. The data transferred by OBD will then be processed and displayed on a touch-screen display with a GUI (Graphical User Interface). 

Our stretch goals for this project are to transfer the OBD and image data from RaspberryPi to BeagleBone Black using socket communication. The BeagleBone Black can then upload this data on a web server over internet which can be accessed from anywhere. 

Motivation: We got the motivation for this project from currently available fully autonomous high-end cars which have a single console to control all features available in the vehicle. Since not all of us can afford to install this device, we are trying to design our own smart car dashboard with fewer features but economical. With this project, we are aiming to understand and implement some of the most basic features in any smart car like bluetooth, wifi, graphical user interface. Below is a block-diagram of our project module.

# Target goals:
1. Implement face recognition 
2. Implement obd and data analysis, Interface GPS module to locate the coordinates
3. Build a GUI that shows the combined output of Face detection and OBD+GPS analysis

# Stretched goals
1. Implement drowsiness detection
2. Interface GSM module (along with antenna) for remote internet access and sending data using SMS
3. Send data to beaglebone and then over web server

![image(4)](https://user-images.githubusercontent.com/77704335/139620525-83eaf26b-562d-4522-8f38-4995d655f3f4.png)


# Target Build System
We will use buildroot build tool for both Raspberry Pi and BeagleBone Black.

# Hardware Platform
We are planning to use one Raspberry Pi 3B+ and one BeagleBone Black for this project. Both the boards can be used with Buildroot. 
Additional details on board bringup and setup can found here: [Supported Hardware](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Supported-Hardware).

# Open Source Projects Used
###### Linux Device Drivers
We will be referencing [ldd3](https://github.com/cu-ecen-aeld/ldd3) for implementing device drivers

###### OpenCV for Python
We will be referencing [OpenCV](https://pypi.org/project/opencv-python/) library for image processing

###### OBD Library for Python
We will be referencing [OBD](https://pypi.org/project/obd/) library to process data received from OBD port

###### GSM library for Python
We will be referencing [GSM](https://pypi.org/project/python-gsmmodem-new/) library for GSM support in our project

###### GPS library for Python
We will be referencing [GPS](https://pypi.org/project/gpxpy/#:~:text=gpxpy%20--%20GPX%20file%20parser%20This%20is%20a,on%20my%20online%20GPS%20track%20editor%20and%20organizer.) library for GPS support.

###### Touch Screen Display for RaspberryPi
We will be updating this section after selecting an appropriate display for our application.

# Previously Discussed Content
We will be using the following contents previously discussed in this course:
1. buildroot from assignment-4
2. aesdsocket from assignment-5

# New Content
Our project will contain the following new elements not taught in the coursework:

- Interfacing camera module using USB protocol.

- Interfacing OBD port using ELM327 Bluetooth protocol.

- Interfacing touch-screen display module using SPI protocol.

- Interfacing GPS and GSM module using UART protocol.

- A Graphical User Interface on a touch-screen display RaspberryPi.

- Setting up a web server on BeagleBone Black.

# Shared Material
N/A

# Source Code Organization

Buildroot Repository will be hosted at [Saloni's Repository](https://github.com/cu-ecen-aeld/final-project-saloni1307)

Application code will be hosted in a repository at [Michelle's Repository](https://github.com/cu-ecen-aeld/final-project-Mich2899)

Also refer to the [Shared Repo](https://github.com/cu-ecen-aeld/project-mich-saloni-shared) for additional details.

# Group Overview

## Team project members:
   Saloni Shah - Buildroot bringup, Face-detection, Graphical User Interface, Socket communication

   Michelle Christian- OBD data processing, GSM and GPS interfacing, web server on BeagleBone Black

# Schedule Page
Please find the final project schedule [here](https://github.com/cu-ecen-aeld/final-project-saloni1307/wiki/Schedule)

# Future Scope
For future developments in this project, we can use the existing GPS module on the board to design a complete working navigation system for the car. 