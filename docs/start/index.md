---
title: Getting started
---

# Getting started

## Download and run

Download the archive for your system from [Releases](https://github.com/gigavat/Strandline/releases) and unpack it. Nothing needs to be installed.

**macOS.** Move `Strandline.app` to Applications (or anywhere) and open it. The Mac build is signed and notarized by Apple, so it opens with a double click and no warnings.

**Windows.** Run `Strandline.exe`. The demo is not signed yet, so SmartScreen may show "Windows protected your PC": click **More info → Run anyway**. When you first open the lobby, Windows may ask about network access — allow it to play with friends.

**Linux** (x86_64, Steam Deck too). Unpack the `.tar.gz` and run `./Strandline.x86_64`. It needs a graphics driver with Vulkan. On Steam Deck you can add it to Steam as a non-Steam game in Desktop mode, or run the Windows build through Proton.

The demo is tested on Apple Silicon Macs. On Windows and Linux it needs a graphics card with Vulkan support; without it the game falls back to DirectX 12 (Windows) or OpenGL.

## The lobby

The game opens in the lobby, right where your pilot last left their ship: in a hangar, at a spaceport or out in space.

<figure><img src="{{ '/assets/img/en/lobby.jpg' | relative_url }}" alt="The lobby in the Anchor station hangar"><figcaption>The lobby. The menu is at the top, your crew at the top right; the bottom line shows what you picked.</figcaption></figure>

- **Operations** — opens the **Where to** window (below).
- **Hangar** — the services of the station or spaceport where your ship stands: trade, outfitting, shipyard, bar (see [Stations and bars](../stations/)).
- **My Pilot** — your pilot card, ship and cargo, relations and ranks with the factions; switch, create or delete pilots here.
- **Settings** — sound, picture quality, art style and key bindings.
- **Crew** (top right) — open your lobby to friends or join theirs (see [Playing with a crew](../crew/)).

The line at the bottom shows what you are about to do. **Where to** changes it, **Start** launches.

### Where to

<figure><img src="{{ '/assets/img/en/where_to.jpg' | relative_url }}" alt="The Where to window"><figcaption><b>Where to</b>: the story, the free world and operations in one window. Pick a card on the left, read it on the right and press <b>Select</b>.</figcaption></figure>

- **Story** — the next chapter. Chapters start from the lobby: a short briefing with the client, then you start right where the chapter begins, and a debrief waits back in the lobby.
- **Free World** — continue playing from where you are.
- **Operations** — short missions for a client, for pay: in a wormhole pocket or on a planet (see [Operations and wormholes](../sorties/)).

## Your pilot

Each pilot has their own ship, credits, cargo, relations and story progress. A new pilot first gets an appearance: pick a face, build, hairstyle and clothes, or press **Random**.

<figure><img src="{{ '/assets/img/en/look.jpg' | relative_url }}" alt="Pilot appearance editor"><figcaption>The appearance editor. You can come back to it any time with <b>Appearance</b> in <b>My Pilot</b>.</figcaption></figure>

A new game starts with a short story prologue at the “Salma Prime” spaceport, on a basic Swift light fighter. The first question is whether you want training: it teaches flight, combat and docking step by step. You can skip it and go straight to the “Anchor” station bar.

## Settings

<figure><img src="{{ '/assets/img/en/settings.jpg' | relative_url }}" alt="Settings"><figcaption><b>Esc</b> in flight opens the menu with settings. Changes apply at once.</figcaption></figure>

- **Sound and Graphics:** volume of everything, effects and voices; fullscreen; picture quality (low, medium, high); art style — **3D** (regular materials and lighting, the default) or **Painted** (flat colours and ink outlines); language. The game starts in English; Russian, with Russian voice-over, is one click away in the lobby settings.
- **Flight controls** and **Ground controls:** turn sensitivity and every key. Click an action, then press the new key; if the key is taken, the game offers to swap.

## Saving

The game saves itself when you dock or land, when you go back to the lobby, and when you close the window in flight (then it remembers your spot in space). In single player the <kbd>Esc</kbd> menu pauses the game. In a crew there is no pause: menus do not stop the world, so dock somewhere safe before stepping away.
