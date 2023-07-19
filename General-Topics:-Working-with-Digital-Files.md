
## Units

### Analog <> Digital

points, ems, ppi (dpi)

### Device-independent pixels (dp v. pt v. sp)

## Resolution 

(screen res v. screen dimensions) and compression (lossy, lossless)

### Sampling

### Raster v. vector graphics

### Device-independent pixels, pixel densities, and pixel perfect graphics

Because the physical size of an on-screen pixel differs depending on the display tech used, consider a "pixel" as referred to in digital design/Figma a virtual, proportional unit. This is similar to a device-independent pixel (aka density-independent pixel, dip, or dp), wherein we can define the dp-to-inch ratio. For example, Apple refers to their virtual unit as *point* and [Android's approach](https://stackoverflow.com/questions/2025282/what-is-the-difference-between-px-dip-dp-and-sp).

Ideally to design at pixel-perfect scales, use the native (physical) pixel count of the hardware.

Sources: [1](https://en.wikipedia.org/wiki/Device-independent_pixel)
Also see: [1](https://www.gregoryschmidt.ca/writing/when-is-a-pixel-not-a-pixel-pixels-points-dps), [2](https://sebastien-gabriel.com/designers-guide-to-dpi/)

Resolution = number of pixels on physical screen (aka pixel screen size, pixel count, or standard screen resolution pixel; the wording is vague) / physical screen size