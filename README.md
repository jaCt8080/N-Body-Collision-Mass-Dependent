# N-Body Collision Simulation(Mass-Dependent)

A simple **N-body collision simulation** made with Python and Pygame.

## Features

* N moving circles
* Random colors and positions
* Different masses and sizes for each circle
* Circles bounce off the walls
* Circles collide with each other
* Mass-dependent collision physics
* Collision overlap correction
* Elastic collision response

## How to Run

Install Pygame:

```bash
pip install pygame
```

Then run:

```bash
python main.py
```

## Files

* `main.py` — creates the bodies, runs the simulation, handles the game loop, and draws the circles
* `features.py` — contains the `Body` class, movement, collision physics, and visualization logic

## About

This is a beginner project I made to learn **Pygame, Python classes, movement, and collision detection**.

Each body has its own **mass, radius, position, and velocity**. The radius is based on the mass, so heavier bodies are also larger.

The collision response takes the **mass of both bodies into account**. When two bodies collide, their positions are corrected to remove overlap, and their velocities are changed using an elastic collision response.


