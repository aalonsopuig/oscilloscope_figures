# Oscilloscope figures

Experimental oscilloscope XY-mode graphics using programmable analog voltages.

![screenshot_placeholder](images/star.jpg)

[Watch the video](images/star.mp4)

---

## Introduction

Many oscilloscopes include an XY display mode in which:

- Channel 1 controls the horizontal axis (X)
- Channel 2 controls the vertical axis (Y)

Instead of displaying voltage versus time, the oscilloscope displays one voltage against another. This effectively turns the oscilloscope into a vector display system.

If two programmable analog voltages are generated simultaneously, they can be interpreted as XY coordinates on screen.

For example:

- X = 0 V, Y = 0 V → bottom-left area of the screen
- X = 3 V, Y = 3 V → top-right area of the screen

By continuously generating coordinate pairs at high speed, it is possible to draw:

- Lines
- Polygons
- Circles
- Stars
- Animated figures
- Rotating objects
- Basic 3D projections
- Mathematical curves

The concept is very similar to classic vector graphics systems and early CRT displays.

---

## How Figures Are Generated

A figure is represented as a sequence of XY points.

For example:

- A line can be represented by two endpoints
- A polygon can be represented by multiple connected vertices
- A circle can be generated using sine and cosine functions
- Rotations can be performed using trigonometric transformations
- Scaling effects can be implemented by multiplying coordinates

Digital oscilloscopes often display isolated points instead of continuous traces. Because of this, interpolation is commonly required between consecutive coordinates.

This repository includes examples that generate intermediate points between vertices to improve visual continuity.

---

## ESP32 as a Rapid XY Graphics Platform

The ESP32 is especially useful for quick proof-of-concept experiments because it includes:

- Two integrated DAC outputs
- Direct analog voltage generation
- Arduino IDE compatibility
- Sufficient processing power for real-time graphics generation

The internal DAC outputs can be connected directly to the oscilloscope inputs because oscilloscope channels typically have very high input impedance.

Typical connection:

| ESP32 Pin | Function | Oscilloscope |
|---|---|---|
| GPIO25 | DAC1 | X axis / CH1 |
| GPIO26 | DAC2 | Y axis / CH2 |
| GND | Ground | Oscilloscope GND |

No additional analog circuitry is required for basic experiments.

---

## Included Example

### oscilloscope_star_esp32.ino

This repository includes an example program for ESP32:

`oscilloscope_star_esp32.ino`

The example:

- Draws a five-point star
- Rotates the star continuously
- Expands and contracts the figure dynamically
- Uses interpolation between vertices
- Generates XY analog voltages using the ESP32 DACs

[Watch the video](images/star.mp4)

The drawing is centered around approximately 1.5 V on both axes and remains inside the 0 V to 3 V drawing area.

The source code includes:

- Detailed header documentation
- Dense inline comments
- Explanation of the geometry generation
- Explanation of interpolation
- Voltage-to-DAC conversion details

---

## Notes About Oscilloscopes

### Analog Oscilloscopes

Analog oscilloscopes naturally display smooth vector traces because the electron beam continuously moves across the phosphor screen.

### Digital Oscilloscopes

Digital oscilloscopes may behave differently depending on:

- Sample rate
- Persistence mode
- Dot mode vs vector mode
- Display interpolation

Some digital oscilloscopes only display isolated points unless enough intermediate coordinates are generated.

---

## Possible Future Experiments

Possible extensions include:

- 3D rotating cubes
- Lissajous figures
- Animated wireframe graphics
- Text rendering
- Bitmap rendering
- Oscilloscope games
- Audio-reactive figures
- Recursive fractals

