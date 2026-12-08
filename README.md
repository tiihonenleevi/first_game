# First Game: a 2D Platformer in Godot

![Godot 4.5](https://img.shields.io/badge/Godot-4.5-478CBF?logo=godotengine&logoColor=white)
![GDScript](https://img.shields.io/badge/language-GDScript-355570)

My first game project. I started it by following Brackeys' YouTube tutorial
*How to make a Video Game – Godot Beginner Tutorial*,
and after finishing it I kept building on the game to learn more about game development.

## What I added after the tutorial

The tutorial covers the basics: a running and jumping player, moving platforms, coins, slime
enemies and a kill zone. On top of that I made:

| Feature | Details |
| --- | --- |
| **Double jump** | A second jump in the air |
| **Dash** | A short burst of speed with a cooldown |
| **Health** | The player can take two hits, with a short moment of invincibility after each one |
| **Checkpoints** | A flag rises with an animation, particles and a sound, and becomes the new respawn point |
| **Key and gate** | A key must be picked up before the gate at the end opens; without it a hint is shown |
| **Level goal** | The pumpkin house ends the level and returns to the start screen |
| **Start screen** | A title screen before the game |
| **Signal bus** | A global `SignalBus` autoload connects the player, checkpoints, key, gate and UI without direct references |

## Art

Most of the assets come from Brackeys' tutorial asset pack. I drew these myself:

- the key
- the checkpoint flag and the stars that come out of it
- the pumpkin house
- the gate

## Controls

| Action | Keys |
| --- | --- |
| Move | `A` / `D` or `←` / `→` |
| Jump / double jump | `Space`, `W` or `↑` |
| Dash | `Shift` |
| Start the game | `Space` |

## Running the project

1. Install [Godot 4.5](https://godotengine.org/download).
2. Clone the repository:
   ```bash
   git clone https://github.com/tiihonenleevi/first_game.git
   ```
3. In the Godot Project Manager, choose **Import**, select `project.godot` and press **F5** to run.

## What I learned

How Godot's nodes and scenes fit together, 2D physics with `CharacterBody2D`, animations with
`AnimatedSprite2D` and `AnimationPlayer`, particles, audio, and connecting game systems with signals.

## Tech

Godot 4.5 · GDScript · signals and autoloads · tilemaps · particles · sprite animation
