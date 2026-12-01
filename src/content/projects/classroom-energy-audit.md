---
title: Classroom Energy Audit
tagline: A sensor kit that logs when a classroom's lights are left on with nobody inside, so the school can see how much energy it wastes.
academicYear: "2026-27"
stream: robotics
sprint: 1
date: 2026-11-04
categories: [Sustainability, IoT]
status: complete
featured: false
outcome: A working, tested prototype that flags classrooms where the lights are on but nobody is there. A two-person 9th grade team, first project.
size: wide
team: [Aania, Siddharth]
tech: [ESP32, BH1750 light sensor, HC-SR501 PIR motion sensor]
placeholder: true
---

*Written by Aania.*

## What we built

Our project was to develop a motion-sensor-based classroom monitoring system. It detected whether students were present in a classroom while the lights were switched on. If no movement was detected while the lights remained on, the system would flag the classroom, helping identify unnecessary electricity consumption.

## Where it got to

We finished the prototype of the project. We tested it, and it worked.

## Challenges

Some of the challenges we faced were some of the components not working and assembling the project correctly. We fixed these problems through repeated testing and changing which components we used.

## What it was like

Initially, we were excited because we had the opportunity to apply our knowledge of coding and electronics to solve a real-world problem. There were frustrating moments when the system did not respond as expected, particularly during testing. However, getting the prototype to work successfully was extremely rewarding and satisfying.

## How it works

*From the team's planning notes.*

The kit watches one classroom without touching its wiring. Everything mounts with tape or velcro.

- A **BH1750 light sensor** is aimed at the light fixture (away from the windows) and reads brightness continuously.
- An **HC-SR501 PIR sensor** faces into the room and detects whether anyone is there.
- An **ESP32** reads both sensors every few seconds and logs a timestamp, whether the lights are on, and whether the room is occupied.

Using the light fixture's rated wattage, the log of "lights on, nobody here" time can be turned into wasted kWh, rupees and CO₂.

## Calibration

Daylight changes the light reading, so the team measures the room with the lights off and on at several times of day, then sets the on/off threshold halfway between the two ranges.

## Known limitations

- The light threshold can drift on unusually bright or dark days.
- The PIR sensor has a short reset delay, so a still room can briefly read as empty.
- Energy use is estimated from the fixture's rated wattage, not measured directly.
