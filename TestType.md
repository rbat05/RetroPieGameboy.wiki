# Prototype

This page documents the prototype for the RetroPieGameboy project. The prototype is designed to test the functionality of Gameboy hardware and software.

## Overview

The prototype consists of a Raspberry Pi 3, a 3.5-inch TFT display, and a custom PCB that connects the display to the Raspberry Pi. The prototype showcases the basic functionality of the Gameboy, including the display, buttons. All components are working together to provide a functional Gameboy experience.

The test game is: Sonic the Hedgehog 3, which is a simple game that runs on the Gameboy hardware. The game is used to test the display, buttons, and overall functionality of the prototype.

Issues:
- Screen was upside down, fixed by rotating the display in the code.
- Battery is a 3.7V LiPo battery, which is not ideal for the Raspberry Pi 3, but works for testing purposes. This was upgraded to a 7.4V battery in the final version.

## Prototype Images

**Working Test Type:**  
![Prototype Video](https://github.com/rbat05/rpi3-gameboy/assets/66808770/83355c5b-f5fb-4920-92dd-f46e30624065)

**Test Type Internals:**  
<img src="https://github.com/rbat05/rpi3-gameboy/assets/66808770/52cf1761-f763-4323-8893-655a77a31283" height="400">

<img src="https://github.com/rbat05/rpi3-gameboy/assets/66808770/9e683b5a-e6d0-4789-b8bd-c80be6dadb81" height="400">
