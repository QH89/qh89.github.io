---
title: MuSHR Fleet Bring-Up
date: 2026-11-15
weight: 3
featured: true
short: Turning four idle robot cars into a working fleet for world-model research.
role: I own the hardware for four 1/10-scale MuSHR cars in a learned world-model project at NYU GRAIL.
summary: Turning four idle robot cars into a working fleet for world-model research.
tags:
  - Jetson Nano
  - ROS
  - Hardware Debugging
  - Power
thumb: robot.jpg
---

The cars had been sitting unused in the lab with no documentation. I identified them as modified MuSHR platforms, flashed JetPack, installed the MuSHR stack, and checked the VESC configuration. I wrote my own controller teleop with a dead-man switch and one-button recording of video, commands, and rosbags, then cloned the setup to four cars. To find hardware faults, I swapped one unknown part at a time onto a known-working car, which isolated a failed servo, a loose VESC connection, and a Nano that would not power on. When the Nano kept shutting down, I logged its INA3221 power monitor alongside VESC battery telemetry and traced it to battery voltage sag under load. I also designed an iPhone mount from the original MuSHR CAD files for data collection.

{{< video src="fpv.mp4" caption="First-person view from the car" >}}

![The car](robot.jpg)
