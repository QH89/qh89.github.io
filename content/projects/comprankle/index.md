---
title: Comprankle
date: 2024-05-02
weight: 5
featured: true
short: An ankle wrap that applies pressure and cooling to ease swelling.
role: I initiated the project and built the circuit and firmware.
summary: An ankle wrap that applies pressure and cooling to ease swelling.
tags:
  - Arduino
  - Wearable
  - Pneumatics
  - Power
thumb: cover.jpg
loop: loop.mp4
---

Ankle swelling was a pain my teammates and I had all dealt with, so for our first-year design course I started Comprankle, a device that applies pressure and cooling to the ankle. It was an Arduino circuit and an air bag hidden in green velvet. Testing went well. On demo day, it stopped before reaching the target pressure. I restarted it, and it died. Afterward, I traced the failure to the cooling pad sharing the Arduino Nano's 5 V supply. The demo ran far longer than our tests, and only then did the weakness in our power layout show.

{{< video src="working-principle.mp4" caption="Working principle of the inner prototype layer" sound="true" >}}

Video demo:
{{< youtube koPzulNJU70 >}}

Product website: <https://sites.google.com/nyu.edu/save-our-soles?usp=sharing>
