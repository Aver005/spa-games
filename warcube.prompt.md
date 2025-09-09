Generate a complete, single HTML file for a top-down shooter (TDS) survival game called "Warcube" with a minimalist geometric aesthetic and polished visual feedback. The implementation must be self-contained with no external dependencies.

Core Requirements:

Visual Design & Core Loop:

Implement a top-down 2D view on a <canvas> element. The aesthetic is minimalist: use simple geometric shapes (cubes) for entities.
The player is a green cube. It must smoothly rotate to always face the current mouse cursor position.
Enemies are red cubes. They must spawn at the edges of the map and use a simple AI to pathfind towards the player's current position.
The game is wave-based. The number of enemies per wave must follow an exponential growth formula (e.g., baseEnemies * (growthRate ^ waveNumber)).
After a wave is cleared, a shop menu must appear, allowing the player to purchase permanent upgrades before starting the next wave.

Player Controls & Mechanics:

Movement: WASD keys for fluid movement in eight directions.
Aiming: The player cube rotates to face the mouse cursor at all times.
Shooting: Left-click to fire a projectile from the center of the player towards the cursor. Implement a visual cooldown/reload mechanic (e.g., a bar that fills up after shooting, limiting the rate of fire).
Reloading: Implement a magazine system. Pressing R should manually initiate a reload animation, which takes a set amount of time where the player cannot shoot.

Shop & Progression System:

Currency is awarded for completing a wave. The reward should scale with the wave number.
The shop menu must appear between waves and offer a grid of upgrade buttons. Each upgrade can be purchased with currency.
Implement the following upgrade examples (each should have a clear icon/name/description and cost):
Extended Mag: Increases magazine size. Can be purchased multiple times.
High-Caliber Rounds: Increases damage per bullet. Can be purchased multiple times.
Cryo Rounds: Adds a slow effect to bullets, reducing enemy movement speed for a duration. Can be purchased once.
Quantum Displacer: Adds a chance for bullets to teleport the enemy to a random location on the map. Can be purchased once.
Vampiric Strike: Killing an enemy restores a small amount of player health. Can be purchased once.
Purchased upgrades must persist for all subsequent waves.

Polish & "Juice":

Pay extreme attention to visual feedback. This is critical for the feel of the game.
Implement particle effects for: muzzle flash when shooting, bullet trails, enemy death explosions, and enemy hit sparks.
Use smooth animations for: player movement and rotation, enemy movement and "aggro" (e.g., they could pulse red when they spot the player), UI transitions for the shop, and reloading.
Add a health bar above the player and enemies.

Include a persistent HUD showing: current wave, currency, ammo count (e.g., 12/30), and active upgrade icons.
Add satisfying sound effects for shooting, reloading, enemy hits, enemy deaths, and purchasing upgrades (generate these with JSFXR or a similar method and encode as base64 data URLs).
Add a dynamic background soundtrack that becomes more intense during waves and calmer during the shop phase.

Code Structure:

Use pure, vanilla JavaScript. No frameworks or libraries.
Keep all HTML, CSS, and JavaScript in a single file for easy execution.
Use a structured, object-oriented approach with classes for Player, Enemy, Bullet, Particle, WaveManager, and Shop.
Use requestAnimationFrame for the main game loop.
Implement efficient object pooling for bullets and particles to manage garbage collection.

Output:
Provide the complete, final, and runnable HTML code. The CSS should be embedded in a <style> tag and the JavaScript in a <script> tag. The code must be well-commented, particularly for the game loop, physics, and upgrade logic. Ensure all visual elements are drawn on the canvas with attention to detail.