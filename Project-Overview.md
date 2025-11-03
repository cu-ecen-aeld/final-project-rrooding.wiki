# Overview
I want to create a barebones linux install that contains opensprinkler-pi to control my garden's sprinkler system. I want the linux install to be fully read-only because I had issues with flash corruption earlier. opensprinkler-pi will be configured to read/write its config from a USB drive instead.

![diagram](https://github.com/cu-ecen-aeld/final-project-rrooding/blob/main/Diagram.png?raw=true)

# Student Video Demos
[rrooding](https://github.com/cu-ecen-aeld/final-project-rrooding/wiki/rrooding-Final-Project-Video)

# Target Build System
I'm planning to use buildroot for this project

# Hardware Platform
I want this project to run on Raspberry Pi 4. It also uses a Opensprinkler-pi board that connects to the Raspbery Pi. I am sourcing the hardware myself.

# Open Source Projects Used
This uses the unified firmware of OSPi: https://openthings.freshdesk.com/support/solutions/articles/5000631599-installing-and-updating-the-unified-firmware

# Previously Discussed Content
I will be using my previously learned knowledge of Buildroot to configure this.

# New Content
I may have to make adjustments to the Unified OpenSprinkler Pi firmware to be able to support running from a read-only partition and storing config from a specific USB drive.

# Shared Material
I am not using any shared material.

# Source Code Organization
Buildroot or Yocto Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-rrooding
Project Planning: https://github.com/users/rrooding/projects/1/views/1
OSPi: https://github.com/OpenSprinkler/OpenSprinkler-Firmware

# Team project members:
- rrooding: All planning and implementation is done by myself

# Schedule Page
https://github.com/users/rrooding/projects/1/views/1