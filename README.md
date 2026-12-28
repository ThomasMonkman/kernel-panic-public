# Kernel Panic

**A co-op survival map and mod for Supreme Commander: Forged Alliance, for 1 to 16 players.**

![A cycle of KERNEL's machines breaking on the colony's wall](images/wave.jpg)

The colony's factory AI, KERNEL, has taken over the map and is building its own army. Hold your base through eight
attack cycles, each bigger than the last, or fight your way across the map and destroy KERNEL itself.

- **Eight attack cycles**, from a couple of hundred Motes to thousands of machines from every side.
- **Two ways to win:** survive all eight cycles, or destroy KERNEL.
- **Nine places to take**, and every player gets the full reward from each.
- **Scales with your group**, solo to 16 players, with six difficulty levels.

## Install

You need:

- your own copy of **Supreme Commander: Forged Alliance** (Steam or GOG);
- **[RTS Core Engine](https://github.com/ThomasMonkman/rts-core-engine/releases) 0.5.6 or newer**, and what it needs to run.

Kernel Panic is made for RTS Core Engine. It has not been tested in the original game or in FAF.

1. Download the **mod** and the **map** from [Releases](../../releases).
2. Unpack the mod into your `mods` folder and the map into your `maps` folder. You should end up with
   `mods/kernel_panic_mod` and `maps/kernel_panic`.
3. Start a skirmish or multiplayer lobby, pick the map **Kernel Panic**, and turn on the mod **Kernel Panic**.

The map won't start without the mod. In multiplayer, everyone needs both.

**Updating from v1:** delete the old `mods/runaway_units` and `maps/runaway_grid` folders first. v2 uses new folder names.

If you have FAF installed, the engine uses the same `maps` and `mods` folders as FAF. If you keep them somewhere else,
start the engine with `--vault "<the folder with maps and mods in it>"`.

## Lobby options

| Option | Choices |
|---|---|
| **Difficulty** (how many machines come) | Easy (0.67x), Normal (1x), Hard (1.33x), Very Hard (2x), Insane (3x), Impossible (10x) |
| **Time until the first cycle** | the same as between cycles (default), or 2 to 30 minutes |
| **Time between cycles** | 3 to 10 minutes, 7 by default |
| **Most machines at once** | 3,000, 4,000, 6,000 (default), 8,000, 10,000, 15,000 or 20,000 |

KERNEL stops sending small machines while the most allowed are alive, and carries on as they die. Its heavy machines and
Drones always come. More than 6,000 needs a fast computer, and in multiplayer everyone needs one.

With the default times the first cycle arrives at 7:00 and the final one at 56:00. Impossible puts thousands of machines on the map at once, so expect it
to be hard on your computer too.

## What you can take

![KERNEL in its citadel](images/kernel.jpg)

| Target | What every player gets |
|---|---|
| **Foundry Inhibitor** | 6 support commanders |
| **Research Inhibitor** | engineers, commanders and factories build twice as fast |
| **Armory Inhibitor** | 2 experimentals |
| **Foundry** | +200 mass a second |
| **Reactor** | +10,000 energy a second, and storage for 50,000 more |
| **Weapons Lab** | an EMP that shuts down all of KERNEL's machines for 45 seconds, once |
| **Freight Yard** | a convoy of 30 tier 3 units every 4 minutes |
| **Assembly Line** | 3 Juggernauts and 2 Lancers, now and with every cycle |
| **Stack Field** | every cycle comes 60 seconds later |

## The machines

![KERNEL's machines](images/machines.jpg)

| Machine | What it does |
|---|---|
| **Mote** | tiny, and there are hundreds of them |
| **Shard** | a tougher Mote that slowly takes over from them |
| **Mote Mother** | covers the swarm with a shield |
| **Drone** | a flying gun platform |
| **Lancer** | charges for 30 seconds, hits one experimental with a huge shot, then dies |
| **Juggernaut** | a heavy laser, and a stream of missiles for your aircraft |
| **Architect** | the biggest: three lasers, missiles, an EMP, and it prints more Motes |
| **Stalker** | fast, and hunts anything shelling KERNEL's sites; it never joins the attack cycles |

## Licence

Copyright (c) 2026 ThomasMonkman. [CC BY-NC-SA 4.0](LICENSE): share it and build on it with credit, not for money, under
the same licence. **Videos and streams are always fine, monetised or not.** See [NOTICE.md](NOTICE.md).

This is an unofficial fan-made mod. It is not affiliated with or endorsed by the game's owners or Forged Alliance
Forever (FAF). Thanks to FAF for keeping the game alive.
