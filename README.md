# Asteroids
 
A classic Asteroids-style arcade game built with Python and [pygame](https://www.pygame.org/). Pilot a ship through an asteroid field, shoot the rocks apart, and try not to crash.
 
## Motivation
 
I built this as part of Boot.dev's *Build Asteroids* guided project. The goal was hands-on practice with:
 
- Object-oriented programming: a base `CircleShape` class that the player, asteroids, and shots inherit from
- Game-loop fundamentals: handling input, updating state, and drawing each frame at a steady frame rate
- Working with sprite groups and collision detection in pygame
- Local Python tooling, including virtual environments and dependency management with `uv`

## Quick Start
 
**Requirements:** Python 3.13 or newer and [uv](https://docs.astral.sh/uv/).
 
```bash
git clone https://github.com/Feared81/asteroids.git
cd asteroids
uv sync
uv run main.py
```
 
`uv sync` creates the virtual environment and installs the dependencies (pygame 2.6.1). `uv run main.py` starts the game.
 
## Usage
 
Run the game from the project folder:
 
```bash
uv run main.py
```
 
### Controls
 
| Key | Action |
|---|---|
| `A` / `D` | Rotate the ship left / right |
| `W` / `S` | Move forward / backward |
| `Space` | Shoot |
 
New asteroids drift in from the edges of the screen. Shoot one and it splits into two smaller, faster pieces; the smallest ones are destroyed outright. If an asteroid touches your ship, the game is over and the window closes. You can also close the window at any time to quit.

## How it works

```text
main.py            sets up pygame and runs the game loop: input, update, collisions, draw
circleshape.py     the base class: a position, a velocity, a radius, and circle-based collision
player.py          the ship: rotation, movement, and shooting with a cooldown
asteroid.py        an asteroid, and how it splits when it's shot
asteroidfield.py   spawns new asteroids at the edges of the screen
shot.py            a bullet
constants.py       screen size, speeds, sizes, and timings
logger.py          writes game_state.jsonl and game_events.jsonl (provided by the course)
```

Each frame, the game updates every object by the time since the last frame, so movement speed doesn't depend on the frame rate (capped at 60 frames per second). The two `.jsonl` log files are created when you play and are listed in `.gitignore`.

## Contributing
 
Suggestions and improvements are welcome, though this is a small learning project.
 
1. Fork the repository.
2. Create a branch for your change: `git checkout -b my-feature`
3. Make your changes and test them by running the game.
4. Commit with a clear message and push the branch to your fork.
5. Open a pull request describing what you changed and why.

If you find a bug, please open an issue that describes what happened and how to reproduce it.
