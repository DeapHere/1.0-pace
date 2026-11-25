# 1.0 Pace

A pace tracker for Minecraft 1.0 RSG speedruns. It posts your splits to the Discord pace channel as you play, with your skin and Twitch link, and pings the people following that pace.

It's an app, not a mod. It only reads the stats file StatsPerWorld keeps in your world, plus whether the Nether and End folders exist yet. It never opens level.dat or any other world data, and never touches the game.

## Splits

- **Nether:** you first go into the Nether
- **Fortress:** you first mine nether brick, nether brick fence or stairs, or nether wart
- **Pit start:** you place a pressure plate, then die, outside the Nether
- **End:** you first go into the End
- **Finish:** you leave the End through the exit portal (not by dying)

Splits can show up a few seconds late, because the game only saves stats every few seconds.

## Setup

1. Install StatsPerWorld in each of your 1.0 instances.
2. Download `oldschool-pace-tracker.zip` from the latest release and unzip it.
3. Open `oldschool-pace-tracker.jar`, enter your Minecraft name and pick your instance folders (ctrl-click to pick several for a wall).
4. Leave the window open while you play and start a new world. Set your Twitch from the gear to link it in your posts.

A run is only tracked from a brand new world.

## Pings

In the Discord, pick a Pit start pace (sub 11:30 to 14:00) and an End pace (sub 25 to 30, or any) from the PaceTracker1.0 dropdowns to get pinged when someone beats it.
