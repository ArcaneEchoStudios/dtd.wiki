# Scenes

Sorot of like a service? An instance of a scene is like deploying a service into your "main" scene/scene tree. You can also save a scene and re-use it. Scenes contain a "scene tree" (really a node tree), with an implied root and some number of child nodes.

The [Nodes] within a scene usually inherit from Node2D or Node3D, with a few special node types like Timers.

A self contained bit of functionality that can work as a unit.

"main scene": the one that runs when the game launches.

Scenes can be saved and imported into other scenes to compose a game.

`.tscn` files are Godot's representation of "saved" scenes.

You can run/debug individual scenes in the scene editor (F6)
