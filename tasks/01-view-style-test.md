# Task 01: view style test

**Goal:** build a small, throwaway test page so the owner can try different camera and map styles and pick one for PokeWar. This is not the game. Don't build economy, combat rules, menus or anything else beyond what's listed here.

Read `CLAUDE.md` first. Its rules still apply, except where this task says placeholders are fine.

## Before you start

1. Propose a tech stack for this test (language, rendering library, build tool) and say whether it would also suit the real game, which is a web RTS on GitHub Pages for PC and mobile. Wait for the owner's yes.
2. Ask the owner anything this task leaves unclear. Don't guess.

## The styles to compare

Build all of these in **one page**, showing the same test scene, with buttons (and number keys 1–4 on PC) to switch between them instantly:

| Key | Style | What it looks like | Reference |
| --- | --- | --- | --- |
| 1 | **Top-down, flat** | Square tiles, camera looking down at a slight angle, like the pixel Pokémon games and Pokémon Mystery Dungeon. No height | Pokémon Mystery Dungeon, Pokémon Emerald |
| 2 | **Top-down with height** | Same as 1, plus raised ground: cliffs, a plateau and a ramp, drawn like ledges and cliffs in the Pokémon games | Pokémon games' cliffs and ledges, StarCraft's high ground |
| 3 | **Isometric with height** | Diamond-shaped tiles seen from an angle, with the same cliffs, plateau and ramp | StarCraft 1 (Brood War), Age of Empires II |
| 4 | **3D ground, 2D sprites** (optional; ask the owner before building it) | A 3D map with a tilted camera; the Pokémon stay flat pixel sprites that always face the camera | Octopath Traveler, Pokémon Legends-style camera |

## The test scene

The same scene in every style, about 40 × 40 tiles:

- Grass, a strip of water, a forest with single trees, a few rock outcrops and a grove of Berry bushes.
- A plateau with cliffs on most sides and one ramp up.
- One placeholder Command Center building and one smaller building.
- Squads of Pokémon: for example an Eevee (이브이) squad of 3, a Zigzagoon (지그제구리) squad of 3, a Snorlax (잠만보) squad of 1, and a few enemy dummy squads to attack. Members of a squad move together in a loose group.

**Sprites:** use PMD sprites from the PMD Collab SpriteCollab repository on GitHub, with their walk and idle animations and 8 facing directions if available. Add every sprite you use to `CREDITS.md` with its artist, as the PMD Collab asks, and check its license. If you can't get the sprites, use simple placeholders and tell the owner.

**Terrain art:** quick placeholder tiles are fine, but keep them in a pixel style that fits the sprites, so the owner can judge the look.

## What the owner needs to be able to do

**Camera**

- PC: pan with the edge of the screen, arrow keys or middle-mouse drag; zoom with the mouse wheel.
- Mobile: pan with one-finger drag on empty ground; zoom with a pinch.

**Selecting and moving**

- Click or tap a squad to select it. Selecting any member selects its whole squad.
- Box-select several squads (PC: drag with the left mouse; mobile: suggest a way, such as a select-mode button, and ask the owner first).
- Right-click (PC) or tap the ground (mobile) to move. Squads must path around trees, rocks, water and cliffs, and use the ramp to reach the plateau.
- Order a squad to attack a dummy: members walk up and play a simple attack animation. No real damage rules needed.

**Seeing the scene**

- Units walk behind and in front of trees, cliffs and buildings correctly (depth sorting).
- A toggle for a simple fog of war that reveals what units can see. Make it optional for each style, so the owner can compare high-ground vision: units on low ground can't see up the cliff, while units on the plateau can see down.
- A small minimap in a corner.

**Performance**

- Show frames per second on screen.
- A button that spawns 100 more squads, so the owner can see how each style holds up with a big army, on PC and on a phone.

## Delivery

- Put the test page somewhere the owner can open on both PC and phone, for example GitHub Pages from a separate test branch or folder, and give the owner the link.
- Keep the code for this test separate from the real game's code (for example in a `prototypes/view-style-test/` folder).
- When it's done, tell the owner what works, what doesn't, and anything you had to guess.

## What the owner will judge

To help the owner compare, list these for each style after building it:

- How the PMD sprites look in it: do they fit the angle?
- How easy squads are to read and tell apart.
- How easy it is to click or tap the right unit, especially near trees and cliffs.
- Whether cliffs, the ramp and high ground are easy to read.
- How it feels on a phone.
- Frames per second with the extra 100 squads.
- How much harder it would be to build the full game in this style.
