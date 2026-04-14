# THE DESCENT

## Overview
THE DESCENT is a fast-paced 2D action platformer built entirely with HTML5 Canvas and vanilla JavaScript.  
Fight your way through a hostile underground zone filled with enemies, traps, and precision platforming challenges.

Your goal is to survive the descent, eliminate enemies, and reach the exit.

---

## Features

### Combat
- Directional sword attacks  
- Hit detection, knockback, and stun mechanics  
- Score and kill tracking  

### Movement
- Smooth acceleration and friction  
- Double jump  
- Coyote time and jump buffering  
- One-way platforms  

### Enemies
- Patrol, chase, and attack behaviors  
- Aggro system  

### Level Design
- Handcrafted zones with increasing difficulty  
- Platforming sections, spike traps, and gaps  
- Final exit portal  

### Visuals
- Particle effects (hits, jumps, death, embers)  
- Camera smoothing and screen shake  
- Lighting and glow effects  

---

## Controls

- Move: `WASD` or `Arrow Keys`  
- Jump: `Space` (double jump)  
- Attack: `Left Click` or `J`  
- Crouch: `C` or `Ctrl`  

---

## Gameplay Loop

1. Start from the left side of the level  
2. Navigate platforms and avoid hazards  
3. Defeat enemies to increase score  
4. Reach the exit portal  
5. Earn a rank based on performance  

---

## Scoring

- Enemies increase your score  
- Final rank is based on performance:

| Rank | Requirement |
|------|------------|
| S    | High score run |
| A    | Strong performance |
| B    | Average run |
| C    | Basic completion |

---

## Game States

- Menu — start screen  
- Playing — active gameplay  
- Dead — retry state  
- Win — victory screen  

---

## Tech Stack

- HTML5 Canvas  
- Vanilla JavaScript  
- Custom physics and collision system  
- Fixed timestep game loop (60 FPS)  

---

## How to Run

```bash
# Option 1
Open game.html in your browser

# Option 2 (recommended)
Use Live Server in VS Code
