# Overview

This page provide's an overview of Saloni Shah's contribution to the AESD Final Project [Smart Car Dashboard  System](https://github.com/cu-ecen-aeld/final-project-saloni1307/wiki/Project-Overview)

# Video Outline
See my video demonstration [here](https://drive.google.com/file/d/1VO451lG1xDQjb71gNybTVwPnWwFIXRJ8/view).

The video demonstrates:

* Implementation of Face recognition program on buildroot
* GUI support on buildroot
* Receiving GPS data over socket from NMEA simulator 
* Socket communication between RaspberryPi and BeagleBone Black

## Challenges

My most difficult challenge when implementing this project were:

* Building python libraries on buildroot such as dlib, face-recognition, eye-game, pyqt5 and such
* Modifying python programs to use libraries available in buildroot
* Parsing GPS data received from NMEA simulator to extract useful latitude and longitude data

## Lessons Learned

The most important topics I learned from this project were:

* Setting up buildroot on raspberrypi and Beaglebone black
* Setting up support for opencv, face-recognition and GUI on buildroot
* Working with python in buildroot
* Socket communication using python
* Multithreading programming in Python


