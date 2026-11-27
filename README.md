# 5lbs Wedge Sumo Bot

![5lbs Sumo Bot](https://media.printables.com/media/prints/1898676/rich_content/74e3989b-6a4d-488f-b5dc-06f7d1c23a19/5lbs_sumo_bot_1.png)

## Overview

This project presents a 5lb 3D-printable wedge sumo robot, designed entirely in Autodesk Fusion 360. The robot features a 30-degree inclined front wedge, engineered to get underneath opponents and push them out of the sumo ring.

The electronics system consists of an Arduino Uno, an L293D motor driver shield, two TT gear motors, and a 2S Li-ion battery pack. This compact pushing robot is designed for sumo competitions.

## Project Motivation

The primary objective was to develop a functional combat robot while advancing mechanical design and CAD proficiency. Rather than following existing tutorials, the goal was to design a complete system from scratch, understand component integration, and learn through iterative building and testing.

Key objectives included:

- Developing advanced Fusion 360 skills
- Designing a functional robot chassis
- Understanding motor placement and mechanical integration
- Experimenting with wedge geometry and pushing mechanisms
- Building a platform capable of competing in sumo competitions

## Design Process

The chassis was designed in Fusion 360, beginning with the bottom platform and mounting positions for motors and electronics. 3D models of the TT motors, wheels, Arduino Uno, and L293D motor driver shield were imported to verify fitment and spatial constraints.

The side structures were created by sketching around the motor area and extruding to form a box-like chassis. After completing one side, the front wedge was designed with a 30-degree inclination and mirrored to create the opposite side.

A final sketch on the top surface defined the top plate, which covers the electronics and completes the chassis assembly.

---

## Assembly Guide

### Step 1: Print the Chassis and Top Plate

![Sumo Bot Chassis](https://media.printables.com/media/prints/1898676/rich_content/1bf973d4-c44e-45f3-b6be-62d8ee396d3a/5lbs_sumo_chassis.png)

![Sumo Bot Top Plate](https://media.printables.com/media/prints/1898676/rich_content/ccac7798-5a7d-4681-859d-ee3d778aeebe/5lbs_sumo_bot_top.png)

- 3D-print both the main chassis and the top plate
- Remove any residual printing material
- Verify that all mounting holes and standoffs are clear
- Confirm motor mounting positions are properly aligned

### Step 2: Install the TT Motors

- Position the two TT gear motors
- Mount one motor on each side of the chassis
- Secure them using screws
- Attach the wheels to both motor shafts
- Verify that both wheels rotate freely

### Step 3: Mount the Arduino Uno

- Position the Arduino Uno onto the chassis standoffs
- Align the USB port with the opening on the side of the chassis
- Secure the board in place

### Step 4: Install the Motor Driver Shield

- Place the L293D motor driver shield on top of the Arduino Uno
- Verify that all pins are correctly aligned
- Press down carefully to establish a proper connection

### Step 5: Connect the Electronics

- Connect both TT motors to the L293D motor driver shield
- Connect the 2S battery pack to the power input
- Connect the main power switch
- Organize the wires inside the chassis
- Verify polarity and all connections before powering on

### Step 6: Upload the Firmware

- Connect the Arduino Uno to a computer using a USB cable
- Upload the Arduino program
- Configure the motor control pins according to the wiring
- Once uploaded, disconnect the USB cable and prepare for testing

### Step 7: Final Assembly and Testing

- Place the top plate onto the chassis
- Secure it using screws
- Verify that all wires are properly organized and do not interfere with the wheels
- Power on the robot and test its movements

Verify the following:

- Forward movement
- Reverse movement
- Left and right turns
- Both motors operating correctly

---

## Build Documentation

The design and development stages were documented through Hack Club Lapse:

1. [Lapse 01 – Chassis Design](https://lapse.hackclub.com/timelapse/vRrmqsZk0L2p)
2. [Lapse 02 – CAD Development](https://lapse.hackclub.com/timelapse/3IX6yTGoMGY-)
3. [Lapse 03 – Design & Improvements](https://lapse.hackclub.com/timelapse/E9zf7bylrgIU)

---

## Future Development

Planned improvements include:

- Refining the front wedge design for enhanced pushing performance
- Reducing unnecessary weight while maintaining chassis structural integrity
- Improving the motor mounting system
- Implementing a more robust battery management and power distribution system
- Experimenting with alternative wheel designs and traction characteristics
- Testing the robot in a competitive sumo arena and iterating based on performance data

The objective is to continue refining the mechanical design until a reliable, competition-ready sumo robot is achieved.

---

## Conclusion

This project provided practical experience in designing a complete robot chassis and integrating real-world electronic components within a mechanical design. The platform serves as a foundation for continued experimentation and iterative improvement.

**Designed in Autodesk Fusion 360. Built for learning, experimentation, and competitive performance.**
