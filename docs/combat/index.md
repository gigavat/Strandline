---
title: Combat
---

# Combat

<figure><img src="{{ '/assets/img/fight_shield.jpg' | relative_url }}" alt="Close dogfight, a shield lights up where it is hit"></figure>

## Guns

- **Right mouse button** fires. Guns turn toward the cursor, each within its own arc, so you aim with the mouse while steering with the left button.
- The **yellow mark** in front of the selected target is the lead point: shoot there, not at the ship. Over an enemy it becomes a red ring with four teeth.
- Guns draw **energy** from the ship's generator. A bigger ship has a stronger generator; a higher-class gun gives more damage per unit of energy.
- The **weapons panel** (bottom right) shows every gun and why it is silent; click a gun to switch it off or on.
- If a gun cannot reach the cursor it stays silent. Dots under the cursor show how many guns are blocked (red — at their limit), or the text **outside gun arcs** when none can reach.

Special guns:

| Type | How it works |
|---|---|
| Beam | Hits instantly while you hold fire. |
| Rail gun | Charges while fire is held and fires on its own when full; releasing early fires a weaker shot. |
| Shotgun | A spread of pellets, deadly up close, weak at range. |

## Shields and damage types

Every gun deals one of three damage types, and every shield has a class. A shield takes **60%** damage from the type it resists and **150%** from the type it is weak against. Damage that breaks through the shield hits the hull in full.

| Shield | Resists | Weak against |
|---|---|---|
| Mirror | energy (lasers, beams) | plasma |
| Magnetic | plasma | kinetic (rail guns, shotguns) |
| Inertial | kinetic | energy |

### Effects and combos

Mk III guns (and some enemy guns) build up an effect on hit: **Burn** (the hull burns past the shield), **Shock** (engines knocked out, slower speed and turning) or **Overload** (energy drained, no afterburner and no missile lock). A second, different effect on the same target sets off a combo:

| Combo | Effects | Result |
|---|---|---|
| Rupture | Burn + Shock | a single heavy hit to the hull |
| Flash | Burn + Overload | an explosion that hits enemies around the target |
| Stun | Shock + Overload | the target is frozen in place |

## Missiles, mines and flares

<figure><img src="{{ '/assets/img/fight_missiles.jpg' | relative_url }}" alt="Missiles with smoke trails"></figure>

- <kbd>1</kbd> — **missile salvo** from the launchers. Homing missiles need a lock: keep the target in front of you until the lock fills (about a second). Unguided rockets fly straight.
- <kbd>2</kbd> — **mine** behind the ship; it finds an enemy on its own.
- <kbd>3</kbd> — **flare**: pulls incoming missiles away.
- The HUD warns about missiles flying at you.

**Dodging a missile.** About half a second before impact a missile stops correcting its course and flies to where it expects you to be. A sideways dash (<kbd>Shift</kbd> + <kbd>A</kbd> / <kbd>D</kbd>) started 0.3–0.6 s before impact makes it miss. A barrel roll moves you sideways more slowly and only works at about 0.55–0.6 s.

## Manoeuvres

Hold <kbd>Shift</kbd> and press a movement key:

- <kbd>S</kbd> — **flip**: the engine cuts out, the nose swings 180° and you keep drifting the same way — shoot at whoever is chasing you;
- <kbd>A</kbd> / <kbd>D</kbd> — **dash** sideways;
- <kbd>Q</kbd> / <kbd>E</kbd> — **barrel roll** with a sideways slide.

All manoeuvres share a 3-second cooldown (the **Shift MANOEUVRES** line on the ship panel turns yellow if you press too early). Enemy pilots use the same tricks.

## Repairs in flight

- <kbd>G</kbd> — **repair bot**: restores hull.
- <kbd>B</kbd> — **shield battery**: restores the shield.

Both are bought in **Outfitting → Ammo and Supplies**. Otherwise the hull is only repaired at a station or spaceport, for credits.

## Loot

Destroyed ships drop containers with goods and sometimes their guns. Containers do not pick themselves up: select one and press <kbd>V</kbd> — the **tractor beam** pulls it into the hold. If the hold is full, the cargo stays in space.

## How hard is it

On the starting Swift at **Normal** difficulty, two pirates are a fair fight you should win. Three with a leader is a coin flip. Four is very hard — upgrade the ship first or bring a crew.

**Difficulty** is chosen in the lobby (the **Crew** panel) or in the <kbd>Esc</kbd> menu settings. **Easy** brings about a third fewer enemies, **Hard** about 40% more; enemies also aim a little worse or better, and jobs pay 10% less or 15% more. Loot, market prices and story rewards stay the same. In a crew, the host's difficulty applies to everyone.

## Losing your ship

<figure><img src="{{ '/assets/img/en/ship_lost.jpg' | relative_url }}" alt="Ship lost window"><figcaption>What was lost and what stays.</figcaption></figure>

The pilot ejects in a capsule and the wrecked ship is towed to the last station or spaceport you visited: hull at 10%, repairs cost credits. The cargo is gone, one installed item (a gun, a launcher or the shield) burns up, and active contracts fail. Credits, engine, scanner and ammo are kept. A ship left behind in a collapsed pocket is lost entirely — then a basic Swift waits for you.
