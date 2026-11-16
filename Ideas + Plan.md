# Modular Car For Multiple Platforms

> **What I want** -> A method to develop RC Cars which is reusable modular and is a **Platform** to Build. Something that will let me focus on logic and precision rather than rebuilidng the same thing multiple times. Same internals like the controller, motor board etc can be used anywhere and everywhere.

> **NEED** -> I think not only me but everyone faces this problem in the community that its amazing to get started and work on a new idea but remaking the basics such as wiring connections, writing redundant code and re-iterating boring things is something no one likes. Its always fun to build something new but you dont want to be restricted by problems that happen everytime. 
For eg- In the 3d printing community in the ender 3 era it was always a hassle to go and callibrate the printer, and this hassle would have definitely stopped a lot of builds from being completed or even started, thus by reducing the effort it takes to get to prototyping I help to make a system that everyone can use right now aimed at cars (am I being too ambitious??)

## Needs or deliverables from the project:
-  A set of custom made pre soldered pcb Modules like a microcontroller module, motor driver etc which is very, very plug and play, I simply connect the cables from motor driver to MCU Board, MCU to sensor board and baam! done all cabelling
- PCBs will be made which will internally route everything and will account for changes and upgrades. Like my MCU board will not just be MCU but extra headers, power-safety, extra i2c, spi connectors so that it isnt limited to what I have rn.
- Everything mounted on a chassis designed by code. IE *parametric modelling*, will create a simple script which will have my inbuilt dimensions of motors pcbs, sensors etc which will input a few variables like position and orientation and will create a full 3d model which can be used anywhere
- A **Custom C++ Library** which will have predefined snippets I just initialize the board I have along with create objects carrying the features and can simply call commonly used code snippets. Like instead of writing repetitive code you simply call a function to get sensor reading at library level.
- As many modules as I can make ⭐
- Aim to completely make a new rebuild in less than an hour
- The modules for eg: I use a esp32 in my mcu board wont be soldered into the pcb cause if I damage it that means a completely new pcb instead simply use a replacable plug in board using headers.

### A list of things which I desire (probably never gonna happen but 🤞)
- Web telemetry like an esp32 module which can upload running data to a webserver like sensor readings etc. For eg- I use this platform to build a micromouse car (Maze solving on its own!) I would like to see live where the car thinks it is, live TOF sensor data, decision tree etc 
- OTA updates - like I said probably never going to happen cause it isnt too hard to upload code via usb but a nice addition
- BIST - Boot time self test -> rather than me pulling my hair to find out which module is faulty it has inbuilt tests which report back to me if any module is not responding etc.