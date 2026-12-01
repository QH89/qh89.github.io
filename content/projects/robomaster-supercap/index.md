---
title: Supercap Controller Firmware
date: 2026-10-07
weight: 2
featured: true
short: Firmware and bring-up for a supercapacitor board that gives a competition robot burst power.
role: As embedded subteam lead, I led the firmware and bring-up of the supercapacitor controller board.
summary: Firmware and bring-up for a supercapacitor board that gives a competition robot burst power.
tags:
  - STM32
  - Firmware
  - Power Electronics
  - Debugging
thumb: cover.jpg
loop: loop.mp4
---

On NYU's RoboMaster team, our robot's power is capped by the competition rules. A supercapacitor board stores surplus energy and releases it instantly, so the robot can dodge or strike faster. I led the board's STM32 firmware and bring-up. During testing, the board got stuck discharging. With a multimeter and an oscilloscope, I found a leaking PFET power switch. The team could not afford new boards, so I wrote a firmware workaround that detects the fault and brings the board back to charging, and verified the behavior on the oscilloscope.

{{< video src="loop.mp4" caption="Charge / discharge test on the bench" >}}

![Test bench with the robot chassis](bench.jpg)
