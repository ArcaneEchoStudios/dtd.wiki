# UI Elements

This [Godot UI Basics](https://www.youtube.com/watch?v=1_OFJLyqlXI) video seems pretty good.
  (Although it's annoying to follow bc he doesn't seem to give his assets).

Note: When working with UI elements, sometimes the 2D view doesn't update automatically...if changes don't seem to apply, try Scene => Reload Scene.

## Control

Base class for UI elements

## CanvasLayer

Separate UI from game world, not effected by camera.

[Tutorial](https://docs.godotengine.org/en/stable/tutorials/2d/canvas_layers.html)

Class: [CanvasLayer](https://docs.godotengine.org/en/stable/classes/class_canvaslayer.html#class-canvaslayer)

Note: Split screen games probably use separate viewports, otherwise [viewport](https://docs.godotengine.org/en/4.3/classes/class_viewport.html#class-viewport) == screen.

A per-viewport Node to render 2d elements in an isolated layer, independent of camera transform (location, zoom, rotation).

CanvasLayer's transform is fixed relative to the viewport (screen).

Use for UIs, overlays, static backgrounds, screen effects (bloody FPS vision, shake, fade-to-black).

`layer` property => higher values  drawn above lower values.

## Container

Class: [Container](https://docs.godotengine.org/en/stable/classes/class_container.html)

Arrange child nodes (those that inherit from Control - eg, not an AnimatedSprite.)
  - Note: Control-type nodes tend to have green icons in the scene tree.

Automatic layout management, responsive to screen size/resolution changes.

Hierarchy => direct children affected by containers layout rules. Nest to create complex layout.

| **Container Type**   | **Description**                                                                 | **Example Use Case**                    |
|-----------------------|---------------------------------------------------------------------------------|-----------------------------------------|
| **VBoxContainer**     | Arranges children vertically in a stack.                                       | Vertical menu with buttons.             |
| **HBoxContainer**     | Arranges children horizontally in a row.                                       | Toolbar or navigation bar.              |
| **GridContainer**     | Arranges children in a grid layout with a fixed number of columns.             | Inventory grid or icon layout.          |
| **MarginContainer**   | Adds margins (padding) around its children.                                    | Padded settings panel.                  |
| **CenterContainer**   | Centers its child nodes within its bounds.                                     | Centering a logo or loading spinner.    |
| **PanelContainer**    | Provides a styled background while arranging its children.                     | Framed settings menu.                   |
| **TabContainer**      | Creates a tabbed interface, where each child is a separate tab.                | Tabbed settings (e.g., Graphics, Audio).|
| **SplitContainer**    | Divides its area into two resizable regions (vertical or horizontal).          | File explorer with adjustable panels.   |

Adjust container properties (eg `seperation`) to affect behavior.

For sizing, containers "interrogate" their direct children for the minimum size they need, then calculate accordingly. So, eg, a container with a Label child will grow to fit the size of the text rendered inside the Label. (So, changing the text from "Wolf" to "Wolverine" will expand the size of the labe, which expands the parent, and so on up the hierarchy). Control nodes have container sizing options (fill, stretch, stretch ratio). [Video tutorial](https://youtu.be/1_OFJLyqlXI?t=1794).

So a simple UI overlay with icons and text to show how many resources your colony has might look like:

CanvasLayer (entire canvas, fills viewport)
  - PanelContainer (background)
    - MarginContainer (margin around children)
      - HBoxContainer (for each icon/text pair)
        - VBoxContainer (to hold the "logs" icon and amount)
          - TextureRect (for the icon (a log))
          - Label (for the amount (300))
        - VBoxContainer...iron, stone, whatever

`Expand`: How much size the child requests

`Shrink`/`Fill`: how the child uses available space

## Themes

Use a theme to to apply styles to nodes of various types.

Themes are a resource type (`.tres`). FileSystem tab => Create New => Resource => Theme

Configure per Node type, eg:

Type: Label
Font: "My super cool font"
Font_size: 32
Color: [Pynk](https://www.youtube.com/watch?v=PaYvlVR_BEc&t=19s)

Valid options and how thet effect the Node depend on the node type.

Every `Label` node with the theme applied inherits those settings.

How to apply?

- Set theme per-Node
- Set theme at root node, themes are inherited by hierarchy (overrideable)
- Project => Project Settings => Advanced Settings => GUI => Theme => Custom (applies to entire project)

Example: To put a frame on a Panel, use a StyleBoxTexture, and set Texture Margins to not stretch certain parts (eg, the border). Video [example](https://youtu.be/1_OFJLyqlXI?t=1215).

Note: Theme variants: In theme, add a Custom Type, select base type, configure as needed. When you apply these, they show up as Type Variation under Theme in Inspector.

## Button

Class: [Button](https://docs.godotengine.org/en/4.3/classes/class_button.html)

Clickable buttons, use themes to style each state.

Connect `pressed` signal to script.

### Tweaking layouts with empty Control Nodes

Create "empty" control notes to create spacers.

## Anchors

Use [Anchors](https://docs.godotengine.org/en/4.3/tutorials/ui/size_and_anchors.html) to make positions relative to viewport, to respond to window size changes.

eg, Anchor to upper right, center, or bottom of viewport.

In general, prefer anchoring to using spacers/individual positioning.

## Scaling

Project => Project Settigns => Window => Stretch mode

- `disabled`: Nothing
- Mode:
  - `canvas_items`:
      Base size of canvas items only is stretched to cover the whole viewport (eg, 1920x1080)
      Works with, eg, Anchors to anchor somethign to part of the screen
- Aspect:
  - `ignore`: stretch and grow elements in both dirs
  - `keep`, `keep_width`, `keep_height`: Does not scale game ui => will leave pillar boxes/letter boxes
  - `expand`: keep individual aspect ratios, expand empty space between them (show more of the game world/layers as needed)
