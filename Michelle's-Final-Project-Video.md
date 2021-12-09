# Overview

This page provide's an overview of Michelle's contribution to the AESD Final Project "Smart Car Dashboard"

# Video Outline
See my contribution to the final project here: https://drive.google.com/drive/folders/1wYUycTg_mx11UrtAJt3gYV_aaE38WvQj

The video demonstrates:
* OBD-II data extraction and analysis (On-board data analysis)
- The on-board data analysis module is a USB module that communicates using CAN bus, and based on the commands send to the module it responds with the corresponding data.
- There are a multitude of commands that we can send to the module to extract different kind of data,
More information can be found at: https://en.wikipedia.org/wiki/OBD-II_PIDs

* GSM module interfacing with raspberry pi over buildroot image
- If the face recognition code detects an unknown face then it sends a message to the registered user. To send the message I estabished communication between GSM and Raspberry Pi over serial UART.
To learn more about the AT commands: https://www.elecrow.com/wiki/images/2/20/SIM800_Series_AT_Command_Manual_V1.09.pdf

* GPS module interfacing with raspberry pi over buildroot image
- To enable the gps service, buildroot has a package named GPS which incorporates an init script into the image which starts the gps service. However, it might fail if it is running in the background and we forcefully enable it using gpsd clients. After killing all the processes that are running gpsd, we can re-enable the service and extract the data accordingly

* Building an interactive GUI using pygame
- Our major goal initially, was to build an interactive GUI using TKinter or pyQT5. However, we were not able to successfully implement these libraries over buildroot and hence eventually generated the current output using a set of image and sampled data.

## Challenges
My most difficult challenge when implementing this project were:
* Understanding the buildroot equivalent functionalities with respect to raspbian
- It is uncertain that even if the gpsd service may be running in the background due to initscript but, it may not necessarily extract data from gpsd. Hence, understanding the sequence and its functioning in raspbian and finding the buildroot equivalent for it was challenging.

* Understanding the UART terminal operations
- Raspberry Pi has two UART interfaces. The PL011 UART is the main UART for models without Bluetooth feature and is tied directly to the Linux console output. Without knowing where in the system UART is being accessed, it was difficult to debug the malfunctioning of GSM module.

## Lessons Learned
The most important topics I learned from this project were:
* Working with pygame to create an interactive GUI
* Setting up support and establishing communication with GPS services
* Understanding the boot and the rootfs overlay partitions in the system and how each of them interacts over UART(for console and for serial GPIO).
* OBD data extraction, CAN bus interface and analysis of the car data
* Setting up wifi for buildroot



