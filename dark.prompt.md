Please implement a small, single-file browser game (HTML + Tailwind CDN + JavaScript) with these requirements:
Layout and assets
Game canvas (or main game area) size: 1200×800 px.
Entire game area is dark (night), with only a circular “flashlight” reveal around the cursor.
Use Tailwind via CDN for styling; keep everything in one .html file.
Player and controls
Player is represented by a visible sprite or simple shape centered inside the flashlight area.
Player can move freely across the entire field using W, A, S, D keys with smooth continuous movement.
The cursor acts as the flashlight source: the flashlight follows the mouse cursor location on the canvas.
The flashlight initially has a small radius and low brightness (alpha).
Flashlight brightness/transparency should decrease (become dimmer/more opaque edges) as the cursor is further from the player: implement a function that reduces light intensity and/or radius proportionally to the distance between player and cursor.
Visibility and lighting
Only objects inside the flashlight circle are visible; outside that circle everything is dark/hidden.
Implement soft edges or radial gradient for the flashlight so visibility fades smoothly.
World objects and interactions
Scatter various collectible items, walls (impassable), and traps across the map. Use simple shapes or colored sprites.
Collectible items are picked up when the player collides with them.
Some collectibles temporarily increase the flashlight radius or increase its effective range (brightness or radius) for a limited duration—implement visible timers or visual feedback.
Walls block player movement and line-of-sight; keep them visible only when inside the flashlight.
Traps harm the player on contact (can be immediate death or health reduction; choose one and document it in comments).
Enemies
Add slow “zombie” enemies that spawn around the map and very slowly move toward the player's current position.
Zombies are only visible when inside the flashlight.
If any zombie touches the player the game ends (player dies).
Game rules and UI
The game runs until a zombie touches the player.
Show minimal UI: current active flashlight buffs (with remaining time), and a simple “Game Over” overlay when player dies.
Ensure the game works well in a modern browser without bundlers—all code in one HTML file.
Implementation constraints and quality
Use only plain JavaScript for logic (no frameworks). You can use Canvas API or DOM elements; pick what fits your approach and mention which you used in a comment.
Use Tailwind CDN for styling and layout but avoid external image assets—use simple procedural drawing, CSS, or embedded SVGs.
Keep code modular, commented, and readable. Include short comments explaining key parts: movement, lighting math, collision detection, enemy AI, and temporary buff handling.
Keep performance acceptable for the single 1200×800 scene with dozens of objects and a few zombies—use requestAnimationFrame, spatial checks, and simple collision math.
Deliverable
A single .html file that implements the complete game and fulfills the requirements above.
At the top of the file include a brief comment (2–4 lines) that states your rendering choice (Canvas or DOM), main mechanics implemented, and any design decisions (e.g., how flashlight intensity scales with distance and how traps behave).
You can now implement the game in one .html file following this specification.