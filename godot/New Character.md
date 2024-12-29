# Adding a new animated sprite character

Note: Maybe if someone wants to try to follow this we pair the first time? Probably not enough detail here to follow without help? -RN)

1. Create Sprite in Aseprite.
	1. Note: Right now I'm saving all these files in `game-name/Assets`
	3. Create base image:
		1. Crash course: [An Aseprite Crash Course In 30 Minutes - YouTube](https://www.youtube.com/watch?v=59Y6OTzNrhk)
		2. Create a new canvas, right now I'm doing 64x64, rgba, indexed color.
	5. Create animation (I do this as a new layer and hide/lock the base image to use as reference)
		1. Note: Need to standardize on animation "direction" if we want to reuse animations. Eg, default to walking/running/climbing/falling in Godot's "positive" direction (right for X, down for Y), makes it easier to just flip horizontally or play backward for left/up movement.
		1. Basically following this workflow: [Pixel Art Class - Simple Character Idle Animation - YouTube](https://www.youtube.com/watch?v=vs-ierVdE7I)
		2. Optional: Other animations
			1. Note: Workflow wise these can either be other layers or other tags and I'm not sure what the tradeoffs are.
	7. Make sure animation layers only ones visible
	8. NOTE: Currently I am making the animations so they "loop"; the last frame is right before returning to the first one. You can also do animation controllers and the looping inside Godot, not sure which is better.
	9. Export => Sprite Sheet
		1. Uncheck `Merge Duplicates`
		2. Sprite => Frames => Tag (the one you want)
		3. Potentially also use "Split Layers" or "Split Tags"?
		4. `Export` button
	10. Note: Slightly confusing, but what this does is create a *new* .aseprite that's the sheet. You still need to export it to a .png to ingest it into Godot.
	11. Export (the sprite sheet) => Export As a .png
3. Scene => New Scene
4. Save as `enemyname`, and move in FileSystem tab to correct directory (`game-name\Scenes`)
5. Right Click Root Node, change type to `CharacterBody2D`
6. Rename to "EnemyName"
7. Add Child Nodes:
	1. AnimatedSprite2D
		1. Inspector => Sprite Frames => New SpriteFrames
		2. Double click SpriteFrames, Animations => default, Animation Frames => Add frames from sprite sheet => Select the sprite sheet png
		3. Configure until each frame is in a box, then select all.
		4. Button `Add # Frame(s)`
		5. I guess check to make sure everything looks ok?
	2. CollisionShape2D
		1. Inspector => Shape => New Shape (Simpler the better!)
		2. 2D Editor => Resize to match target ()
8. Attach script
9. Return to main scene, drag "waka" as a child of `Main`
