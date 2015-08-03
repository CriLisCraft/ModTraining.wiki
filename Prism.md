# Prism
Prism logs all player actions on the server.  It allows us to roll back griefs.

Prism Tutorials

1: https://www.youtube.com/watch?v=W8DpqKiiSJs

2: https://www.youtube.com/watch?v=IRr-4r_LS2I

3: https://www.youtube.com/watch?v=oHBXYzv7vWs

## Parameters
Here is a list of parameters and what they do.

* **a:[action]** - This specify's what type of action to limit to.  See [[List of actions|#Actions]].
* **r:[radius]** - A radius in blocks.
* **r:we** - Specify a world edit selection as a radius
* **r:[player]:[radius]** - Lookup around a player.
* **r:[x,y,z]:[radius]** - Lookup around a specified coordinate.
* **r:world** - Limits to the current world.
* **r:c** - Limits to the current chunk.
* **b:[blockname/id]** Limit to a block.
* **e:[entity]** - Specify an entity.
* **t:[time]** - Events after x long ago. Like 1s(seconds), 20m(minutes), 1h(hour), 7d(days), 2w(weeks). No default. Use time arguments together if you wish, like 1h20m.
* **before[time]** - Events before the specified time.
* **since:[time]** - Events since the specified time.
* **p[player]** - Limits to a specific player.
* **w:[world]** - Specify's a world.
* **k:[word]** - Looks up text, Mostly used for chat commands.
* **id:[id]** - Used in /pr tp id:[id].

Use ! to exclude an action, player, or entity. For example: /pr pvrb a:break p:!Chaka

Use ~ to make partial matches for player names. For example: /pr pv rb a:break p:~cha

## Actions
Short actions are simply the words after the hyphen. For example break would apply to everything that ends in *-break

* block-break
* block-burn
* block-fade
* block-fall
* block-form
* block-place
* block-shift
* block-spread
* block-use
* bucket-fill
* bonemeal-use
* cake-eat
* container-access
* craft-item
* creeper-explode
* crop-trample
* dragon-eat
* enchant-item
* enderman-pickup
* enderman-place
* entity-break
* entity-dye
* entity-explode
* entity-follow
* entity-kill
* entity-shear
* entity-spawn
* fireball
* hangingitem-break
* hangingitem-place
* item-drop
* item-insert
* item-pickup
* item-remove
* lava-break
* lava-bucket
* lava-flow
* lava-ignite
* leaf-decay
* lighter
* lightning
* mushroom-grow
* player-chat
* player-command
* player-death
* player-join
* player-kill
* player-quit
* player-teleport
* potion-splash
* sheep-eat
* sign-change
* spawnegg-use
* tnt-explode
* tnt-prime
* tree-grow
* vehicle-break
* vehicle-enter
* vehicle-exit
* vehicle-place
* water-break
* water-bucket
* water-flow
* world-edit
* xp-pickup

## Flags
All the text in this section is copied from the prism wiki because I was too lazy to type it.

There are some command flags we'll gradually be exposing to the public that control specific details about the process you're running, giving you a whole new level of control over Prism.

Drain/Drain Water/Drain Lava

/prism (cmd) (params) -drain

Adding a drain flag initiates a drain action (exactly as done by /prism drain) during the rollback. Use -drain-lava or -drain-water to target a specific liquid.

Extended

Unless you've enabled extended logs in the config, we don't show you the extra info to reduce clutter. But you may want it. Use -extended to see the extended logs.

No Group

Don't want to see actions grouped together? Use -no-group.

No Extinguish

/prism (cmd) (params) -no-ext

If configured, prism will automatically put out a burning fire when doing an a:burn rollback. If you need to disable this feature for a specific rollback, use this flag at command time.

Overwrite

/prism (cmd) (params) -overwrite

Overwrite any block that may happen to be in the way and would normally be skipped.

Per-Page

/prism (cmd) (params) -per-page=#

The number of results for the current page.

Share

/prism (cmd) (params) -share=#

A list of online players to share the current lookup results with.

## How to use Prism
In this section I will go over how to use prism.

### Inspection Wand
The inspection wand allows you to look up actions in a small radius of where you click.  You can enable the wand using **/pr i**.  Left Click a block to see info on that block.  Right Click a block to see info about the adjacent block. 

### Near
A good way to lookup information within a small radius around you is using **/pr near**.

### Lookup
Now /pr near works great and all but it wont get the job done all the time.  So there is another command, **/pr l (params)**.  This allows you to specify parameters to cut down what you are looking for.

### Pagination
Sometimes there are a lot of results in your lookup's, So prism added pagination. Pagination allows you to use **/pr pg [page number]** or **/pr pg [next/prev]** so that the lookup does not murder your chat window.

### Teleportation
When you lookup something sometimes you wont know where it is, So prism added a feature where you can use **/pr tp id:[action id]** which allows you to teleport to an event.  I would suggest you be in creative because the teleport sometimes likes to murder you.

### Rollbacks
**/pr pv rb (params)** Then look around at the preview.  If something is wrong type **/pr pv cancel**.  If everything is Ok then type **/pr pv apply**.

### Restores
**/pr pv rs (params)** Then look around at the preview.  If something is wrong type **/pr pv cancel**.  If everything is Ok then type **/pr pv apply**.