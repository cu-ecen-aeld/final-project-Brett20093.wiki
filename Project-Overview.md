# Overview
TBD: Add your project overview, including goals and motivation.
Include at least one block diagram showing all hardware components and interactions.
## Door Opening Sensor with Display and Alarm

I have recently been interested in making my own devices for home security. The goal of the project is to create a device that is meant for detecting if a safe, or any other sensitive area, has been opened. This device uses a magnetic reed switch to detect if the door moved, a buzzer that can be optionally set by the user to turn on if the reed switch trips, and an LCD display that displays the date and time of the last time that the door has been opened. The magnetic reed switch, buzzer, and LCD display will be connected to a Raspberry Pi 4B.

The Raspberry Pi communicates with the LCD display through I2C, the magnetic reed switch through GPIO, and the buzzer through GPIO.

![Door Opening Sensor with Display and Alarm Diagram]<img width="2176" height="1991" alt="FinalProjectDiagram" src="https://github.com/user-attachments/assets/bb36645c-5e15-497e-9796-d69537824888" />

# Target Build System

This project uses buildroot.

# Hardware Platform

- Raspberry Pi 4 Model B
- Magnetic reed switch
- 16x2 LCD Display
- Buzzer

# Open Source Projects Used

N/A (TBD)

# Previously Discussed Content

Setting up, building, and running a buildroot project.

# New Content

- Using I2C to control an LCD display
- Using GPIO as an input for the magnetic reed switch
- Using GPIO as an output for the buzzer

# Shared Material

No material will be used from previous courses.

# Source Code Organization

Buildroot Repository will be hosted in [this repository](https://github.com/cu-ecen-aeld/final-project-Brett20093)

Application and Device code will be hosted in [this repository](https://github.com/Brett20093/ECEA-5307-Final-Project-Devices)

# Schedule Page

[Schedule page](https://github.com/users/Brett20093/projects/1/views/1)