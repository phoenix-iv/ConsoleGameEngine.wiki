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

A good example for this feature is a top-down battlefield scene where you have vehicles of different categories, only some of which should collide with each other, eg. surface vehicles should not collide with aircraft. Let's set up a scenario where we have ships and aircraft, and each entity will also have a friendly or enemy status.

We'll use the following rules to set the allowable collisions between entities:

1. All vehicles collide with the boundary
1. Ships and aircraft do not collide
1. All ships collide with all other ships
1. Aircraft will collide with opposition aircraft, but not with their teammates

That seems like a pretty complex situation, but if we go through it from the point of view of each category, it's not so bad. Firstly let's define some bit flags to use for each category:
    const ushort BOUNDARY =          0x0001;
    const ushort FRIENDLY_SHIP =     0x0002;
    const ushort ENEMY_SHIP =        0x0004;
    const ushort FRIENDLY_AIRCRAFT = 0x0008;
    const ushort ENEMY_AIRCRAFT =    0x0010;

Since the default category for a fixture is 1, this arrangement means we don't need to do anything special for the boundary fixture. For the other ones, consider the 'I am a ... and I collide with ...' for each type of vehicle:

| Entity            | I am a ... (categoryBits) | I collide with ...(maskBits) |
| ----------------- |---------------------------|-----------------------------------------|
| Friendly ship     | FRIENDLY_SHIP             | BOUNDARY \| FRIENDLY_SHIP \| ENEMY_SHIP |
| Enemy ship        | ENEMY_SHIP                | BOUNDARY \| FRIENDLY_SHIP \| ENEMY_SHIP |
| Friendly aircraft | FRIENDLY_AIRCRAFT         | BOUNDARY \| ENEMY_AIRCRAFT              |
| Enemy aircraft    | ENEMY_AIRCRAFT            | BOUNDARY \| FRIENDLY_AIRCRAFT           |

### Using Group Indexes
The groupIndex flag of a fixture can be used to override the category and mask settings above. As the name implies it can be useful to group together fixtures that should either always collide, or never collide. The groupIndex is used as a signed integer instead of a bitflag. Here's how it works - read it slowly because it can be a bit confusing at first. When checking two fixtures to see if they should collide:

* if either fixture has a groupIndex of zero, use the category/mask rules as above
* if both groupIndex values are non-zero but different, use the category/mask rules as above
* if both groupIndex values are the same and positive, collide
* if both groupIndex values are the same and negative, don't collide

The default value for the groupIndex is zero, so it has not been playing a part in anything so far. Let's try a simple example where we override the category/mask settings above. We will put the boundary walls and one vehicle into the same group, and make the group value negative. If you paid attention to the explanation above, you'll see that this will specify that one sneaky vehicle can escape from the boundary fence.