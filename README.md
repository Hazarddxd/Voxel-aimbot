# Voxel Wars Aim Assist

A configurable Roblox Lua aim-assist script for Voxel Wars, intended to run through Madium.

**Source:** [aimbot](https://github.com/Hazarddxd/Voxel-aimbot/blob/main/aimbot) · [Raw file](https://raw.githubusercontent.com/Hazarddxd/Voxel-aimbot/refs/heads/main/aimbot)

## Features

- Hold **right mouse button** to aim at the closest visible enemy in the FOV.
- Player targeting, with team and line-of-sight checks.
- Configurable smoothing, lead, target part, FOV, and range.
- ESP labels, health bars, and outlines for opponents.
- On-screen menu and status indicator.

## Controls

| Input | Action |
| --- | --- |
| Right mouse button | Hold to aim |
| **T** | Toggle aim assist |
| **Y** | Toggle ESP |
| **G** | Toggle trigger bot |
| **N** | Toggle rear turn |
| **Insert** | Show or hide the menu |

## Setup

Join Voxel Wars with Madium connected, then run this in Madium's editor:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Hazarddxd/Voxel-aimbot/refs/heads/main/aimbot"))()
```

You can also open the [raw script](https://raw.githubusercontent.com/Hazarddxd/Voxel-aimbot/refs/heads/main/aimbot), copy its contents, and paste them into the editor.

The script starts with aim assist and ESP enabled. Use the menu or keyboard controls to change them while running.

## Configuration

The `Config` table is at the top of the Lua file. Common settings include:

| Setting | Default | Purpose |
| --- | ---: | --- |
| `FOVRadius` | `145` | Target selection radius in screen pixels |
| `Smoothness` | `0.18` | Camera easing; `0` is the fastest |
| `MaxDistance` | `1800` | Maximum aim target distance in studs |
| `TeamCheck` | `true` | Restrict targets to opposing teams |
| `VisibleCheck` | `true` | Require line of sight |
| `LeadSeconds` | `0.10` | Predict target movement |
| `ESPMaxDistance` | `2500` | Maximum ESP distance in studs |

## Copyright

Copyright (c) 2026 Hazarddxd. All rights reserved.

This project is proprietary software.

No permission is granted to copy, modify, distribute, sublicense, or commercially exploit any part of this project's source code without prior written permission from the copyright holder.

Viewing this repository does not grant permission to reuse its contents.
