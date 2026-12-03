---
title: Playing with a crew
---

# Playing with a crew

Strandline is built for co-op. One player hosts the crew from the lobby, the others join by address. Everyone keeps their own pilot, ship, cargo and story progress.

<figure><img src="{{ '/assets/img/crew_cruise.jpg' | relative_url }}" alt="A crew flying in formation on cruise"></figure>


## Hosting and joining

1. The host opens the lobby. The **Crew** panel shows the host's addresses and a **Copy Address** button.
2. Every other player chooses **Join by Address** and enters that address.
3. All players must run the same version of the game.

**Over the internet.** The simplest way is [Tailscale](https://tailscale.com/download): both players install it and join the same network (one account, or the host invites a friend). The host's Tailscale address looks like `100.x.y.z` and is shown next to the home address. Without Tailscale, the host has to forward **UDP port 24680** on the router.

**On one computer** (to try it out): start the game twice and join `127.0.0.1` from the second window.

The flight HUD shows the connection quality under the hold line: **Link: N ms**. A yellow line means messages arrive late or get lost.

## What the crew shares

- **Free world.** Fly together across the systems. Enemies and loot are counted for the whole crew, not just for whoever is nearby: more pilots in the crew means more enemies. The host's difficulty applies to the whole crew.
- **Quick events.** Wormhole sorties started from the lobby take the whole crew. Loot from a pocket goes into a common pot and is split when everyone is out.
- **Contracts.** Jobs taken by any crewmate show up in everyone's journal. When the targets are destroyed, every pilot in the crew receives the **full** payment.
- **Story.** Everyone has their own story step. Steps such as reaching a place or destroying a group count for every crewmate on the same step in the same system. If you fall behind (your ship was lost or you missed the rift), you catch up with the crew and keep the rewards.

<figure><img src="{{ '/assets/img/crew_fight.jpg' | relative_url }}" alt="A crew fighting pirates together"></figure>

## On foot together

<figure><img src="{{ '/assets/img/foot.jpg' | relative_url }}" alt="A firefight on foot on the Mesa station"></figure>

During the station raid each player controls their own hero. A hero at zero health is **downed**, not killed: a crewmate holds <kbd>F</kbd> next to them to help them up — there is no time limit, and a red marker shows where the downed player is. If the whole crew is down, the fight restarts from the alarm. Before boarding the ships everyone gathers inside the marked circle.
