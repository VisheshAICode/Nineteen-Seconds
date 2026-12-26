# Nineteen Seconds

**This snowflake lives for 19 seconds.**

A drop of water freezes inside a cloud. A snowflake grows out of it, falls with hundreds of others, lands on red wool and melts. What is left is a drop of water, and the story begins again.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- A real growth simulation: the crystal is not drawn, it freezes cell by cell
- Every number grows a different snowflake
- Ice that bends the light behind it, with sparkles and a hint of rainbow
- Snowfall with 900 falling crystals
- Red knitted wool, melting ice and a drop that works like a lens
- The end meets the beginning, so the story runs in an endless loop
- Grow your own snowflake, turn it, zoom in and save it as a picture
- No image files, no video footage, no 3D models, no libraries

## Technologies

JavaScript and WebGL2 (GLSL shaders).

## Dependencies

To watch: nothing to install. You need a current version of Chrome, Edge or Firefox with graphics acceleration turned on.

To change the code: Node.js 18 or newer. `npm install` downloads esbuild, which joins the source files into one.

## Installation

Unzip `Nineteen_Seconds.zip` anywhere.

## Run it

**Easy way:** double-click `index.html`. The finished program is already built in `flake.js`, so it also works offline. The page needs a moment at the start, because it grows nine snowflakes.

**After changing the code in `src`:**

```bash
npm install
npm run build
```

Then reload `index.html`. Or run `npm run watch` and open http://localhost:5173

## Controls

| Control | What it does |
|---|---|
| **grow a new one**, or `N` | Grow a new snowflake |
| `S` | Save the picture |
| Drag | Turn the snowflake |
| Scroll | Zoom |
| Buttons, or `1` to `4` | Jump to Drop, Grow, Fall or Melt |
| `Space` | Pause |
| `R` | Start the story again |

The page has no sound: the music in the reel was made separately.

**Slow computer?** Make the browser window smaller.

## Project structure

```
Nineteen_Seconds/
├── index.html
├── style.css
├── flake.js            the finished, built program
├── package.json
├── README.md
└── src/
    ├── main.js         crystals, drawing order, controls
    ├── crystal.js      the growth simulation
    ├── flake.js        turns a crystal into pictures
    ├── story.js        what happens when
    ├── paint.js        sky, wool, ice, water and snow
    └── gl.js           small WebGL2 helpers
```

## How it works

1. `crystal.js` works on a honeycomb. Every cell holds some water. A cell that has enough water next to the ice freezes. This idea comes from the snow crystal model that Clifford Reiter published in 2005.
2. The simulated weather changes while the crystal grows. Dry air makes thin arms, wet air fills the gaps. That is why every number looks different.
3. All six arms meet the same weather, so they grow alike. The code calculates one twelfth of the crystal and repeats it.
4. `flake.js` stores when each spot froze. The film simply runs through these times.
5. `paint.js` bends the background behind the ice, a little more for blue than for red.

## Make it yours

- Another main snowflake: change `15` after `HERO` in `src/main.js`, or add `?seed=8` to the address
- The weather: `weather` in `src/crystal.js`
- Colour of the wool: `vec3(.62, .022, .034)` in `src/paint.js`
