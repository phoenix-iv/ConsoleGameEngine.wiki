# Overview
The physics within the game engine is currently integrated with the Box2D physics engine.  However, you are not tied to this physics engine.  You can implement your own if you so choose.

# Box2D Physics
The game engine's API for Box2D aims to be as simple as possible.  Due to this, some assumptions are made which may not fit your game.  Currently there is no way to override the default body configuration, but this will be added in the future, before the first beta release.  You can interact with the Box2D World directly if needed.

## Collision Filtering
The information in this section was taken from https://www.iforce2d.net/b2dtut/collision-filtering.  It is duplicated here in case that link ever goes stale.
By default all the fixtures collide with all the other fixtures.  It's also possible to set up 'collision filters' to provide finer control over which fixtures can collide with each other. Collision filtering is implemented by setting some flags in the fixture definition when we create the fixture. These flags are:

* categoryBits
* maskBits
* groupIndex

Each of the 'bits' values are a 16 bit integer so you can have up to 16 different categories for collision. There is a little more to it than that though, because it is the combination of these values that determines whether two fixtures will collide. The group index can be used to override the category/mask settings for a given set of fixtures.

### Category and Mask Bits
The categoryBits flag can be thought of as the fixture saying 'I am a ...', and the maskBits is like saying 'I will collide with a ...'. The important point is that these conditions must be satisfied for both fixtures in order for collision to be allowed.

For example let say you have two categories, cat and mouse. The cats might say 'I am a cat and I will collide with cats and mice', but mice generally not being so interested in colliding with cats, could say 'I am a mouse and I will collide with mice'. With this set of rules, a cat/cat pair will collide, and a mouse/mouse pair will collide, but a cat/mouse pair will not collide (even though the cats were ok with it). Specifically, the check is done by a bitwise and of these two flags.  

The default values are 0x0001 for categoryBits and 0xFFFF for maskBits, or in other words every fixture says 'I am a thing and I will collide with every other thing', and since all the fixtures have the same rules we found that everything was indeed colliding with everything else.
