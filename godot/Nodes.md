# Nodes

[Scenes] are made up of Nodes.

Each node is a lot like a class (or, when instantiated, an object).

Nodes "inherit" properties in two ways:

- Through the class hierarchy, like object-oriented inheritance. Static and defined by class structure. For properties and functions that are all instances of the class should have. 
    Directly accessible in code.
- Through their hierarchy in the scene tree. Child nodes can access and interact with parent node's properties by reference. `get_parent()` returns a Node's current parent in the scene tree. Also `remove_child()` and `add_child()`. (Note: no event is triggered automatically.)

## 2d Node types

- [`Node2D`](https://docs.godotengine.org/en/stable/classes/class_node2d.html): Base class for all 2D nodes. Configure rotation, position, and scale.
  - [`Sprite2D`](https://docs.godotengine.org/en/stable/classes/class_sprite2d.html): Renders static 2D textures.
  - [`AnimatedSprite2D`](https://docs.godotengine.org/en/stable/classes/class_animatedsprite2d.html): Plays frame-based animations using a sprite sheet or sprite atlas.
  - [`Light2D`](https://docs.godotengine.org/en/stable/classes/class_light2d.html): Base class for 2D lights. Configure color, energy, and blend mode.
    - [`PointLight2D`](https://docs.godotengine.org/en/stable/classes/class_pointlight2d.html): Emits radial light and casts shadows from a single point.
    - [`DirectionalLight2D`](https://docs.godotengine.org/en/stable/classes/class_directionallight2d.html): Illuminates the entire scene from a specific direction without distorting shadows.
  - [`LightOccluder2D`](https://docs.godotengine.org/en/stable/classes/class_lightoccluder2d.html): Blocks light from `Light2D` nodes to create dynamic shadows.
  - [`Path2D`](https://docs.godotengine.org/en/stable/classes/class_path2d.html): Defines paths with curves and points for other nodes to follow.
    - [`PathFollow2D`](https://docs.godotengine.org/en/stable/classes/class_pathfollow2d.html): Makes a node follow a `Path2D` for animations or movement.
  - [`NavigationRegion2D`](https://docs.godotengine.org/en/stable/classes/class_navigationregion2d.html): Defines navigable areas for pathfinding.
    - [`NavigationLink2D`](https://docs.godotengine.org/en/stable/classes/class_navigationlink2d.html): Creates links between navigation regions.
    - [`NavigationAgent2D`](https://docs.godotengine.org/en/stable/classes/class_navigationagent2d.html): Implements pathfinding for objects.
  - [`MeshInstance2D`](https://docs.godotengine.org/en/stable/classes/class_meshinstance2d.html): Renders 3D meshes in a 2D scene.
    - [`MultiMeshInstance2D`](https://docs.godotengine.org/en/stable/classes/class_multimeshinstance2d.html): Renders multiple instances of the same mesh efficiently.
  - [`AudioListener2D`](https://docs.godotengine.org/en/stable/classes/class_audiolistener2d.html): Represents the position of the audio listener in the scene. Defaults to the `Camera2D`.
  - [`AudioStreamPlayer2D`](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html): Plays audio at a specific position in 2D space.
  - [`Skeleton2D`](https://docs.godotengine.org/en/stable/classes/class_skeleton2d.html): Represents a skeleton for 2D rigging and animation.
    - [`Bone2D`](https://docs.godotengine.org/en/stable/classes/class_bone2d.html): Defines individual bones in the skeleton.
    - [`PhysicalBone2D`](https://docs.godotengine.org/en/stable/classes/class_physicalbone2d.html): A bone that interacts with physics.
  - [`RayCast2D`](https://docs.godotengine.org/en/stable/classes/class_raycast2d.html): Casts a ray to detect collisions along a straight line.
  - [`ShapeCast2D`](https://docs.godotengine.org/en/stable/classes/class_shapecast2d.html): Similar to `RayCast2D`, but checks collisions using a defined shape instead of a point.
  - [`RemoteTransform2D`](https://docs.godotengine.org/en/stable/classes/class_remotetransform2d.html): Synchronizes the transform of another node without affecting parent-child hierarchy.
  - [`Camera2D`](https://docs.godotengine.org/en/stable/classes/class_camera2d.html): Represents the viewport through which the scene is viewed. Can follow nodes, apply smoothing, and enforce bounds.
  - [`VisibleOnScreenNotifier2D`](https://docs.godotengine.org/en/stable/classes/class_visibleonscreennotifier2d.html): Sends signals when a node becomes visible or invisible on the screen.
  - [`VisibleOnScreenEnabler2D`](https://docs.godotengine.org/en/stable/classes/class_visibleonscreenenabler2d.html): Automatically enables/disables itself based on whether it's visible on screen.
  - [`Polygon2D`](https://docs.godotengine.org/en/stable/classes/class_polygon2d.html): Creates a polygon shape with customizable points and colors.
  - [`ParallaxBackground`](https://docs.godotengine.org/en/stable/classes/class_parallaxbackground.html): Creates a parallax effect by moving background layers at different speeds.
    - [`ParallaxLayer`](https://docs.godotengine.org/en/stable/classes/class_parallaxlayer.html): A layer in the parallax system.
  - [`BackBufferCopy`](https://docs.godotengine.org/en/stable/classes/class_backbuffercopy.html): Captures a region of the screen for use in shaders or as a texture.
- [`CollisionObject2D`](https://docs.godotengine.org/en/stable/classes/class_collisionobject2d.html): Base class for collision-enabled 2D objects. Configure collision layers and masks.
  - [`CollisionShape2D`](https://docs.godotengine.org/en/stable/classes/class_collisionshape2d.html): Defines the collision shape for a physics body using predefined shapes.
  - [`CollisionPolygon2D`](https://docs.godotengine.org/en/stable/classes/class_collisionpolygon2d.html): Defines the collision shape using custom polygons.
  - [`PhysicsBody2D`](https://docs.godotengine.org/en/stable/classes/class_physicsbody2d.html): Base class for physics bodies interacting with the physics engine.
    - [`StaticBody2D`](https://docs.godotengine.org/en/stable/classes/class_staticbody2d.html): A static physics body not affected by forces but affects others (e.g., walls, floors).
    - [`AnimatableBody2D`](https://docs.godotengine.org/en/stable/classes/class_animatablebody2d.html): Like `StaticBody2D`, but it can push physics bodies when moved manually.
    - [`RigidBody2D`](https://docs.godotengine.org/en/stable/classes/class_rigidbody2d.html): A physics body affected by forces, gravity, and collisions. Moves naturally according to physics.
    - [`CharacterBody2D`](https://docs.godotengine.org/en/stable/classes/class_characterbody2d.html): Specialized for code-controlled movement with precise control.
- [`Joint2D`](https://docs.godotengine.org/en/stable/classes/class_joint2d.html): Base class for all 2D physics joints.
  - [`DampedSpringJoint2D`](https://docs.godotengine.org/en/stable/classes/class_dampedspringjoint2d.html): A spring-like joint that can stretch and compress with damping to control bounciness.
  - [`GrooveJoint2D`](https://docs.godotengine.org/en/stable/classes/class_groovejoint2d.html): A joint that constrains one body to move along a single axis relative to another.
  - [`PinJoint2D`](https://docs.godotengine.org/en/stable/classes/class_pinjoint2d.html): Connects two bodies at a single point, optionally allowing rotation around that point.
- [`Area2D`](https://docs.godotengine.org/en/stable/classes/class_area2d.html): Defines a special detection or influence zone in 2D space. Useful for triggers, zones, or custom physics properties.
- [`CPUParticles2D`](https://docs.godotengine.org/en/stable/classes/class_cpuparticles2d.html): Particle system calculated on the CPU, compatible with older devices.
- [`GPUParticles2D`](https://docs.godotengine.org/en/stable/classes/class_gpuparticles2d.html): More efficient, GPU-accelerated particle system.
- [`TileMap`](https://docs.godotengine.org/en/stable/classes/class_tilemap.html): Creates and manages 2D tile-based maps using a `TileSet`.

## Ways to get a node

| **Method**                                   | **Use Case**                  | **Pros**                           | **Cons**                             |
| -------------------------------------------- | ----------------------------- | ---------------------------------- | ------------------------------------ |
| [`get_node()`](#get_node) or `$NodePath`     | Known path to a node          | Fast, straightforward              | Errors if the node doesn't exist     |
| [`get_node_or_null()`](#get_node_or_null)    | Optional nodes, avoid errors  | Safe (returns `null` if not found) | Requires `null` checks               |
| [`get_child()`](#get_child)                  | Access by index (0, 1, ...)   | Efficient, no strings              | Breaks if child order changes        |
| [`find_child()`](#find_child)                | Search by name, recursive     | Flexible search                    | Slower, returns first match          |
| [`get_parent()`](#get_parent)                | Access parent node            | Simple, direct                     | Limited to immediate parent          |
| [`get_tree().get_root()`](#get_treeget_root) | Access root of the scene tree | Absolute reference point           | Breaks encapsulation, less efficient |

### Best practices for getting nodes

(As far as I know, at the moment...)

1. **For Static Structures**:    
    - Use `get_node()` when you know the node's exact path.
    - Use `get_parent()` and `get_child()` when nodes have a stable hierarchy & order.
1. **For Dynamic Structures**:
    - Use `get_node_or_null()` or `find_child()` to avoid errors if the node might not exist.
    - Use `get_parent()` to interact with parent node, but know what the parent might be and use introspection if needed
1. **Encapsulation**:
    - Avoid relying on `get_parent()` and `get_tree().get_root()` too frequently to keep your code modular and maintainable.
    - Might be better to put controlling logic in the parent or use signals
