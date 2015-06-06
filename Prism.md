# Prism
Prism logs all player actions on the server.  It allows us to roll back griefs.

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

## Actions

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