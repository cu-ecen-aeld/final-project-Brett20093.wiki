# Overview

## Door Opening Sensor with Display and Alarm

I had a deep freezer that recently broke down. I discovered that it stopped working once I opened the freezer door and found $300+ worth of meat had been spoiled. The goal of this project is to create a device that monitors the state of a deep freezer. It will sound an alarm when the temperature drops below a certain threshold. The device will also sound the alarm if the door has been opened for an extended period of time. This device uses a magnetic reed switch to detect if the door opened, a temperature sensor to monitor the freezer's internal temperature, an LCD display that displays the date and time of the last time that the door has been opened and the current temperature of the freezer. The magnetic reed switch, temperature sensor, buzzer, and LCD display will be connected to a Raspberry Pi 4B.

The Raspberry Pi communicates with the LCD display through I2C, the temperature sensor through I2C, the magnetic reed switch through GPIO, and the buzzer through GPIO.

<p align="center">
<img width="650" height="610" alt="FinalProjectDiagram" src="https://github.com/user-attachments/assets/a45561b1-9a96-4379-85cc-ef656e5d1339" />
</p>

# Target Build System

This project uses buildroot.

# Hardware Platform

- Raspberry Pi 4 Model B
- Magnetic reed switch
- MCP9808 Temperature Sensor
- 16x2 LCD Display
- Buzzer

# Open Source Projects Used

N/A (TBD)

# Previously Discussed Content

Setting up, building, and running a buildroot project.

# New Content

- Using I2C to control an LCD display
- Using I2C to read the temperature from a temperature sensor
- Using GPIO as an input for the magnetic reed switch
- Using GPIO as an output for the buzzer

# Shared Material

No material will be used from previous courses.

# Source Code Organization

Buildroot Repository will be hosted in [this repository](https://github.com/cu-ecen-aeld/final-project-Brett20093)

Application and Device code will be hosted in [this repository](https://github.com/Brett20093/ECEA-5307-Final-Project-Devices)

# Schedule Page

[Schedule page](https://github.com/users/Brett20093/projects/1/views/1)

# Student Video Demo

[Freezer Monitor Final Project Video](https://github.com/cu-ecen-aeld/final-project-Brett20093/wiki/Final-Project-Video)