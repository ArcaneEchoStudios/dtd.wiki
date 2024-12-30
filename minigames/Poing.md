# Poing

Status: In Progress

## Description

A game of pong from 20 games challenge:

- https://20_games_challenge.gitlab.io/challenge/
- [Wikipedia: Pong](https://en.wikipedia.org/wiki/Pong)
- [Godot 4: Character to Rigid Body Interaction - YouTube](https://www.youtube.com/watch?v=SJuScDavstM)

### Goals:

- Create an arena with two walls and a divider.
- Add a paddle on either end of the play field. Use player inputs to move the paddles up and down.
- Add a ball that moves around the playfield and bounces off of the paddles and walls.
- Detect when the ball leaves the playfield. Assign a point to the player who scored.
- Track and display the score for each player.

### Stretch goals:

- Write an AI script that can follow the ball so you can play with only one player.  
    Hint: Following the ball with a paddle is easy, but it makes the opponent impossible to beat. You might want to make the AI less than perfect somehow.
- Add a menu and allow the player to reset the game.
- Add some basic sounds. Play a sound every time the ball collides with something, and every time a player scores.


## Notes

### MVP

#### Art Assets
- Ball
- Paddles
- Arena
	- Walls
	- Divider
	- Background
	- Score? Font/size/....color?

#### Godot

- Ball
	- Starts somewhere, with a vector (force & direction)
	- Bounces off walls and paddles. Two ways to implement:
		- 1: `velocity.bounce()`: (in eg `ball.gd`):
		```
		var collision = move_and_collid(velocity * delta)
		if collision:
			velocity = velocity.bounce(collision.get_normal()) * bounce_strength
		```
		- 2: RigidBody with a PhysicsMaterial with bounce non-zero: [Godot 4: Character to Rigid Body Interaction - YouTube](https://www.youtube.com/watch?v=SJuScDavstM). (in eg `paddle.gd`):
        ```
        move_and_slide()
        for i in get_slide_collision_count():
            var c = get_slide_collision(i)
            if c.get_collider() is RigidBody2D:
                c.get_collider().apply_central_impulse(-c.get_normal() * push_force) # Use ball velocity
        ```
- Paddles
	- Player controlled
	- Start somewhere (left or right of play area in the middle)
	- can move up/down the full extent of the arena (to the top/bottom walls)
- Player Control
	- Keyboard (W/S and 8/2?)
- Arena Walls
	- Bouncy
- Logic for ball-leaves-playfield
	- Score a point
	- Reset ball
- Scoreboard/HUD

### Stretch

#### Art Asets
- Awesome versions of all of the above
- Multiple versions/animation?

### Godot
- Sound
- Increasing ball speed/difficulty
- Different bounciness for walls/paddles
- Ability to "put english" on the ball
