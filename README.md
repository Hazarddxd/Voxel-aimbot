# HazardXD Aim — Voxel Wars

A configurable Roblox Lua aim-assist script for Voxel Wars, intended to run through Madium. It can target opposing players and bots, draw ESP, fire when a target crosses the trigger radius, and turn the camera toward nearby threats behind you.

## Features

- Hold **right mouse button** to aim at the closest visible enemy in the FOV.
- Player and bot targeting, with team and line-of-sight checks.
- Configurable smoothing, lead, target part, FOV, and range.
- ESP labels, health bars, and outlines for opponents and bots.
- Trigger bot with a small cursor radius and cooldown.
- Rear-threat camera turn for visible enemies or bots nearby.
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

1. Open [`outputs/HazardXD_Aim_Voxel_Wars.lua`](outputs/HazardXD_Aim_Voxel_Wars.lua) and copy its contents.
2. Join Voxel Wars with Madium connected.
3. Paste the script into Madium's editor and execute it.

The script starts with aim assist, ESP, trigger bot, and rear turn enabled. Use the menu or keyboard controls to change them while running.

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
| `TriggerRadius` | `8` | Trigger bot cursor radius in pixels |
| `TriggerCooldown` | `0.12` | Minimum time between trigger clicks in seconds |
| `BackTurnMaxDistance` | `55` | Rear-threat detection range in studs |

## Notes

Bot detection expects Voxel Wars bots under `Workspace.BotRigs`, with team and alive state exposed through the `Team` and `Alive` attributes.
