---
title: ROS 2 Migration at Knightscope
date: 2026-10-08
weight: 1
featured: true
short: Moving a production patrol robot's navigation stack from ROS 1 to ROS 2.
role: I migrated the C++ navigation stack (Nav2) and tested the migrated FastSLAM-based localization on real robots.
summary: Moving a production patrol robot's navigation stack from ROS 1 to ROS 2.
tags:
  - ROS 2
  - Nav2
  - C++
  - LiDAR
thumb: cover.jpg
loop: loop.mp4
---

Knightscope's K5 security robot was moving its software from ROS 1 to ROS 2. I migrated the C++ navigation stack to Nav2, owned the Velodyne 3D LiDAR pipeline, and tested the migrated localization on real robots. After the migration, LiDAR processing had slowed down; I traced the regression stage by stage and brought it from 82 ms to 27 ms with a multithreaded composable container. In testing, the robot zigzagged, and I traced it to an encoder conversion factor lost in the migration. I also noticed a thin line of points that made the robot detour around obstacles that were not there. The 2D LiDAR at the bottom was mounted tilted and partially saw the ground, so I specified a filter for that distance and angle. I also ported IMU and RTK-GNSS drivers and set up CI with unit tests.

{{< video src="loop.mp4" caption="Patrol test in the parking lot" >}}

![The robot](robot.jpg)

![Mapping and LiDAR visualization](mapping.jpg)
