# Turbo Loop

A simple top-down arcade racer that runs in your browser. Race three rival cars over three laps — stay on the asphalt, the grass slows you down.

**▶ Play it:** https://rubyrudii.github.io/turbo-loop/

![Turbo Loop gameplay](media/screenshot.jpg)

Gameplay clip: [media/gameplay.mp4](media/gameplay.mp4)

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Steer | ← → or A D | ◀ ▶ buttons |
| Gas | ↑ or W | ▲ button |
| Brake / reverse | ↓ or S | ■ button |
| Start / restart | Space or Enter | Start button |

Your best race time is saved in your browser.

## Run it locally

It's a single file with no build step — just open `index.html` in any modern browser.

## How it works

- The track is a Catmull-Rom spline through 12 control points, pre-rendered once to an offscreen canvas.
- Rival cars follow the centerline with a look-ahead target and slow down for tight bends.
- Lap progress is tracked continuously along the centerline, so cutting the track doesn't count.
