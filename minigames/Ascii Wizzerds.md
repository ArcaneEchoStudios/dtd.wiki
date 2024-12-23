# Ascii Wizzerds

Status: New

## Description

Ascii art game. 

So in traditional ascii art games like [NetHack](https://thewebsiteisdown.com/twidblog/wp-content/uploads/2014/03/Nethack.png) individual letters are essentially icons. The player remembers that `/` is a magic wand and `[` is armour and `o` is orc and `@` is their character. Once the player becomes more familiar with the game, the way they interpret the visual data changes.

Example: A normal human just sees a [random jumble](https://dwarffortresswiki.org/images/0/0b/Doom.png), while a dwarf fortress player sees a shallow pool of water with various dwarfs (`☺`), dogs(`d`), humans (`@`), and assorted other creatures splashing around in it. In the center are two walls that have been engraved by dwarfish artisans with various scenes, probably of quite terrible events. There's a butchered fish (`α`) with pools of blood and water on the polished floor in the upper left, some workshops in the lower left, and a set of bedrooms on the right.

I think there's room to play around with this.

Maybe the individual characters are ragdolls that can be broken apart/cut by swords, bleed, etc.

Maybe a sword is a tiny word "sword", somehow "mapped" onto the outline of a sword? and a dragon is the word "dragon" curled around inside the outline of a dragon? Obviously algorithmic, eg https://github.com/amueller/word_cloud or Cairo/SVG render text to path, fontforge, or advanced techniques like SDF with PolyBool.

Simple way in godot: Path2D to draw shape, use `draw_string()` to render to path

Maybe a swinging sword shows and animated "slice" right on the screen (or "stab", or whatever for different attacks) slashing across the screen like a sword swing. 
  Or maybe the pop out like "pow", "biff", "blammo!" from eg [Batman](https://youtu.be/Ds_eI8J50Dw?t=66).

Maybe wizzerds cast spells with words that "make the magic"...

"Ignis Orbis Projectum!"

Ignis => Make fire
Orbis => Form into a ball
Projectum => Throw it at the bad guy

So the fire is the letters "ignis" with a fire effect applied, "orbis" wraps the fire into a ball, and "projectum" shoves (with acceleration/motion effect applied) the ball of fire at the bad guy.
