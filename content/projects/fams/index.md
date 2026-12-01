---
title: Soft Finger Pressure Control
date: 2026-11-20
weight: 4
featured: true
short: Closed-loop pressure control for a pneumatic soft robotic finger.
role: I implemented the PID pressure controller on a Teensy and tested it with an air pressure sensor.
summary: Closed-loop pressure control for a pneumatic soft robotic finger.
tags:
  - PID
  - Teensy
  - Soft Robotics
  - Pneumatics
thumb: finger.jpg
thumbAnchor: Center
---

In NYU's FAMS lab, our soft robotic finger bends when air is pumped into it, so its motion depends on holding the right pressure. I implemented closed-loop PID pressure control on a Teensy, reading an air pressure sensor. At first, the pressure kept oscillating, and changing the PID gains did not fix it. I checked the finger itself, found air leaks, and sealed them. After that, the controller held the target pressure. The fix was in the hardware, not the tuning.

![The soft finger on the bench](finger.jpg)
