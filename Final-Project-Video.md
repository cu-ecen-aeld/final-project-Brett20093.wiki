# Overview

This page provides an overview of Brett Lange's ECEA 5307 Final Project - Freezer Monitor.

# Video Outline

See https://drive.google.com/file/d/11gUE43zOvOWcZMpYZbc3d4OSC1ur-WhV/view?usp=sharing

The video demonstrates:

* Setup of the Freezer Monitor raspberry pi 4b final project
* Setup of all sensors and outputs connected to a deep freezer
* The 1602 I2C LCD functioning
* The MCP9808 I2C Temperature sensor functioning
* The GPIO audio buzzer functioning
* The GPIO reed switch functioning

# Chanllenges

My most difficult challenges when implementing this project were:

* Reading through datasheets to understand the input/output of I2C devices. It took some digging to understand the byte/bit order.
* Modifying the buildroot image's device tree to include I2C devices. I had to use patch files to accomplish this.
* Getting the real world time on the raspberry pi. I had to switch from BusyBox the systemd in order to properly set the time via an NTP server and get the correct timezone.

# Lessons Learned

* How bytes/nibbles get sent/received for an I2C connection. I had to read up on I2C and datasheets to understand how the bits are setup and the frequency at which to send data.
* How to modify the device tree. I did not have a good understanding of what device trees are and their role in the boot process. Getting the I2C devices running taught me the importance of device trees and their structure.
* How to setup an environment that can be used to quickly test changes on an embedded system.