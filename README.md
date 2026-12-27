# Celestial Armillary Orb

A glowing pearl inside five nested rings of gold and obsidian, turning slowly in your browser. Everything you see is generated in code with [Three.js](https://threejs.org): there are no 3D models, image textures or Blender files.

**[Open the live version](https://sohail78692.github.io/Celestial-Armillary-Orb/)**

[![The Celestial Armillary Orb: a pearl in a gold wire cage, surrounded by nested gold and obsidian rings](docs/orb.jpg)](https://sohail78692.github.io/Celestial-Armillary-Orb/)

## Controls

| Action | Mouse and keyboard | Touch |
| --- | --- | --- |
| Orbit, in any direction | Drag | Drag with one finger |
| Zoom towards the pointer | Scroll, or `+` and `-` for the centre | Pinch |
| Slide the view when zoomed in | Right-drag | Drag with two fingers |
| Reset the view | Reset button, or `0` | Reset button |
| Pause or play | Pause button, or `Space` | Pause button |
| Perspective or orthographic | View switch | View switch |

If your system is set to reduce motion, the orb starts paused.

## What's in it

![Close-up of the pearl, its geodesic cage, and the engraved gold rings](docs/close-up.jpg)

- **Pearl:** a clearcoated, iridescent sphere. A custom shader adds the drifting pearl colours and a warm inner glow that pulses.
- **Cage:** a geodesic sphere of fine gold wire with a small node at every intersection.
- **Obsidian rings (1 and 3):** bevelled triangular tiles inside a raised gold diamond lattice. Each tile is cut slightly differently, so they catch the light at different moments.
- **Notched gold ring (2):** recessed rectangular notches, rivets and a milled edge, all real geometry.
- **Graduated gold rings (4 and 5):** engraved tick marks, joined by pivot pins.
- **Surroundings:** four-pointed stars and tiny orbits on a charcoal gradient.

The rings work like a real gimbal. Each one hangs on pins from the ring outside it and turns on its own axis at its own speed. They are sized so that no two can ever collide.

## Run it locally

Download or clone the repository and open `index.html` in a modern browser. There is nothing to install or build.

```sh
git clone https://github.com/sohail78692/Celestial-Armillary-Orb.git
```

You need an internet connection, because Three.js r180 loads from the jsDelivr CDN, and a browser with WebGL 2.

## How it's built

The whole app is one file, [`index.html`](index.html), laid out in this order:

| Section | What it does |
| --- | --- |
| Layout | Ring sizes, each in its own spherical shell |
| Studio environment | Procedural softboxes turned into reflections with PMREM |
| Lighting | Warm key, cool rim, soft fill, and a light inside the pearl |
| Materials | Physically based gold, obsidian and pearl, with shader additions |
| Geometry | Builders for the lattice rings, gold bands, pins and cage |
| Assembly | Parents the rings together and sets their axes and speeds |
| Cameras | Orbit, zoom, reset, and the blend between the two views |
| Post-processing | Antialiasing, light bloom and tone mapping |

To change how it moves, edit the `joint(...)` lines in the assembly section. The last value is the speed, so `TAU / 74` means one turn every 74 seconds.

On slower graphics hardware the page lowers its resolution a little to stay smooth.

## Licence

Released under the [MIT Licence](LICENSE). Three.js is also MIT licensed.
