# Ants Vs. SomeBees 🐜🐝

This repository contains my solution to the **Ants Vs. SomeBees** project from CS 61A.  
It’s a tower-defense style game where you strategically deploy different types of ants to defend the colony’s queen from invading bees.

---

## Overview

- **Language:** Python 3  
- **Main file edited:** `ants.py`  
- **Goal:** Extend a large existing codebase by implementing new ant types, places, and game mechanics using classes, inheritance, and method overriding.

---

## Gameplay Summary

- You place ants along tunnels to stop bees marching from the **Hive** toward the **Queen**.
- Each ant has a **food cost**, **health**, and sometimes special abilities (e.g. throwing leaves, exploding, eating bees).
- Bees move forward each turn and attack ants.
- You **win** if all bees are defeated before any bee reaches the queen’s end of the tunnel.  
- You **lose** if a bee reaches the end or the queen dies.

---

## Key Features I Implemented

### Core Mechanics
- Set up **ant actions and food costs** for worker and combat ants (e.g. `HarvesterAnt`, `ThrowerAnt`).
- Implemented **place connections** so each `Place` tracks its `entrance` and `exit` to form tunnels.
- Wrote the targeting logic for `ThrowerAnt` so it finds the **nearest bee in front** and throws at a random one there.

### New Ant Types
- Implemented multiple specialized ants using **inheritance** and **class attributes**, for example:
  - **ShortThrower / LongThrower:** Throw only within a limited or distant range.
  - **FireAnt:** Deals damage to all bees in its place when it dies, in addition to normal attacks.
  - **WallAnt / other tank ants:** High-health ants that soak up damage.
  - **HungryAnt:** “Eats” a bee whole, with a cooldown before it can act again.

### Container & Tank Ants
- Implemented **container ants** (`ContainerAnt`, `ProtectorAnt`, `TankAnt`) that can **hold another ant** in the same `Place`.
- Updated ant-placement logic so:
  - Only valid combinations of container/non-container ants are allowed.
  - Both the container and the contained ant can act correctly.
  - Tank-style ants can **damage all bees** in the same place every turn.

### Water & Waterproofing
- Added a new `Water` place type and an `is_waterproof` attribute for insects.
- Implemented logic so **non-waterproof insects die** when placed in water.
- Created **waterproof ants** like `ScubaThrower` that behave like a ranged ant but survive in water.

### Queen Ant
- Implemented the special **`QueenAnt`**:
  - Behaves like a throwing ant but also **doubles the damage** of ants behind her (once per ant).
  - If the real queen’s health reaches 0, the ants immediately **lose the game**.
  - Ensured correct handling of tunnels, exits, and container ants when buffing damage.

# Graphical interface
python3 gui.py
