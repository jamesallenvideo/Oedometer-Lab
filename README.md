# Oedometer Lab

An interactive, browser-based 3D model of a soils-lab bench with three VJTOED-04 lever-arm oedometer
(1D consolidation) stations, a dismantled consolidation cell, slotted weights, a safety poster and a
whiteboard of consolidation working. It was built in Cinema 4D (Redshift), exported to glTF, and is
displayed with Google's open-source [`<model-viewer>`](https://modelviewer.dev).

**Live site:** <https://jamesallenvideo.github.io/Oedometer-Lab/>

**Controls:**
- Drag to look around.
- Scroll or pinch to zoom.
- Right-drag or two-finger drag to pan.
- The buttons jump to the five project camera views: **Primary Row**, **Front Left**, **Cell Top Down**,
  **Front Elevation** and **Side Profile**.

The camera always stays inside the lab.

## The model

`models/oedometer_lab.gltf` is the full-quality model. Every object is baked with Redshift: colour, wear,
lighting, bounce light and soft shadows, through the scene's ACES 2.0 colour pipeline. It is stored as a
multi-file glTF, with geometry in four `.bin` parts and 14 JPEG textures, so every file stays under GitHub's
25 MB browser-upload limit. Reflections are added live from `images/lab_environment.jpg`, a 360° Redshift
render of the lab.

## Files

```
index.html             the web page
css/style.css          styling (light and dark mode)
js/viewer.js           camera views, loading bar, keep-inside-the-lab limits
images/preview.jpg     still render shown while the model loads
images/lab_environment.jpg  Redshift 360° render of the lab, used for live reflections
models/                the model: oedometer_lab.gltf + .bin geometry parts + .jpg textures (62 MB)
```
