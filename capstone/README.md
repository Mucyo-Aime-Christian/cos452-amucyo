# Interactive 3D Solar System

## Project Proposal

For my capstone project, I proposed developing an interactive 3D representation of the solar system using WebGL2. The scene includes the sun, all eight planets, Earth's moon, and Saturn's rings. My goal was to apply the computer graphics concepts covered throughout the semester, including procedural geometry, transformations, perspective projection, depth testing, lighting, shading, transparency, and animation. All celestial objects and surface patterns are generated programmatically without using external images or 3D models.

## Project Overview

This project provides an interactive visualization of the solar system. Users can explore the scene from different viewing angles, zoom in and out, adjust the simulation speed, pause and resume planetary motion, and display or hide orbital paths.

The planets rotate around their own axes and revolve around the sun at different speeds. The moon revolves around Earth, while Saturn's rings remain attached to Saturn through hierarchical transformations.

## Computer Graphics Techniques

### Procedural Geometry

The sun, planets, and moon are generated using spherical coordinates. Their surfaces consist of triangles constructed from latitude and longitude subdivisions.

Saturn's rings are generated using circular geometry, while orbital paths are rendered using line loops. Background stars are generated procedurally and rendered as WebGL points.

### Transformations and Camera

The project uses model, view, and projection matrices to position and render celestial objects.

Translation, rotation, and scaling matrices control object positions, orientations, and sizes. Hierarchical transformations allow the moon and Saturn's rings to follow their associated planets.

The camera supports rotation, panning, zooming, and resetting.

### Lighting and Shading

The sun acts as a point light source at the center of the solar system.

Ambient, diffuse, and specular lighting are calculated using surface normals and world-space positions. The sun uses emissive shading to appear self-illuminated.

### Procedural Surface Patterns

Planetary surfaces are generated directly in the fragment shader using mathematical functions and procedural noise.

Earth features simulated oceans, continents, clouds, and polar ice. Jupiter and Saturn feature atmospheric bands, while other planets have distinctive rocky or atmospheric surface patterns.

No external planetary images or texture files are required.

### Transparency and Depth Testing

Depth testing ensures that closer objects correctly obscure objects behind them.

Alpha blending is used to render Saturn's transparent rings and the sun's glow. Transparent objects are rendered after opaque geometry, with depth writing temporarily disabled.

### Animation

Delta time is used to provide frame-rate-independent animation.

Each planet has independent orbital and rotational speeds. The simulation also includes controls for pausing, resuming, and adjusting animation speed.

## User Controls

| Control | Action |
|---|---|
| Mouse drag | Rotate the camera |
| Mouse scroll | Zoom in and out |
| Arrow keys | Rotate the camera |
| W, A, S, D | Pan the camera |
| R | Reset the camera |
| Space | Pause or resume the simulation |
| O | Show or hide orbital paths |
| Speed slider | Adjust simulation speed |
| Pause button | Pause or resume |
| Reset Camera button | Restore the original camera position |

## Technologies Used

- HTML
- CSS
- JavaScript
- WebGL2
- GLSL ES 3.00

The project builds upon the starter code provided throughout the course, particularly the lessons covering 3D geometry, model-view-projection matrices, depth testing, lighting, and alpha blending.

## Limitations and Future Improvements

The solar system is designed for interactive visualization rather than scientific accuracy. Planetary sizes, distances, orbital periods, and rotation speeds are simplified for visibility.

The procedural surface patterns approximate planetary appearances but do not represent geographically accurate surfaces.

Future improvements could include:

- More accurate planetary sizes and orbital periods.
- Elliptical orbits and orbital inclinations.
- Additional moons.
- Planet selection and informational panels.
- More realistic atmospheric scattering and solar glow.
- Planetary shadows and eclipses.

## Running the Project

link : mucyo-aime-christian.github.io/cos452-amucyo/capstone/index.html

## Course

COS 452 — Computer Graphics

University of Southern Maine