Overview

THE DESCENT is a fast-paced 2D action platformer built entirely with HTML5 Canvas and vanilla JavaScript.
Fight your way through a hostile underground zone filled with enemies, traps, and precision platforming challenges.

Your goal is to survive the descent, eliminate enemies, and reach the exit.

⸻

Features
	•	Responsive combat system
	•	Directional sword attacks
	•	Hit detection, knockback, and stun mechanics
	•	Score and kill tracking
	•	Tight platforming controls
	•	Smooth movement with acceleration and friction
	•	Double jump, coyote time, and jump buffering
	•	One-way platforms and spike hazards
	•	Enemy AI
	•	Patrol, chase, and attack behaviors
	•	Aggro range and combat reactions
	•	Handcrafted level design
	•	Multiple zones with increasing difficulty
	•	Platforming sections, spike gauntlets, and gaps
	•	Final goal portal to complete the level
	•	Visual polish
	•	Particle effects (hits, jumps, death, embers)
	•	Camera smoothing and screen shake
	•	Dynamic lighting and glow effects
	•	Animated UI and menus

⸻

Controls

Action	Key
Move	WASD / Arrow Keys
Jump	Space (double jump)
Attack	Left Click / J
Crouch	C / Ctrl


⸻

Gameplay Loop
	1.	Start from the left side of the level
	2.	Navigate platforms and avoid hazards
	3.	Defeat enemies to increase score
	4.	Reach the exit portal
	5.	Earn a rank based on performance

⸻

Scoring and Ranking
	•	Enemies defeated increase score
	•	Final rank is based on total score:
	•	S Rank — high skill run
	•	A / B / C — based on performance

⸻

Game States
	•	Menu — start screen
	•	Playing — core gameplay
	•	Dead — retry after death
	•	Win — victory and rank screen

⸻

Tech Stack
	•	HTML5 Canvas
	•	Vanilla JavaScript
	•	Custom physics and collision system
	•	Fixed timestep game loop (60 FPS)

⸻

Architecture Highlights
	•	Tile-based level system (80x16 grid)
	•	Entity system (player and enemies)
	•	Physics:
	•	Gravity
	•	Collision resolution (X/Y axis)
	•	Camera:
	•	Smooth follow and shake
	•	Particle system:
	•	Multiple presets (hit, slash, ember, etc.)

⸻

How to Run
	1.	Download or clone the repository
	2.	Open game.html in your browser
	3.	Play instantly with no build required

⸻

Future Improvements
	•	Additional enemy types
	•	Multiple levels or zones
	•	Sound design and music
	•	Boss encounters
	•	Save or progression system
