## Interaction
### Touch
**Overview**



Often LCD, AMOLED, or OLED display.

**How It Works**
- Resistive: sensors detect physical presses down into the screen. Only sufficient pressure required. Doesn’t support multitouch. Durable but harder to read (glare) due to several layers. Cheap but sensitive to sharp objects.
- Capacitive: used in commercial electronics. Detects anything that conducts electricity (e.g. skin). 
  - surface capacitance: sensors at the corners + thin evenly distributed film across the surface. Limited resolution, most often in industrial controls and koisks.
  - projected capacitance (PCT [t = touch] / PCAP): a grid of sensor chips.
- Surface acoustic wave (SAW): ultrasonic wave detects finger position
- Optical Imaging: infrared sensors detect changes in light along a retroreflective surface.
  - not often in commercial use (more industrial, for kiosks)
  - glass unnecessary, sensors in frame
  - cf. the [HP-150](https://en.wikipedia.org/wiki/HP-150) from Hewlett Packard (an early touchscreen) and the [Apollo 11](https://en.wikipedia.org/wiki/Lunar_Laser_Ranging_experiment) (retroreflection + triangulation)

For example, smartphones contain a layer of toughened glass over a projected capacitive touchscreen, which is overlaid atop an LCD (liquid crystal display) or OLED (organic light emitting diode) display. (OLED is the standard in most smartphones.)

**Sources** >> [EEVblog 1346](https://youtu.be/qnZ9KfJNjRQ), [Wikipedia](https://en.wikipedia.org/wiki/Touchscreen), [Eizo](https://www.eizo.com/library/basics/basic_understanding_of_touch_panel/), [Branch Edu](https://youtu.be/cFvh7qM6LdA)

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
**Pixel Mapping.** Using software to map and reply media on an array (a grid/raster) of lighting fixtures. The software sends color and intensity info to the array. Pixel mapper needs the following info:

- number of fixtures in array
- shape of surface
- positioning (DMX addresses) of fixtures — order it runs in (e.g. L->R, T->B) 

**Pixel Pitch.** AKA dot pitch, the distance, in mm, between the centers of two adjacent pixels. The lower the pitch, the finer/sharper the image and the higher the resolution. Generally, a smaller pitch correlates to a shorter optimal viewing distance. A smaller pitch is not a universal solution, however; consider how often the activation will be interacted with and viewed from afar v. up close. Also consider distance from grade/ground, ambient conditions, total surface area of the screen, neighboring/competing media, and brand presence. (Should be 1:1, square)

|Consideration|Units of Measurement|Description/Variables|
|--|--|--|
|minimum viewing distance|**ft** (**m**)|the distance at which the content remains clear without visual distortion. `Vars:` pitch, screen size|
|brightness (luminance)|**nits** or **candela per square meter**, cd/m^2|A measure of light emitted; screen visibility in different environments|
|resolution (colloq.)||num pixels in display; clarity of image. full hd|
|refresh rate|hertz (Hz)|number of frames per second. You want smoother images and reduced motion blur; avoid lag.|
|power consumption|watts (W)|consider both average and max power consumptoin to avoid overload `vars` screen size, brightness, config|
|heat (BTU)||BTU rating measures amt heat gen'ed by display. `var` power consump and install location
|electircal requriements||`vars` voltage, amperage, frequency. assure they match the requirements of the power supply. voltage: 220 or 110 (220 needs custom work). |
|ingress protection (IP) ratings||the level of protection system has against dust and water. especially for outdoors displays|
|type of LED wire used||copper wire LED v. gold wire LED. gold is pricier and offers better performance.|

e.g. outside: 5000 NITS. 1000–2000 NITS indoors. (e.g. at home, 100 NITS)
reso: number of pixels in display. 

e.g., if sitting down/stationary, consider presence and immersion (how much of field of vision to occupy?) that the content requires.



Sources: [1](https://www.onstagelighting.co.uk/lighting-equipment/stage-lighting-control/guide-to-pixel-mapping/), [2](https://www.planar.com/blog/2018/2/23/what-is-pixel-pitch-and-why-does-it-matter/), [3](https://youtu.be/Gnhv3WFnmH8), [4!!](https://youtu.be/YXLkV30TZk8)

## Responsiveness / Portability
connecting via remote conference / PC / tablet / phone

## ROUGH STRUC

- types of interaction: touch, gesture (camera) / pose detection, pointer (mouse/remote control), 
  - excludes mouse interactions for now; focusing on more bodily ix
- types of tech/hardware: LCD screens, LED, Projection

for each: how it works (common/industry applications), luminance & color vibrance, brightness, energy consumption, limitations/constraints (e.g. pitch, throw), common inputs/interaction modes)
