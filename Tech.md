[< back to Agenda](https://github.com/liuleslie/digides/wiki/Agenda)

## Interaction
### Touch
**Overview**

Often LCD, AMOLED, or OLED display.

**How It Works**
- Resistive: sensors detect physical presses down into the screen. Only sufficient pressure required. Doesn’t support multitouch. Durable but harder to read (glare) due to several layers. Cheap but sensitive to sharp objects.
- Capacitive: used in commercial electronics. Detects anything that conducts electricity (e.g. skin). 
  - surface capacitance: sensors at the corners + thin evenly distributed film across the surface. Limited resolution, most often in industrial controls and koisks.
  - projected capacitance (PCT [t = touch] / PCAP): a grid of sensor chips
- Surface acoustic wave (SAW): ultrasonic wave detects finger position
- Optical Imaging: infrared sensors detect changes in light along a retroreflective surface.
  - not often in commercial use (more industrial, for kiosks)
  - glass unnecessary, sensors in frame
  - cf. the [HP-150](https://en.wikipedia.org/wiki/HP-150) from Hewlett Packard (an early touchscreen) and the [Apollo 11](https://en.wikipedia.org/wiki/Lunar_Laser_Ranging_experiment) (retroreflection + triangulation)

**Sources** >> [EEVblog 1346](https://youtu.be/qnZ9KfJNjRQ), [Wikipedia](https://en.wikipedia.org/wiki/Touchscreen), [Eizo](https://www.eizo.com/library/basics/basic_understanding_of_touch_panel/)

## Hardware

| | LCD | LED | Projection |
| -------- | --- | --- | ---------- |
| Common IX | touch (mobile, tablet, kiosk), remote control (TV) | touch (LED wall) | remote control, gesture/pose detection |
| Common Applications | Indoors | Outdoors | Indoors |
| Especial Limitations | Bezel, contrast/brightness | Pixel pitch | Throw, ambient light/enviro, projector resolution, projection surface |


### LCD
Liquid-crystal display.

- watch list / later:
  - https://www.youtube.com/watch?v=cFvh7qM6LdA&ab_channel=BranchEducation
  - https://www.youtube.com/watch?v=00ihcJaAlHI&ab_channel=RoboticsKanti
  - (EEVblog video!)
  

### LED
factors: brightness (nit/lumens units?)



## Responsiveness / Portability
connecting via remote conference / PC / tablet / phone

## ROUGH STRUC

- types of interaction: touch, gesture (camera) / pose detection, pointer (mouse/remote control), 
  - excludes mouse interactions for now; focusing on more bodily ix
- types of tech/hardware: LCD screens, LED, Projection

for each: how it works (common/industry applications), luminance & color vibrance, brightness, energy consumption, limitations/constraints (e.g. pitch, throw), common inputs/interaction modes)
