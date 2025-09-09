You are an AI code generator. Produce a single-file SPA (index.html) that implements a minimal, polished "Maze" toy using Tailwind CSS and vanilla JavaScript—no frameworks, no external build tools. Requirements:
1. Single HTML file containing HTML, Tailwind CDN usage, CSS (if needed) and JavaScript. Keep code modular and well-commented.
2. Render a top-down maze with a clear start and a single exit. Maze must be procedurally generated per level with increasing complexity.
3. Place the player at the maze start; the player moves forward automatically at a constant speed along the maze path. The player’s movement path should be visually clear.
4. Spawn interactive "bomb" targets on the player's upcoming path. At any time there is exactly one active bomb that is positioned ahead on the player's route; when clicked at the correct timing (while it lies on the player's path and before the player passes it) it is destroyed and the next bomb appears further along the route.
5. Player only advances level if all bombs for that level are clicked with correct timing and the player reaches the exit. Missing a bomb (clicking wrong bomb or too late) should register a failure: optionally reset level or deduct a life.
6. Include UI: current level, remaining bombs, simple start/restart controls, and clear success/failure feedback.
7. Implement keyboard/touch accessibility to pause/resume. Ensure game loop is deterministic and avoids reliance on external libraries.
8. Keep file size and DOM complexity reasonable; prefer canvas or optimized DOM for rendering if needed.
9. Provide concise inline comments explaining maze generation, player movement, bomb spawn logic, and level progression.

Return only the single-file solution when asked; for now output only the prompt above.